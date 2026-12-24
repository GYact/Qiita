---
title: "AIの分類ミスを直した後、承認済みの古い返信案が取り出されるのを防ぐ【Python sqlite3】"
tags:
  - Python
  - SQLite
  - 業務自動化
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

AIに問い合わせを分類させて返信案を用意する仕組みでは、分類の誤りに備える必要があります。返信案を承認した後で誤りに気づくと、「承認済み」の古い返信案が残ります。分類だけを直しても、後続の処理が承認フラグしか見ていなければ、その案は取り出されます。

承認の前にも同じ問題があります。担当者が返信案を表示している間に別の人が分類を訂正すると、担当者は画面に残った古い版を承認しようとします。

対策は、**返信案の承認を分類の版番号に結びつけ、承認と一覧の取得を現在の版に絞る**ことです。この記事では、これをPython標準ライブラリの`sqlite3`で実装します。

## なぜ版番号が必要なのか

次の流れを考えます。

1. 分類器が問い合わせを`billing`（請求）と判定し、返信案を作る
2. 担当者Aが返信案を承認する
3. 担当者Bが、実際は`bug`（不具合）だと気づいて訂正する

ここで必要なのは、2の承認が3の訂正より後に効かないことです。また、2と3の順番が入れ替わった場合は、担当者Aが表示していた古い版の承認を失敗させる必要があります。

返信案を1件だけ持ち、訂正時に`approved_by`（承認者）を`NULL`に戻して返信案を差し替える方法も考えられます。これで訂正前の承認は消せますが、訂正前の画面からの承認は止められません。訂正後に担当者Aが承認ボタンを押すと、`NULL`に戻った欄へ承認が書き込まれ、担当者Aが見ていない新しい返信案が承認されます。

そこで、分類を訂正するたびに版番号を1つ増やし、承認する側には表示した版番号を指定させます。返信案は版ごとに作り、訂正しても過去の版の文面は書き換えずに残します。

この記事ではモデルを呼ばず、分類名を手で渡します。返信案は分類ごとの固定テンプレートで、LLMが生成した文面や担当者が手で直した文面は扱いません。手元の分類器をつなぐ場合、`TEMPLATES`にない分類名は`unknown`になり、返信案が作られません。扱うのは返信案の承認までで、メールの送信と送信済みの管理も扱いません。

以降のコードは、上から順に`ticket_review.py`という1つのファイルにまとめます。Python 3.13系を想定しています。

## Step 1: 分類・履歴・返信案を分けて持つ

テーブルは3つです。`tickets`は本文と現在の分類・版、`history`は誰がなぜ分類したか、`drafts`は版ごとの返信案と承認者を持ちます。

```python
import sqlite3

TEMPLATES = {
    "billing": "請求内容を確認して、担当者からご返信します。",
    "bug": "不具合の再現手順を確認して、担当者からご返信します。",
}
CATEGORIES = {*TEMPLATES, "unknown"}

SCHEMA = """
CREATE TABLE IF NOT EXISTS tickets (
  id TEXT PRIMARY KEY, body TEXT NOT NULL,
  category TEXT NOT NULL, version INTEGER NOT NULL
);
CREATE TABLE IF NOT EXISTS history (
  ticket_id TEXT, version INTEGER, category TEXT NOT NULL,
  actor TEXT NOT NULL, reason TEXT NOT NULL,
  PRIMARY KEY (ticket_id, version)
);
CREATE TABLE IF NOT EXISTS drafts (
  ticket_id TEXT, version INTEGER, reply TEXT NOT NULL,
  approved_by TEXT,
  PRIMARY KEY (ticket_id, version)
);
"""

def require_text(**values):
    for name, value in values.items():
        if not isinstance(value, str) or not value.strip():
            raise ValueError(f"{name} が空です")

def open_db(path=":memory:"):
    db = sqlite3.connect(path)
    db.executescript(SCHEMA)
    return db
```

既定の`:memory:`のDBは接続ごとに別々で、別のプロセスとは共有できません（[SQLite公式: In-Memory Databases](https://www.sqlite.org/inmemorydb.html)）。

## Step 2: 重複と分類不能を受信時に処理する

同じIDのメールが2回届いても、2件目は登録しません。分類器の出力が空や`None`、未定義の名前だった場合は`unknown`にして、返信案を作りません。

```python
def add_version(db, ticket_id, version, category, actor, reason):
    db.execute("INSERT INTO history VALUES (?, ?, ?, ?, ?)",
               (ticket_id, version, category, actor, reason))
    if category in TEMPLATES:
        db.execute("INSERT INTO drafts VALUES (?, ?, ?, NULL)",
                   (ticket_id, version, TEMPLATES[category]))

def receive(db, ticket_id, body, predicted):
    require_text(ticket_id=ticket_id, body=body)
    ok = isinstance(predicted, str) and predicted in TEMPLATES
    category = predicted if ok else "unknown"
    with db:
        cur = db.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?, ?, 1)",
                         (ticket_id, body, category))
        if cur.rowcount == 0:
            return False
        add_version(db, ticket_id, 1, category, "classifier", "初回分類")
    return True
```

`with db:`は、ブロックが正常に終わればコミットし、捕捉されない例外が出ればロールバックします。接続は閉じません（[Python公式: コンテキストマネージャー](https://docs.python.org/3.13/library/sqlite3.html#how-to-use-the-connection-context-manager)）。分類、履歴、返信案の一部だけが保存される状態を防げます。

同じIDがすでにあると、`INSERT OR IGNORE`は行を追加せず、[`cur.rowcount`](https://docs.python.org/3.13/library/sqlite3.html#sqlite3.Cursor.rowcount)が0になります。その場合は`False`を返し、履歴と返信案も追加しません。

## Step 3: 訂正は版を増やす

訂正する側は、画面で見ていた版番号`seen_version`を渡します。その間に別の人が訂正していれば、`WHERE`に一致せず`False`になります。

```python
def reclassify(db, ticket_id, seen_version, category, actor, reason):
    require_text(category=category, actor=actor, reason=reason)
    if category not in CATEGORIES:
        raise ValueError(f"未定義の分類です: {category}")
    with db:
        cur = db.execute(
            "UPDATE tickets SET category = ?, version = version + 1 "
            "WHERE id = ? AND version = ?",
            (category, ticket_id, seen_version))
        if cur.rowcount == 0:
            return False
        add_version(db, ticket_id, seen_version + 1, category, actor, reason)
    return True
```

分類器の未定義の出力は`unknown`に倒しますが、人の入力ミスは例外にします。

訂正を取り消すときも、版番号は戻しません。元の分類を指定して、新しい版を作ります。版を巻き戻すと、古い承認が復活するためです。

## Step 4: 表示・承認・一覧を現在の版に絞る

`show_draft`は、承認者の画面に出す版番号、分類、問い合わせ本文、返信案、承認者をまとめて返します。承認者は本文を読んで、分類と返信案が合っているかを確かめます。返信案がない版では、返信案が`None`になります。承認者が`None`でなければ承認済みなので、画面には承認者を表示し、承認ボタンは出さないでください。承認できるのは、表示した版が現在の版と一致し、まだ承認されていない返信案だけです。

```python
def show_draft(db, ticket_id):
    return db.execute(
        "SELECT t.version, t.category, t.body, d.reply, d.approved_by "
        "FROM tickets AS t "
        "LEFT JOIN drafts AS d ON d.ticket_id = t.id AND d.version = t.version "
        "WHERE t.id = ?", (ticket_id,)).fetchone()

def approve(db, ticket_id, seen_version, actor):
    require_text(actor=actor)
    with db:
        cur = db.execute(
            "UPDATE drafts SET approved_by = ? "
            "WHERE ticket_id = ? AND version = ? AND approved_by IS NULL "
            "AND version = (SELECT version FROM tickets WHERE id = ?)",
            (actor, ticket_id, seen_version, ticket_id))
    return cur.rowcount == 1

def approved_drafts(db):
    return db.execute(
        "SELECT t.id, t.version, d.reply FROM tickets AS t "
        "JOIN drafts AS d ON d.ticket_id = t.id AND d.version = t.version "
        "WHERE d.approved_by IS NOT NULL ORDER BY t.id").fetchall()
```

重要なのは`approved_drafts`の`d.version = t.version`です。承認時の確認だけでは、承認した**後**の訂正を防げません。一覧を取得するときにも版を照合します。

`approve`の`seen_version`には、`show_draft`で返信案を表示したときの版を渡してください。承認ボタンを押した瞬間に読み直すと、担当者が見ていない案を承認できてしまいます。

`show_draft`は、存在しないIDには`None`を返します。業務に組み込むときは、`None`でないことを確認してから`[0]`で版番号を取り出してください。

`reclassify`や`approve`が`False`を返した場合、理由は1つではありません。呼び出し側は`show_draft`を読み直し、結果に応じて画面の表示を変えます。

| 読み直した結果 | `reclassify`が`False` | `approve`が`False` |
| --- | --- | --- |
| `None` | 問い合わせが見つからない | 問い合わせが見つからない |
| 版が`seen_version`と違う | 別の訂正があったので、内容を確認し直す | 分類が訂正されたので、内容を確認し直す |
| 版が同じで、返信案が`None` | （該当なし） | 承認できる返信案がない |
| 版が同じで、承認者が`None`でない | （該当なし） | すでに承認されている |

読み直した内容は確認用に表示し、そのまま自動で再実行しないでください。

なお、`approved_drafts`は承認の状態を確認するための一覧です。送信済みを記録しないので、呼ぶたびに同じ返信案が返ります。このまま送信ループにつなぐと、同じ返信が顧客に繰り返し届きます。

## Step 5: 誤分類を訂正して、戻してみる

ファイルの末尾に、次の4つの確認コードを順に足して`python ticket_review.py`で実行します。出力は確認する内容ごとに分けて載せます。実行環境はPython 3.13.9（SQLite 3.50.4）です。

### 5-1: 承認した後に訂正する

同じメールを2回受信してから、返信案を承認し、その後で分類を`bug`に訂正します。

```python
db = open_db()
body = "請求画面を開くとエラーになります"
print("受信:", receive(db, "m-001", body, "billing"))
print("同じメールの再受信:", receive(db, "m-001", body, "bug"))
shown = show_draft(db, "m-001")
print("承認者に表示:", shown)
old_version = shown[0]
print("表示した版を承認:", approve(db, "m-001", old_version, "sato"))
print("承認後の承認者:", show_draft(db, "m-001")[4])
print("承認済み:", approved_drafts(db))
print("bug に訂正:", reclassify(db, "m-001", old_version, "bug", "suzuki", "画面のエラー報告"))
print("訂正直後（版を絞る）:", approved_drafts(db))
print("訂正直後（版を絞らない）:", db.execute(
    "SELECT ticket_id, version, reply FROM drafts "
    "WHERE approved_by IS NOT NULL").fetchall())
```

```text
受信: True
同じメールの再受信: False
承認者に表示: (1, 'billing', '請求画面を開くとエラーになります', '請求内容を確認して、担当者からご返信します。', None)
表示した版を承認: True
承認後の承認者: sato
承認済み: [('m-001', 1, '請求内容を確認して、担当者からご返信します。')]
bug に訂正: True
訂正直後（版を絞る）: []
訂正直後（版を絞らない）: [('m-001', 1, '請求内容を確認して、担当者からご返信します。')]
```

「訂正直後」の2行を比べてください。版を絞らず`approved_by IS NOT NULL`だけで取り出すと、`bug`に訂正した直後でも、請求向けのv1の返信案が出てきます。版を絞れば空になります。

### 5-2: 訂正を取り消す

訂正前の版番号を使った操作を拒否することと、`billing`に戻した後に再承認が必要なことを確かめます。

```python
print("古い画面から訂正:", reclassify(db, "m-001", old_version, "billing", "sato", "請求の話"))
seen = show_draft(db, "m-001")[0]
print("billing に戻す:", reclassify(db, "m-001", seen, "billing", "suzuki", "訂正の取り消し"))
print("戻した直後:", approved_drafts(db))
shown = show_draft(db, "m-001")
print("承認者に表示:", shown)
print("表示した版を承認:", approve(db, "m-001", shown[0], "suzuki"))
print("承認済み:", approved_drafts(db))
for row in db.execute("SELECT version, category, actor, reason FROM history "
                      "WHERE ticket_id = 'm-001' ORDER BY version"):
    print(row)
```

```text
古い画面から訂正: False
billing に戻す: True
戻した直後: []
承認者に表示: (3, 'billing', '請求画面を開くとエラーになります', '請求内容を確認して、担当者からご返信します。', None)
表示した版を承認: True
承認済み: [('m-001', 3, '請求内容を確認して、担当者からご返信します。')]
(1, 'billing', 'classifier', '初回分類')
(2, 'bug', 'suzuki', '画面のエラー報告')
(3, 'billing', 'suzuki', '訂正の取り消し')
```

`billing`に戻した直後の一覧は空です。v1と同じ文面でも、v3として改めて承認する必要があります。

### 5-3: 表示している間に訂正される

別の問い合わせ`m-002`で、返信案を表示した後、承認する前に別の人が訂正する場合を確かめます。これは1つの接続で関数を順番に呼んで再現したもので、複数の接続やプロセスからの同時操作は確認していません。

```python
print("受信:", receive(db, "m-002", body, "billing"))
shown = show_draft(db, "m-002")
print("承認者に表示:", shown)
print("表示中に別の人が訂正:", reclassify(db, "m-002", shown[0], "bug", "suzuki", "画面のエラー報告"))
print("表示していた版を承認:", approve(db, "m-002", shown[0], "sato"))
```

```text
受信: True
承認者に表示: (1, 'billing', '請求画面を開くとエラーになります', '請求内容を確認して、担当者からご返信します。', None)
表示中に別の人が訂正: True
表示していた版を承認: False
```

最後の`False`は、`approve`の版の照合が効いた結果です。`m-002`のv1はまだ承認されていないため、`AND version = (SELECT version FROM tickets WHERE id = ?)`とそれに対応する引数を外して実行すると、この行は`True`になります。

### 5-4: 分類なしと空の本文

分類器の出力がない場合と、本文が空白だけの場合を確かめます。

```python
print("分類なし:", receive(db, "m-003", "よろしくお願いします", None))
shown = show_draft(db, "m-003")
print("承認者に表示:", shown)
print("下書きがないので承認不可:", approve(db, "m-003", shown[0], "sato"))
try:
    receive(db, "m-004", "   ", "bug")
except ValueError as e:
    print("空の本文:", e)
```

```text
分類なし: True
承認者に表示: (1, 'unknown', 'よろしくお願いします', None, None)
下書きがないので承認不可: False
空の本文: body が空です
```

## まとめ

誤分類に備えるなら、「承認されたか」に加えて「どの版が承認されたか」を記録してください。承認と一覧の取得を現在の版に絞れば、表示中に訂正された古い版は承認できず、訂正前に承認した返信案も`approved_drafts`に出てきません。

実際の業務に組み込むときは、次の点が別途必要です。

- この記事のコードは送信に対応していない。送信処理には、送信済みの記録と、送信中の訂正への対処を別に設計する
- `drafts.reply`を同じ版のまま上書きすると、承認した内容と取り出される内容がずれる。文面の生成や手直しはこの記事の範囲外
- `actor`は文字列を記録するだけです。本人確認と権限の検査はアプリ側で行う
- 同じIDの再受信は、本文が違っても無視します。IDには一意性が保たれる値を使う
- 同じ分類を指定して訂正しても版は増え、再承認が必要になる
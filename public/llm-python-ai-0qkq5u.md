---
title: "LLMが抽出した議事録の担当者と期限を原文と照合する｜Python標準ライブラリで作る"
tags:
  - Python
  - LLM
  - 生成AI
  - 自動化
  - 議事録
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

議事録からのタスク抽出をLLMに任せる場合、出力の形式が整っていても、担当者や期限が議事録に書かれていた値かどうかは分かりません。

この記事では、**LLMが提案した担当者と期限のうち、決めた書式で原文に書かれているものだけを残し、それ以外は空欄にして人の確認に回します。** その照合を、Pythonの標準ライブラリだけで作ります。

## 前提となる議事録の書き方

この方法が使えるのは、次の書き方をする議事録です。

```text
- 田中さん：見積書の修正版を12/28までに送る
```

- 担当者は、行頭に `名前さん：` の形で1人だけ書く。行内の「さん」はその1回だけにする（「お客さん」「たくさん」も数える）。行頭の `名前：` を発言者の意味で使う議事録には使えない
- 期限は、同じ行に `12/28まで`、`12月28日まで` の形で書く。年は `2027年1月5日`、`2027/1/5` のように付けられる。日付の直後の曜日 `（月）` はあってもよい
- 期限の日付の直前は、行頭、`を`、`：`、`、`、`（` のどれかにする。「資料は12/28までに」は通らない
- 「まで」の後ろは、「に」、閉じ括弧、句点、行末のどれかにする
- 行頭の記号は `-`、`*`、`・` だけを取り除く。番号付きリストや `- [ ]` のチェックボックスでは担当者が通らない

見出しで担当者を示す議事録、入れ子の箇条書き、「担当」「期限」を別の行に書く形式では、大半が要確認になります。

## なぜプロンプトだけに任せないのか

「書かれていない項目は `null` にして」という指示だけでは、守られたかを確かめられません。そこで役割を分けます。

- LLM: タスクの候補と、根拠にした行を提案する
- コード: 提案が根拠の行の書式と合うかを調べる
- 人: 空欄になった項目と、内容の正しさを確認する

担当者と期限を残す条件は次のとおりです。

1. 引用行が、議事録の1行と一致する
2. 担当者は、引用行が名簿の名前を使った `名前さん：` で始まり、行内の「さん」が1回だけで、提案と一致する
3. 期限は、前の節の書式に合う日付が引用行に1種類だけあり、提案と一致する

提案の期限に「まで」「までに」や曜日が付いていた場合は、外してから比べます。「来週金曜」のような表現は計算せず、確認に回します。

## Step 1: 入力を用意する

`minutes.txt` は議事録です。

```text
- 田中さん：見積書の修正版を12/28までに送る
- 請求フローの確認が必要。担当は未定
- 佐藤さん：来週金曜までに検証環境を用意する
- 鈴木さん：議事録を共有する
- 田中さんはデモ準備、佐藤さんは会場手配（1/8まで）
```

`members.json` は担当者になりうる人の名簿です。

```json
["田中", "佐藤", "鈴木"]
```

## Step 2: LLMには引用行も返させる

LLMには、たとえば次のように依頼します。

```text
議事録からタスクを抽出し、JSONだけを返してください。
形式: {"tasks":[{"task":"","assignee":null,"due":null,"evidence":""}]}
- assignee は敬称を除いた名前。書かれていなければ null
- due は期限の日付だけを議事録の表記のまま書く（例: 12/28）。「まで」や曜日は付けない。日付を計算しない。日付がなければ null
- evidence は根拠にした1行を、省略せずにそのまま写す
```

以下の `tasks.json` は**LLMの実際の応答ではなく、誤りを混ぜて手で書いた入力例**です。重複、未定の項目への推測、日付の計算、担当者の取り違えを入れています。

```json
{"tasks": [
  {"task": "見積書の修正版を送る", "assignee": "田中", "due": "12/28", "evidence": "田中さん：見積書の修正版を12/28までに送る"},
  {"task": "見積書の修正版を送る", "assignee": "田中", "due": "12/28", "evidence": "田中さん：見積書の修正版を12/28までに送る"},
  {"task": "請求フローを確認する", "assignee": "佐藤", "due": "12/28", "evidence": "請求フローの確認が必要。担当は未定"},
  {"task": "検証環境を用意する", "assignee": "佐藤", "due": "1/1", "evidence": "佐藤さん：来週金曜までに検証環境を用意する"},
  {"task": "議事録を共有する", "assignee": "鈴木", "due": null, "evidence": "鈴木さん：議事録を共有する"},
  {"task": "会場を手配する", "assignee": "田中", "due": "1/8", "evidence": "田中さんはデモ準備、佐藤さんは会場手配（1/8まで）"}
]}
```

このLLMへの依頼は実際のモデルで試していません。実際の議事録でどれだけ「要確認」になるかも測っていません。引用行が一部だけだったり、句点が欠けたりすると、担当者と期限は両方とも空欄になります。

## Step 3: 照合コードを書く

`check.py` です。表記の揺れは [`unicodedata.normalize`](https://docs.python.org/3.12/library/unicodedata.html#unicodedata.normalize) のNFKCでそろえ、日付は [`re`](https://docs.python.org/3.12/library/re.html) で拾います。入力は [`json`](https://docs.python.org/3.12/library/json.html) で読みます。

```python
import json
import re
import sys
import unicodedata

DATE_TEXT = r"(?:\d{4}年|\d{4}/)?(?:\d{1,2}月\d{1,2}日|\d{1,2}/\d{1,2})"
WEEKDAY = r"(?:\([月火水木金土日](?:曜日?)?\))?"
# 期限とみなすのは「日付+まで(に)」だけ。直前を限定して「来年の1月5日」などを通さない
DUE = re.compile(rf"(?:^|(?<=[を:、(]))({DATE_TEXT}){WEEKDAY}まで(?=に|\)|。|$)")
ANY_DATE = re.compile(rf"(?<![\d/]){DATE_TEXT}(?![\d/])")
# LLMが due に付けることがある曜日と「まで(に)」は、比べる前に外す
DUE_SUFFIX = re.compile(rf"{WEEKDAY}(?:まで(?:に)?)?$")


def norm(value):
    """文字列以外は空文字にし、全角・半角、行頭の記号、余分な空白をそろえる"""
    if not isinstance(value, str):
        return ""
    text = unicodedata.normalize("NFKC", value).strip()
    text = re.sub(r"^[-*・]\s*", "", text)
    text = re.sub(r"\s*([:、()])\s*", r"\1", text)
    return re.sub(r"(?<=[\d年月/])\s+(?=\d)|(?<=\d)\s+(?=[年月日/])", "", text)


def owner_problem(line, owners, assignee):
    if not line:
        return "引用行がないため確認できない"
    if line.count("さん") > 1:
        return "行内に「さん」が2回以上ある"
    if not owners:
        return "行頭が名簿の「名前さん:」ではない"
    if owners != {assignee}:
        return f"行頭の担当者は {'、'.join(sorted(owners))}"
    return ""


def due_problem(line, dues, due):
    if not line:
        return "引用行がないため確認できない"
    if len(dues) > 1:
        return "「日付まで」の日付が2種類以上ある"
    if not dues:
        if ANY_DATE.search(line):
            return "日付はあるが「日付まで」の書式に合わない"
        return "引用行に日付がない"
    if dues != {due}:
        return f"引用行の期限は {next(iter(dues))}"
    return ""


def check(minutes, tasks, members):
    lines = {norm(line) for line in minutes.splitlines()} - {""}
    names = {norm(m) for m in members} - {""}

    results, seen = [], set()
    for item in tasks:
        item = item if isinstance(item, dict) else {}
        task, assignee, due, evidence = (
            norm(item.get(k)) for k in ("task", "assignee", "due", "evidence")
        )
        due = DUE_SUFFIX.sub("", due)
        key = (task, assignee, due, evidence)
        if key in seen:
            continue
        seen.add(key)

        line = evidence if evidence in lines else ""
        # 担当者は行頭の「名前さん:」だけ。「さん」が2回以上ある行は通さない
        owners = {n for n in names if line.startswith(f"{n}さん:")}
        if line.count("さん") != 1:
            owners = set()
        dues = set(DUE.findall(line))

        reasons = []
        if not task:
            reasons.append("タスク名が空")
        if not line:
            reasons.append("引用行が議事録の行と一致しない")
        problem = owner_problem(line, owners, assignee)
        if problem:
            reasons.append(f"担当者は要記入 (提案: {assignee or 'なし'} / {problem})")
            assignee = ""
        problem = due_problem(line, dues, due)
        if problem:
            reasons.append(f"期限は要記入 (提案: {due or 'なし'} / {problem})")
            due = ""

        results.append({
            "task": task,
            "assignee": assignee or None,
            "due": due or None,
            "evidence": evidence,
            "reasons": reasons,
        })
    return results


def load_tasks(text):
    """前置きやコードフェンスを除いて読む。形が違えば理由を出して止める"""
    body = text[text.find("{"): text.rfind("}") + 1]
    try:
        tasks = json.loads(body)["tasks"]
    except (json.JSONDecodeError, KeyError):
        raise SystemExit("応答から tasks を読めません。LLMの出力を確認してください")
    if not isinstance(tasks, list):
        raise SystemExit("tasks が配列ではありません")
    return tasks


def main():
    minutes_path, tasks_path, members_path = sys.argv[1:4]
    with open(minutes_path, encoding="utf-8") as f:
        minutes = f.read()
    with open(tasks_path, encoding="utf-8") as f:
        tasks = load_tasks(f.read())
    with open(members_path, encoding="utf-8") as f:
        members = json.load(f)

    for r in check(minutes, tasks, members):
        label = "要確認" if r["reasons"] else "書式一致"
        print(f"[{label}] {r['task']} / 担当: {r['assignee'] or ''} / 期限: {r['due'] or ''}")
        for reason in r["reasons"]:
            print(f"    - {reason}")
        if r["reasons"]:
            print(f"    引用: {r['evidence']}")


if __name__ == "__main__":
    main()
```

担当者は、LLMの提案を行の中から探すのではなく、行頭の書式から取り出して比べています。そのため、「原因を調査する」という行が名簿の「原」さんの担当になることはありません。「小田中さん」も「田中」には一致しません。

## Step 4: 実行する

```bash
python3.12 check.py minutes.txt tasks.json members.json
```

Python 3.12.13で実行した出力です。

```text
[書式一致] 見積書の修正版を送る / 担当: 田中 / 期限: 12/28
[要確認] 請求フローを確認する / 担当:  / 期限: 
    - 担当者は要記入 (提案: 佐藤 / 行頭が名簿の「名前さん:」ではない)
    - 期限は要記入 (提案: 12/28 / 引用行に日付がない)
    引用: 請求フローの確認が必要。担当は未定
[要確認] 検証環境を用意する / 担当: 佐藤 / 期限: 
    - 期限は要記入 (提案: 1/1 / 引用行に日付がない)
    引用: 佐藤さん:来週金曜までに検証環境を用意する
[要確認] 議事録を共有する / 担当: 鈴木 / 期限: 
    - 期限は要記入 (提案: なし / 引用行に日付がない)
    引用: 鈴木さん:議事録を共有する
[要確認] 会場を手配する / 担当:  / 期限: 1/8
    - 担当者は要記入 (提案: 田中 / 行内に「さん」が2回以上ある)
    引用: 田中さんはデモ準備、佐藤さんは会場手配(1/8まで)
```

完全に同じ提案は1件にまとまりました。要記入の項目には理由が付くので、担当者や日付が原文にないのか、書式に合わないのかを確かめる手がかりになります。引用の記号が半角なのは、NFKCで正規化しているためです。

## Step 5: 境界の入力を確かめる

同じフォルダに `edge.py` を置きます。

```python
from check import check, load_tasks


def run(line, assignee, due, evidence=None, names=("田中",)):
    item = {"task": "t", "assignee": assignee, "due": due,
            "evidence": line if evidence is None else evidence}
    r = check(line, [item], names)[0]
    return r["assignee"], r["due"]


ok = "田中さん:資料を1/5までに送る"
assert run(ok, "田中", "1/5") == ("田中", "1/5")
assert check(ok, [], ["田中"]) == []                                  # 0件
assert run(ok, "", None) == (None, None)                             # 空文字とnull
assert run(ok, "田中", "1/5", evidence="") == (None, None)
assert run(ok, "田中", "1/5", names=[]) == (None, "1/5")             # 名簿が空
assert run("田中さん:資料を１／５までに送る", "田中", "1/5") == ("田中", "1/5")

# 曜日、コロンの後の空白、due に付いた「まで」や曜日
for line in [
    "田中さん：12/28（月）までに送る",
    "田中さん: 12/28までに送る",
    "田中さん： 12/28 (月曜日) までに送る",
]:
    for due in ["12/28", "12/28まで", "12/28までに", "12/28（月）", "12/28（月）まで"]:
        assert run(line, "田中", due) == ("田中", "12/28"), (line, due)

# 担当者を通さない行
assert run("原因を調査する", "原", None, names=["原"]) == (None, None)
assert run("小田中さん:資料を送る", "田中", None) == (None, None)
assert run("田中さんは12/28は休み", "田中", "12/28") == (None, None)
assert run("田中さん:佐藤さんに確認する", "田中", None) == (None, None)
for mark in ["1. ", "- [ ] "]:                                       # 番号とチェックボックス
    assert run(mark + ok, "田中", "1/5") == (None, "1/5")

# 期限を通さない行
for line, due in [
    ("田中さん:資料は12/28までに送る", "12/28"),
    ("田中さん:12/28の会議資料を作る", "12/28"),
    ("田中さん:12/28までの売上を集計する", "12/28"),
    ("田中さん:資料を11/5までに送る", "1/5"),
    ("田中さん:資料を2027年1月5日までに送る", "1月5日"),
    ("田中さん:資料を2027年 1月5日までに送る", "1月5日"),
    ("田中さん:資料を2027/1/5までに送る", "1/5"),
    ("田中さん:資料を来年の1月5日までに送る", "1月5日"),
]:
    assert run(line, "田中", due) == ("田中", None), line
assert run("田中さん:資料を2027年1月5日までに送る", "田中", "2027年1月5日")[1] == "2027年1月5日"
assert check(ok, [None], ["田中"])[0]["reasons"]                     # 壊れた要素

# 1行に複数の作業があっても、行の担当者と期限がそのまま通る
multi = "田中さん：デモ準備、会場手配（1/8まで）"
assert run(multi, "田中", "1/8") == ("田中", "1/8")

# 壊れた応答
assert load_tasks('はい。\n```json\n{"tasks": []}\n```') == []
for text in ["", "できません", '{"items": []}', '{"tasks": null}', '{"tasks": [']:
    try:
        load_tasks(text)
    except SystemExit:
        continue
    raise AssertionError(text)
print("OK")
```

`python3.12 edge.py` の出力は `OK` でした。

## 「書式一致」が保証しないこと

書式一致は「決めた書式の位置に、その名前と日付が書かれている」という意味で、担当や期限が確定したという意味ではありません。

- 「田中さん：12/28までに送る必要はない」のような否定文も通ります
- 「田中さん：12/28までに届いた申込を集計する」のように、期限ではない日付が通ることがあります
- 「田中さん：デモ準備、会場手配（1/8まで）」のように1行に複数の作業があると、1/8がデモ準備の期限でなくても、両方のタスクが書式一致になります
- タスクと引用行の対応は調べていません。LLMが別の行を引用しても、提案がその行の担当者と期限に合えば通ります
- 敬称のない共同担当者がいても、行頭の1人だけが担当者になります
- タスク名の要約が正しいかは調べていません
- LLMが抽出し忘れたタスクは検出できません
- 言い回しだけが違う重複は残ります
- `2/30` のような存在しない日付や、日付と合わない曜日も、そのまま通ります

したがって、書式一致の項目もそのまま送信や登録に使わず、引用行と並べて人が確認してください。

## まとめ

LLMの出力は「提案」として受け取り、決めた書式で原文に書かれている担当者と期限だけを残します。それ以外は空欄にして、引用行と一緒に人へ回します。

まずは過去の議事録を数件使い、どの行が「要確認」になるかを見てみてください。同じ理由が多いなら、議事録の書き方から直せます。行頭に `名前さん：` で担当者を1人書き、期限は「を」「：」「、」「（」のいずれかの直後に「日付までに」の形で書きます。たとえば「田中さん：12/28までに見積書を送る」です。
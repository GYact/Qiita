---
title: "LLM × Crossref API | 生成された引用の実在確認から不一致レポートまで"
tags:
  - Python
  - LLM
  - CrossRef
  - 生成AI
  - 引用検証
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

「LLMが書いた参考文献、DOIが付いているから本物だろう」

——この感覚は半分だけ正しいです。DOIが実在していても、指している論文がまったく別物という事故は普通に起きます。「存在するか」だけを見る検証は、この種の誤りを素通しします。

この記事では、LLMが出力した引用リストを Crossref REST API で照合し、`verified / review / mismatch / not_found` に分類するスクリプトを Python で一から作ります。外部依存は `requests` だけで、コピペで動かせる構成です。

## 背景：なぜ「実在確認」だけでは足りないのか

今日のAIニュースの中に、Google DeepMindが Google Antigravity を使って科学文献データの整理と引用照合を紹介した、という項目がありました（[公式ブログ](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/)）。私はこの記事の本文を精読しておらず、以下はそれとは無関係の、自前で組める最小構成です。

LLMの引用ミスは、おおまかに次の3パターンに分かれます。

| パターン | 例 | 「DOIが引けるか」だけで検出できるか |
|---|---|---|
| 完全な捏造 | 存在しない論文とDOI | できる（404になる） |
| DOIのすり替え | 実在するが別の論文のDOI | **できない** |
| メタ情報の微妙なズレ | 年・著者・タイトルが少し違う | **できない** |

したがって、DOIを引いて返ってきたメタデータを、LLMが主張した内容と突き合わせるところまで実装する必要があります。

## Step 1 | 入力フォーマットを決める

LLMには、引用を次のJSONで出力させます。自由文のまま受け取ると、パース段階で壊れます。

```json
[
  {
    "title": "Deep learning",
    "first_author": "LeCun",
    "year": 2015,
    "doi": "10.1038/nature14539"
  },
  {
    "title": "Deep learning",
    "first_author": "LeCun",
    "year": 2015,
    "doi": "10.1038/nature14236"
  },
  {
    "title": "A Unified Theory of Attention Spectra in Reasoning Models",
    "first_author": "Tanaka",
    "year": 2025,
    "doi": null
  }
]
```

1件目は正しい引用です。2件目は、タイトルは正しいのにDOIだけが別の論文のものです（私の記憶では Nature の別論文を指すはずですが、実際の結果は実行して確認してください）。3件目は、もっともらしいタイトルだけでDOIがありません。

## Step 2 | Crossref から引く関数を書く

Crossref の `GET /works/{doi}` は、存在しないDOIに対して404を返します。タイトルからの検索には `query.bibliographic` が使えます。連絡先を `User-Agent` に入れるのは、Crossref が推奨している「polite」な使い方です。

```python
# citecheck.py
from __future__ import annotations

import json
import re
import sys
import unicodedata
from dataclasses import dataclass
from difflib import SequenceMatcher
from urllib.parse import quote

import requests

API = "https://api.crossref.org"
MAILTO = "you@example.com"  # 自分の連絡先に置き換える
HEADERS = {"User-Agent": f"citecheck/0.1 (mailto:{MAILTO})"}


def fetch_by_doi(doi: str) -> dict | None:
    """DOIでメタデータを取得。存在しなければ None。"""
    doi = re.sub(r"^https?://(dx\.)?doi\.org/", "", doi.strip())
    r = requests.get(
        f"{API}/works/{quote(doi, safe='/')}", headers=HEADERS, timeout=15
    )
    if r.status_code == 404:
        return None
    r.raise_for_status()
    return r.json()["message"]


def search_by_bibliographic(title: str, first_author: str) -> list[dict]:
    """タイトル＋第一著者の文字列検索。上位3件を返す。"""
    params = {
        "query.bibliographic": f"{title} {first_author}",
        "rows": 3,
        "select": "DOI,title,author,issued,container-title",
    }
    r = requests.get(f"{API}/works", params=params, headers=HEADERS, timeout=15)
    r.raise_for_status()
    return r.json()["message"]["items"]
```

## Step 3 | 比較ロジックを書く

Crossref の `title` は**配列**で返ります。`issued` は `date-parts` の入れ子、`author` は組織名の場合 `family` を持たないことがあります。この3点でハマりやすいので、正規化関数にまとめます。

```python
def norm(s: str) -> str:
    s = unicodedata.normalize("NFKC", s).lower()
    s = re.sub(r"[^\w\s]", " ", s)
    return re.sub(r"\s+", " ", s).strip()


def title_sim(a: str, b: str) -> float:
    return SequenceMatcher(None, norm(a), norm(b)).ratio()


def meta_of(item: dict) -> dict:
    title = (item.get("title") or [""])[0]
    parts = (item.get("issued") or {}).get("date-parts") or [[None]]
    year = parts[0][0]
    authors = item.get("author") or []
    family = (authors[0].get("family") or authors[0].get("name") or "") if authors else ""
    return {"doi": item.get("DOI"), "title": title, "year": year, "first_author": family}


@dataclass
class Result:
    verdict: str          # verified / review / mismatch / not_found
    reasons: list[str]
    matched: dict | None = None


def judge(cite: dict, meta: dict) -> Result:
    reasons = []
    score = title_sim(cite["title"], meta["title"])
    if score < 0.6:
        return Result("mismatch", [f"タイトル不一致 (sim={score:.2f}): 実際は「{meta['title']}」"], meta)
    if score < 0.9:
        reasons.append(f"タイトルが部分一致 (sim={score:.2f})")
    if meta["year"] and cite.get("year") and abs(meta["year"] - cite["year"]) > 1:
        reasons.append(f"年が相違: 主張={cite['year']} / 実際={meta['year']}")
    if norm(cite.get("first_author", "")) != norm(meta["first_author"]):
        reasons.append(f"第一著者が相違: 主張={cite.get('first_author')} / 実際={meta['first_author']}")
    return Result("verified" if not reasons else "review", reasons, meta)
```

年の許容を±1にしているのは、オンライン公開と紙の刊行で年がずれる論文が多いためです。ここを厳密にすると、誤検出（false positive）が大量に出ます。

## Step 4 | DOIあり／なしを分岐して統合する

DOIがあればDOIで引き、なければ検索で最良の候補を採ります。

```python
def verify(cite: dict) -> Result:
    if cite.get("doi"):
        item = fetch_by_doi(cite["doi"])
        if item is None:
            return Result("not_found", [f"DOI {cite['doi']} は Crossref に存在しない"])
        return judge(cite, meta_of(item))

    candidates = [meta_of(i) for i in search_by_bibliographic(
        cite["title"], cite.get("first_author", ""))]
    if not candidates:
        return Result("not_found", ["検索結果が0件"])
    best = max(candidates, key=lambda m: title_sim(cite["title"], m["title"]))
    if title_sim(cite["title"], best["title"]) < 0.6:
        return Result("not_found", ["類似タイトルが見つからない（捏造の可能性）"])
    res = judge(cite, best)
    res.reasons.insert(0, "DOI未指定のため検索で照合")
    if res.verdict == "verified":
        res.verdict = "review"  # DOIなしの一致は人間が最終確認
    return res


def main(path: str) -> int:
    cites = json.load(open(path, encoding="utf-8"))
    ng = 0
    for c in cites:
        res = verify(c)
        print(f"[{res.verdict:9}] {c['title'][:50]}")
        for r in res.reasons:
            print(f"            - {r}")
        if res.matched:
            print(f"            → doi:{res.matched['doi']}")
        ng += res.verdict in ("mismatch", "not_found")
    return 1 if ng else 0   # CIで落とせるようにする


if __name__ == "__main__":
    sys.exit(main(sys.argv[1]))
```

DOIなしで検索一致した場合は、`verified` にせず `review` に落としています。検索は「それっぽい論文」を返すだけなので、機械が断定しない設計にしました。

実行は次のとおりです。

```bash
pip install requests
python citecheck.py citations.json
```

出力は次のようなイメージになります（実際の文言はAPIの応答次第です）。

```text
[verified ] Deep learning
            → doi:10.1038/nature14539
[mismatch ] Deep learning
            - タイトル不一致 (sim=0.xx): 実際は「別の論文のタイトル」
[not_found] A Unified Theory of Attention Spectra in Reasoning Models
            - 類似タイトルが見つからない（捏造の可能性）
```

終了コードを非ゼロにしているので、GitHub Actions などに組み込めば、引用が壊れた記事やレポートのマージを止められます。

## Step 5 | ネットワークなしでテストする

判定ロジックは純粋関数なので、モックなしでテストできます。

```python
# test_citecheck.py
from citecheck import judge

def test_doi_swap_is_mismatch():
    cite = {"title": "Deep learning", "first_author": "LeCun", "year": 2015}
    meta = {"doi": "x", "title": "Human-level control through deep reinforcement learning",
            "year": 2015, "first_author": "Mnih"}
    assert judge(cite, meta).verdict == "mismatch"

def test_year_off_by_one_is_ok():
    cite = {"title": "Deep learning", "first_author": "LeCun", "year": 2016}
    meta = {"doi": "x", "title": "Deep learning", "year": 2015, "first_author": "LeCun"}
    assert judge(cite, meta).verdict == "verified"
```

## 落とし穴

- **arXiv のDOIは Crossref にない**：`10.48550/arXiv.*` は DataCite の管轄なので、Crossref では404になり `not_found` と誤判定します。プレプリントを多く扱うなら、DataCite（`https://api.datacite.org/dois/{doi}`）へのフォールバックを足してください。
- **レート制限**：件数が多い場合は `time.sleep` や並列数の制限を入れてください。Crossref は応答ヘッダでレート情報を返します。
- **タイトル類似度のしきい値**：0.6 / 0.9 は私の初期値です。サブタイトル付きのタイトルが多い分野では、`review` が増えます。自分のデータで調整してください。
- **書籍・日本語文献**：Crossref に登録されていない文献は検出できません。`not_found` は「捏造確定」ではなく「Crossref では確認できず」と読むのが安全です。

## まとめ

- DOIが引けること（実在）と、主張した内容と一致すること（整合）は別の検証です。
- Crossref の `works/{doi}` と `query.bibliographic` で、DOIあり／なしの両方を照合できます。
- 判定は4段階に分け、検索だけで一致したものは必ず人間に回します。
- 終了コードをCIに接続すれば、引用の品質ゲートになります。

次の拡張として、`review` と判定された件だけをLLMに再確認させる二段構成や、DataCite対応が考えられます。
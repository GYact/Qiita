---
title: "Claude Code × 複数アカウント | CLAUDE_CONFIG_DIR での設定分離から誤爆防止ガードまで"
tags:
  - ClaudeCode
  - zsh
  - direnv
  - AIエージェント
  - 開発環境
private: false
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

「仕事用と個人用で Claude Code のアカウントを切り替えるたびに `/logout` → `/login` している。いつか個人アカウントで会社のリポジトリを触りそうで怖い」

——この感覚は正しいです。ログイン状態、設定、履歴、セッションがすべて同じ `~/.claude` に同居していると、切り替え忘れはほぼ確実に起きます。

この記事では、`CLAUDE_CONFIG_DIR` で設定ディレクトリをアカウントごとに分け、ディレクトリ位置から自動でプロファイルを選び、間違った組み合わせではそもそも起動しないところまでを、コピペで動く形で組み立てます。

## なぜ設定ディレクトリを分けるのか

Claude Code は既定で `~/.claude` 配下に、設定（`settings.json`）、ユーザー指示（`CLAUDE.md`）、セッション履歴などを置きます。認証情報も同じ系統で管理されます。したがって「アカウントを切り替える」とは「状態一式を切り替える」ことに近く、ログインだけを入れ替える運用では、履歴や許可設定が混ざります。

環境変数 `CLAUDE_CONFIG_DIR` を指定すると、この保存先を変更できます。プロファイルごとに別ディレクトリを割り当てれば、状態は完全に別物になります。

なお、認証情報の保存場所は OS やバージョンで挙動が異なる可能性があります。Step 3 で必ず自分の環境で確認してください。

## Step 1: プロファイル用ディレクトリを作る

```bash
# 仕事用・個人用の設定ディレクトリを作成
mkdir -p ~/.claude-work ~/.claude-personal

# 既存の ~/.claude はそのまま残す（移行が済むまで消さない）
ls -la ~ | grep claude
```

既存の `~/.claude` は触りません。新プロファイルで問題なく動くことを確認してから整理します。

## Step 2: 共有したいものだけ symlink する

アカウントは分けても、`CLAUDE.md` やスキルなどの設定資産は共有したい場合があります。**共有するのは設定資産だけで、認証情報や履歴は共有しません。**

```bash
# 共通の設定資産を置く場所（Git 管理してもよい）
mkdir -p ~/dotfiles/claude-shared

# 例: ユーザー指示とスキルを共有する
for profile in ~/.claude-work ~/.claude-personal; do
  ln -sfn ~/dotfiles/claude-shared/CLAUDE.md "$profile/CLAUDE.md"
  ln -sfn ~/dotfiles/claude-shared/skills "$profile/skills"
done
```

`settings.json` は共有しない方が安全です。許可リストが仕事と個人で同じだと、片方で緩めた設定がもう片方にも効いてしまいます。

## Step 3: プロファイルごとにログインして確認する

```bash
# 仕事用でログイン
CLAUDE_CONFIG_DIR=~/.claude-work claude
# 起動後に /login を実行し、仕事用アカウントで認証

# 個人用でログイン
CLAUDE_CONFIG_DIR=~/.claude-personal claude
# 起動後に /login を実行し、個人用アカウントで認証
```

それぞれ起動したあと `/status` で、表示されるアカウントが意図どおりか確認します。ここで両方が同じアカウントに見える場合は、認証情報が共有されている可能性があります。そのまま運用せず、環境変数が正しく渡っているかを `echo $CLAUDE_CONFIG_DIR` で確認してください。

## Step 4: ディレクトリで自動切替する `cc` 関数

毎回環境変数を打つのは現実的ではありません。作業ディレクトリのパスからプロファイルを決める関数を `~/.zshrc` に置きます。

```bash
# ~/.zshrc
CC_WORK_DIR="$HOME/.claude-work"
CC_PERSONAL_DIR="$HOME/.claude-personal"

cc() {
  local profile

  # カレントディレクトリからプロファイルを判定
  case "$PWD" in
    "$HOME/work/"*)     profile="$CC_WORK_DIR" ;;
    "$HOME/personal/"*) profile="$CC_PERSONAL_DIR" ;;
    *)
      echo "cc: $PWD ではプロファイルを判定できません。起動を中止します" >&2
      return 1
      ;;
  esac

  # API キーが残っていると、ログインしたアカウントより優先されうる
  if [ -n "$ANTHROPIC_API_KEY" ]; then
    echo "cc: ANTHROPIC_API_KEY が設定されています。unset してから再実行してください" >&2
    return 1
  fi

  echo "cc: profile=$profile"
  CLAUDE_CONFIG_DIR="$profile" command claude "$@"
}
```

ポイントは2つです。

- **判定できない場所では起動しない。** 「デフォルトは個人用」のようなフォールバックを置くと、誤爆の入口になります。
- **`ANTHROPIC_API_KEY` を検知して止める。** この変数が設定されていると、サブスクリプションでログインしたつもりでも API キー側が使われる場合があり、意図しない従量課金につながります。分離したはずなのに請求先が合わない、という事故の定番です。

以後は `claude` ではなく `cc` で起動する、というルールにします。素の `claude` も使えてしまうので、気になる場合は `alias claude='echo "use cc"'` で塞ぐ手もあります。

## Step 5: Git の identity も合わせて分ける

Claude Code が作るコミットの author が、アカウントと食い違うのも地味に困ります。Git 側も同じパス基準で分けます。

```ini
# ~/.gitconfig
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work
[includeIf "gitdir:~/personal/"]
  path = ~/.gitconfig-personal
```

```ini
# ~/.gitconfig-work
[user]
  name = Your Name
  email = you@company.example
```

`cc` と同じディレクトリ規約（`~/work/`、`~/personal/`）を使うことで、「どこにいるか」が唯一の判断基準になります。

## Step 6: 事故っていないかを検証する

最後に、分離できていることをスクリプトで確かめます。

```bash
#!/usr/bin/env bash
# check-claude-profiles.sh
set -euo pipefail

for p in "$HOME/.claude-work" "$HOME/.claude-personal"; do
  echo "== $p"
  # settings が共有 symlink になっていないか
  if [ -L "$p/settings.json" ]; then
    echo "NG: settings.json が symlink です（許可設定が混ざります）"
  else
    echo "OK: settings.json は独立"
  fi
done

[ -z "${ANTHROPIC_API_KEY:-}" ] && echo "OK: ANTHROPIC_API_KEY 未設定" \
  || echo "NG: ANTHROPIC_API_KEY が設定されています"
```

## まとめ

- アカウント切替の本質は「状態一式の切替」。`CLAUDE_CONFIG_DIR` でディレクトリごと分ける
- 共有してよいのは `CLAUDE.md` やスキルなどの設定資産だけ。`settings.json` と認証情報は分ける
- プロファイルはパスから自動判定し、判定不能なら起動しない
- `ANTHROPIC_API_KEY` の残留は、意図しない課金の原因になりうるのでガードする
- 認証情報の保存挙動は環境・バージョン依存の可能性があるため、`/status` で必ず実機確認する

私は仕事と個人のリポジトリを同じマシンで触る都合上、この構成にしてから「どっちのアカウントだっけ」と考える時間がなくなりました。まず Step 1 と Step 3 だけでも試すと、分離できているかどうかが分かります。

## 参考

- Claude Code 公式ドキュメント（設定・環境変数のページ）。`CLAUDE_CONFIG_DIR` の仕様は最新の記載を確認してください
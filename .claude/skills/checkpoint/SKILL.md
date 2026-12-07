---
name: checkpoint
description: 現在の変更を確認してローカルにコミットする。pushはしない。
disable-model-invocation: true
allowed-tools: Bash(git status *) Bash(git diff *) Bash(git add *) Bash(git commit *)
---

次の手順でチェックポイントを作成する。

1. `git status` と `git diff` で変更内容を確認する。
2. 変更に `.env`、秘密鍵、APIキーらしき文字列、巨大なバイナリが含まれていたら、コミットせずに報告して止まる。
3. 問題がなければ、関連するファイルを個別に `git add` する（`git add -A` は使わない）。
4. 「何を・なぜ」が分かる日本語のメッセージでコミットする。
5. pushはしない。コミットの要約を1〜2行で報告する。

補足の指示：$ARGUMENTS

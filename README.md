# openssh-generic-logic-skill

OpenSSH で接続し、認証するときの、一般的な判断を持つロジックスキル。
`Permission denied` で断られたときに、サーバーがどの認証方式を受け付けているかの確かめ方と、Windows の OpenSSH サーバーに公開鍵を置く場所と権限を答える。別のPCへつなげるかの確かめ方と、Claude Desktop に SSH の接続を足すときに入れる値も答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- OpenSSH のクライアント（`ssh`）

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/junyatakechi/openssh-generic-logic-skill.git .claude/skills/openssh-generic-logic-skill
```

## セットアップ

なし。

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/openssh-generic-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/openssh-generic-logic-skill パスワードを聞かれずに Permission denied と出る」
- 「/openssh-generic-logic-skill Windows の PC に公開鍵を登録したい」
- 「/openssh-generic-logic-skill 出先から自宅の PC に SSH でつなげるか確かめたい」
- 「/openssh-generic-logic-skill Claude Desktop に SSH の接続を足したい」

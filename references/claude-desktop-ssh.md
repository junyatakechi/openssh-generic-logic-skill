---
sources:
  S1:
    name: "Claude Code Docs: Desktop"
    url: "https://code.claude.com/docs/en/desktop"
    checked: "2026-12-11"
---

# Claude Desktop の SSH 接続

## 扱うこと

Claude Desktop の Code タブに、別のPCへの SSH 接続を足すとき、誰が足し、何を入れ、相手のPCが Windows なら何を確かめるか

## 答え方と理由

### 0. 判断全体

その接続でつなげるかの確かめ方は、この判断では答えない（→ [接続できるかの確かめ方](connection-check.md)）。

### 1. AIエージェントは足さず、指示者に画面で足してもらい、入れる値を示す

SSH の接続は、AIエージェントが足さない。指示者に、環境の選択の「SSH 接続を追加...」から足してもらい、次の値を示す。

| 欄 | 入れる値 |
|---|---|
| 名前 | 相手のPCが分かる名前 |
| SSH ホスト | `~/.ssh/config` にあれば、その Host の名前。無ければ `user@hostname` |
| SSH ポート | 22番か、`~/.ssh/config` にあれば空欄 |
| SSH 鍵 | [接続できるかの確かめ方](connection-check.md)でつながった秘密鍵のパス |
| ワークツリーフォルダ | 空欄。各プロジェクトの `.claude/worktrees/` に作られる |

入れたら「接続をテスト」を押し、通ってから「SSH 接続を追加」を押すよう添える。

1. （知見）computer use で Claude Desktop に SSH の接続を足そうとしたら、Claude 自身のアプリは操作を許されないとして、アクセスの要求が拒まれた。公式ドキュメントにも手元の設定ファイルにも、画面を通さずに足す方法は無かった。（実測：2026-12-11〜2026-12-11・1件）
2. （知見）「SSH sessions」の節は、SSH ホストの欄に `~/.ssh/config` の Host の名前を入れられるとしている。「Windows remote machines」の節は、Windows のリモートでは、ワークツリーを `<プロジェクトのルート>/.claude/worktrees/` に作るとしている。（出典：S1）

### 2. 相手のPCが Windows なら、条件を確かめてから勧める

相手のPCが Windows なら、次をそろえてから SSH の接続を勧める。

| 確かめること | 条件 |
|---|---|
| 相手のPCの SSH サーバー | Microsoft の OpenSSH Server |
| 相手のPCの CPU | x64 か ARM64 |
| SSH で開くシェル | `cmd.exe`・Windows PowerShell 5.1・Git Bash のどれか |
| つなぐ側の Claude Desktop | v2.31226.0 以降（未決 U1） |
| つなぐ側の OpenSSH（`~/.ssh/config` を使うとき） | 9.4 以降 |

Windows のリモートは Linux より試験が少ないと添える。

1. （知見）表は「Windows remote machines」と「Use your SSH configuration」の節による。（出典：S1）

## 判断定数

なし

## 未決

- U1：Claude Desktop の版が `19.9903.1` のように出て、公式の `v2.31226.0` と番号の形が違い、条件を満たすかを比べられていない。暫定の扱い：比べられないと添え、接続をテストして通れば使えるとする。19.9903.1 では、Windows のリモートにつなげた。

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| つなぐ先のホスト | 対象の値 | ○ | `~/.ssh/config` の Host の名前か、`user@hostname` | 判断できない |
| 相手のPCの OS | 対象の値 | — | `"Windows"`/`"macOS"`/`"Linux"` | 答え方2を当てはめずに答え、OSで条件が変わると添える |

## 計算

なし

## 道具

なし

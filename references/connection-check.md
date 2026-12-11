# 接続できるかの確かめ方

## 扱うこと

別のPCへ SSH でつなげるかを答えるとき、何を実行して確かめ、通らなければどこを見るか

## 答え方と理由

### 0. 判断全体

断られたとき、サーバーがどの認証方式を受け付けているかは、この判断では答えない（→ [受け付ける認証方式の確かめ方](auth-methods.md)）。

### 1. 構成を書いた文書から言わず、パスワードを聞かせない形で実際につなぐ

つなげるかを、ファイアウォールや経路を書いた文書から言わない。つなぐ側のPCで、次を実行して確かめる。

```
ssh -o BatchMode=yes -o ConnectTimeout=8 <host> hostname
```

`BatchMode=yes` にすると、パスワードなどを聞かれる所で失敗するので、鍵だけで入れるかを見られる。ほかのアプリ（Claude Desktop など）が裏で SSH を使うときも、同じ条件になる。相手のホスト名が返れば、つなげる。

1. （知見）構成の文書には、Windows のサーバーは 22番の受信を常駐サーバーからだけ許可していて、ほかの端末からは直接つなげないと書いてあった。このコマンドで試すと、Tailscale 経由でつなげた。（実測：2026-12-11〜2026-12-11・1件）

### 2. Windows のサーバーでは、OpenSSH の規則のほかに、Tailscale が入れた規則も見る

Windows のサーバーで、OpenSSH の規則（`OpenSSH-Server-In-TCP`）が送信元を絞っていても、それだけで「ほかの端末から届かない」と言わない。Tailscale が入っていれば、`Tailscale-In` の規則が、そのPCの Tailscale のアドレス宛ての受信を、ポートを問わず許している。同じ tailnet の端末からは、Tailscale のアドレスで 22番に届く。規則は、サーバーの PowerShell で `Get-NetFirewallRule -DisplayName 'Tailscale-In' | Get-NetFirewallAddressFilter` を実行して確かめる。

1. （知見）`OpenSSH-Server-In-TCP` の送信元は LAN の1台だけだったが、`Tailscale-In` の規則が2つあり、ローカルのアドレスが Tailscale の IPv4 と IPv6 で、プロファイルは Domain と Private だった。tailnet の別のPCから、Tailscale のアドレスでつなげた。（実測：2026-12-11〜2026-12-11・1件）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| つなぐ先のホスト | 対象の値 | ○ | `~/.ssh/config` の Host の名前か、`user@hostname` | 判断できない |
| サーバーの OS | 対象の値 | — | `"Windows"`/`"macOS"`/`"Linux"` | 答え方2を当てはめない |

## 計算

なし

## 道具

なし

# 受け付ける認証方式の確かめ方

## 扱うこと

パスワードを聞かれずに `Permission denied` で断られたとき、サーバーがどの認証方式を受け付けているかをどう確かめるか

## 答え方と理由

### 0. 判断全体

Windows のサーバーに公開鍵をどこに置くかは、この判断では答えない（→ [Windows のサーバーの鍵の置き場](windows-server-keys.md)）。

### 1. 鍵を使わずに `-vv` で試し、`Authentications that can continue` を読む

公開鍵を使わず、パスワード系の方式だけで、詳しい表示を付けて試す。

```
ssh -vv -o PubkeyAuthentication=no -o PreferredAuthentications=keyboard-interactive,password -o NumberOfPasswordPrompts=1 <host> exit
```

表示の `Authentications that can continue:` に、サーバーが受け付ける方式が並ぶ。`-o BatchMode=yes` で試して、方式を見たことにしない。

1. （知見）`Authentications that can continue: publickey,keyboard-interactive` の行に、サーバーが受け付ける方式が出た。その次に `userauth_kbdint` を試したようすも出て、入力を求められたかどうかが分かった。（実測：2026-12-11〜2026-12-11・1件）
2. （知見）`-o BatchMode=yes` で試したときは、`Permission denied (publickey,keyboard-interactive)` とだけ出て、`keyboard-interactive` で入力を求められるかどうかは分からなかった。（実測：2026-12-11〜2026-12-11・1件）

### 2. `password` が無く、`keyboard-interactive` も入力を求めずに断られたら、パスワードでは入れない

`Authentications that can continue:` に `password` が無く、`keyboard-interactive` を試しても入力を求められずに同じ行に戻ったら、サーバーはパスワードでのログインを受け付けていない。クライアントの側の設定（SSH の設定・VS Code の設定）を直しても入れないので、鍵で入るか、サーバーの側の設定を直す。どちらも、サーバーの側の操作が要る。

1. （知見）`password` が一覧に無く、`keyboard-interactive` も入力を求めずに断られたサーバーには、VS Code の Remote-SSH から試しても、入力を求められずに同じ `Permission denied` で断られた。公開鍵をサーバーに登録すると、入れた。（実測：2026-12-11〜2026-12-11・1件）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 断られたときの ssh の表示 | 対象の値 | ○ | 表示の本文（例：`"user@host: Permission denied (publickey,keyboard-interactive)."`） | 判断できない |
| `-vv` で試した表示 | 対象の値 | — | 表示の本文 | 答え方1で試すところから答える |

## 計算

なし

## 道具

なし

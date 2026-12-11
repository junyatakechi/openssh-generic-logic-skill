---
sources:
  S1:
    name: "Microsoft Learn「Key-Based Authentication in OpenSSH for Windows」"
    url: "https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement"
    checked: "2026-12-11"
---

# Windows のサーバーの鍵の置き場

## 扱うこと

Windows の OpenSSH サーバーに公開鍵を登録するとき、どのファイルに置き、権限をどうするか

## 答え方と理由

### 0. 判断全体

サーバーがどの認証方式を受け付けているかは、この判断では答えない（→ [受け付ける認証方式の確かめ方](auth-methods.md)）。

### 1. Administrators に入るユーザーは `administrators_authorized_keys` に置く

ログインするユーザーが Administrators グループに入っていれば、公開鍵を `C:\ProgramData\ssh\administrators_authorized_keys` に置く。入っていなければ、`C:\Users\<user>\.ssh\authorized_keys` に置く。Administrators に入るユーザーの鍵を、ユーザーのフォルダの `authorized_keys` に置かない。

1. （知見）Microsoft の文書は、管理者のアカウントでは、ユーザーのフォルダのファイルの代わりに `administrators_authorized_keys` を使わなければならないとしている。（出典：S1）

### 2. Administrators に入るかは、`whoami /groups` に `S-1-5-32-544` があるかで見る

ログインするユーザーで `whoami /groups` を流し、`S-1-5-32-544` の行があれば Administrators に入っている。管理者として開いていない PowerShell でも、この行は出る（属性が `Group used for deny only` になる）。管理者として開いたかどうかで、Administrators に入るかを見分けない。

1. （知見）管理者として開いていない PowerShell で `whoami /groups` を流すと、`BUILTIN\Administrators` の `S-1-5-32-544` の行が `Group used for deny only` で出た。同じ PowerShell で管理者の役割かを確かめると `False` だった。（実測：2026-12-11〜2026-12-11・1件）
2. （知見）この見分け方で置き場を選び、公開鍵を足すスクリプトをサーバーで流すと、パスワード無しで VS Code の Remote-SSH から入れた。（実測：2026-12-11〜2026-12-11・1件）

### 3. `administrators_authorized_keys` は、管理者として開いた PowerShell で書き、Administrators と SYSTEM だけに絞る

`administrators_authorized_keys` は、管理者として開いた PowerShell で書く。書いたら、継承を切り、Administrators と SYSTEM だけが読めるようにする。グループの名前は言語で変わるので、SID で指す。

```powershell
icacls C:\ProgramData\ssh\administrators_authorized_keys /inheritance:r /grant '*S-1-5-32-544:F' /grant '*S-1-5-18:F'
```

1. （知見）Microsoft の文書は、このファイルの権限を、管理者と System ユーザーだけが読めるように設定する必要があるとし、`icacls` で継承を切って Administrators と SYSTEM に与える例と、英語以外の Windows では Administrators を `*S-1-5-32-544` の SID で指す例を示している。（出典：S1）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| ログインするユーザーが Administrators に入っているか | 対象の値 | — | `true`/`false` | 答え方2で確かめるところから答え、答え方1の両方の置き場を返す |

## 計算

なし

## 道具

なし

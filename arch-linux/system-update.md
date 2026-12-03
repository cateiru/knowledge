# pacman と yay でシステムを更新する

## 基本

```sh
sudo pacman -Syu   # 公式リポジトリのパッケージを全部更新
yay -Syu           # AUR も含めて全部更新 (sudo なしで実行する)
```

- `-S` はパッケージを入れる (sync)、`y` はパッケージ一覧を最新にする、`u` は入っているものを全部新しい版にする、という意味。
- `pacman -Sy <pkg>` のように、一覧だけ更新して一部だけ入れるのはやめる (partial upgrade)。Arch ではサポートされておらず、ライブラリの版の食い違いで壊れることがある。
- 大きな更新の前に [Arch Linux のニュース](https://archlinux.org/news/) を見ておく。手作業が必要な更新は、ここで告知される。

## 更新前の確認

### 何が更新されるかを見る

```sh
checkupdates | wc -l                                   # 更新の件数
checkupdates | grep -E '^(linux|mkinitcpio|systemd|glibc|mesa|pacman) '
```

- `checkupdates` は `pacman-contrib` に入っている。一時的なデータベースにパッケージ一覧を取ってくるので、システムのデータベースは更新されない。`pacman -Sy` で一覧だけ更新する (partial upgrade の原因になる) のとは違い、何度実行しても安全。
- `linux` が含まれていれば、更新のあとで再起動が必要になる。

### ニュースの手作業が自分の環境に当てはまるか確かめる

ニュースに「manual intervention」と書かれていても、条件に当てはまらなければ何もしなくてよい。告知の条件を、設定ファイルで確かめる。

例: 2026年9月の「mkinitcpio 42 以降では、TPM2 で LUKS を解錠している場合に手作業が必要」という告知は、`systemd` フックを使っていて、しかも LUKS を TPM2 で解錠している場合にだけ当てはまる (PCR の値が変わるので、TPM2 の登録をやり直す必要がある)。次のように確かめる。

```sh
pacman -Q mkinitcpio                       # すでに新しい版なら、告知の更新は済んでいる
grep -E '^HOOKS' /etc/mkinitcpio.conf      # systemd フックを使っているか
cat /etc/crypttab.initramfs /etc/crypttab  # TPM2 で解錠するデバイスがあるか
lsblk -o NAME,TYPE,FSTYPE | grep -iE 'crypt|luks'
```

`HOOKS` が `udev` を使う構成で、LUKS のデバイスがなければ当てはまらない。

## Claude Code から更新するとき

Claude Code の Bash ツールからは、`sudo` のパスワードを入力できない (`sudo -n true` が「パスワードが必要です」で失敗する)。更新前の確認と更新後の確認は Claude Code に任せて、`sudo pacman -Syu` だけは別のターミナルで自分で実行する。

## 更新内容を確認するポイント

- `linux` や NVIDIA ドライバが更新されたら、再起動が必要。
- `uname -r` (動いているカーネル) と `pacman -Q linux` (入っているカーネル) が食い違っていたら、前回の更新のあとで再起動していない。古いカーネル用のモジュールは消えているので、新しいモジュールの読み込みに失敗することがある。
- perl のような言語処理系の大きな更新では、AUR などで別に入れたモジュールの作り直しが必要になることがある。`pacman -Qm` で AUR などから入れたパッケージを確認する。

## NVIDIA ドライバを DKMS で使っている場合

カーネルを更新すると、`linux-headers` の更新に合わせて DKMS がドライバを作り直す。再起動の前に、新しいカーネル用に作り直せているか確認する。

```sh
dkms status
# 例: nvidia/580.xxx, 7.x.y-arch1-1, x86_64: installed
```

ここで失敗したまま再起動すると、画面が映らないことがある。再起動するまでは、`nvidia-smi` が `Driver/library version mismatch` を表示することがあるが、正常。

## yay でよく出るもの

### クリーンビルドと差分表示の質問

`~/.cache/yay` を消したあとは、ビルド用のファイルがすべて新しくダウンロードされる。そのため、クリーンビルドの質問は `N` でも `A` でも結果は変わらない。差分表示も、前回の PKGBUILD がないので比較できない。

### 版をそろえる必要があるパッケージのインストールに失敗する

```text
:: nvidia-580xx-utils (新しい版) をインストールすると 'nvidia-580xx-utils=古い版' が破壊され nvidia-580xx-dkms の依存関係が壊れます
 -> Failed to install layer, rolling up to next layer.
```

同じ PKGBUILD から作られ、互いに版を完全に一致させる必要があるパッケージを、yay が別々に入れようとして失敗している。yay は次の回でまとめて入れ直すので、そのまま進めればたいてい成功する。

それでも失敗する場合は、ビルド済みのファイルを pacman で一度に入れる。

```sh
sudo pacman -U ~/.cache/yay/<pkgbase>/<pkg1>-*.pkg.tar.zst ~/.cache/yay/<pkgbase>/<pkg2>-*.pkg.tar.zst
```

### `exit status 8` でビルドに失敗する

ビルドに必要なパッケージがそろっていないことが多い。依存としてだけ入っていて、今はどこからも使われていないパッケージなら、直すより消したほうが早い。

```sh
pacman -Qi <pkg> | grep -E 'Required By|要求'
sudo pacman -Rns <pkg>
```

## 更新後の確認

```sh
uname -r
nvidia-smi --query-gpu=name,driver_version --format=csv,noheader
systemctl --failed
systemctl --user --failed
```

### 今回の更新で出た警告とエラーだけを見る

更新中の出力は流れてしまうので、`/var/log/pacman.log` から、最後の更新の開始以降だけを取り出して見る。

```sh
L=$(grep -n 'starting full system upgrade' /var/log/pacman.log | tail -1 | cut -d: -f1)
tail -n +"$L" /var/log/pacman.log | grep -iE 'warning|error'
```

### pacnew がたまっていないか見る

設定ファイルを自分で書き換えていると、パッケージ側の新しい設定ファイルは `.pacnew` として置かれ、そのままでは使われない。

```sh
find /etc \( -name '*.pacnew' -o -name '*.pacsave' \) -printf '%TY-%Tm-%Td  %p\n' | sort
```

`pacman-contrib` の `pacdiff` で、元のファイルとの差分を見ながら取り込むか消すかを決める。`-printf` で日付を出しておくと、ずっと放置しているものが分かる。

### 失敗したサービスは、更新の前から失敗していたかを確かめる

更新のあとに `systemctl --failed` で失敗しているものが見つかっても、更新が原因とは限らない。前のブートのログにも同じ失敗があれば、更新の前からの問題。

```sh
journalctl -b -1 -u <unit> --no-pager | grep -iE 'fail|error'            # 1つ前のブート
journalctl --user -b -1 -u <unit> --no-pager | grep -iE 'fail|error'     # ユーザーのサービス
```

## 更新のあとによく見るメッセージ

### `directory permissions differ on /etc/ssl/private/`

```text
warning: directory permissions differ on /etc/ssl/private/, filesystem: 755  package: 700
```

パッケージは `700` を想定しているのに、手元のディレクトリが `755` になっている。秘密鍵を置くディレクトリなので、パッケージに合わせる。

```sh
sudo chmod 700 /etc/ssl/private
```

### `kmod_config_parse: ... ignoring bad line starting with 'EOF'`

```text
libkmod: ERROR: kmod_config_parse: /etc/modprobe.d/<file>.conf line 3: ignoring bad line starting with 'EOF'
```

`/etc/modprobe.d/` の設定をヒアドキュメント (`cat <<EOF > ...`) で書いたときに、終わりの `EOF` までファイルに入ってしまっている。読めない行が無視されるだけで、ほかの行の設定は効いている。`od -c <file>` で中身を確かめて、`EOF` の行を消す。

```sh
sudo sed -i '/^[[:space:]]*EOF[[:space:]]*$/d' /etc/modprobe.d/<file>.conf
modprobe -c 2>&1 | grep ERROR   # 何も出なければ直っている
```

インデントしたままヒアドキュメントを書くと、`EOF` が終わりの印として認識されず、行頭の空白ごとファイルに入る。この場合、`sed -i '/^EOF$/d'` では行頭の空白のせいで一致せず、何も消えない (しかもエラーにならない)。kmod は行頭の空白を読み飛ばすので、エラーのメッセージには `starting with 'EOF'` とだけ出て、空白があることは分からない。`cat -A` でも空白は見分けにくいので、`od -c` で確かめると確実。

### `Possibly missing firmware for module: 'xhci_pci_renesas'`

initramfs を作るときに出る警告。Renesas の USB 3.0 コントローラーがなければ関係ないので、無視してよい (確かめたのは、警告が出ても起動に問題がなかったことだけ)。

### `samba.service` が毎回失敗する

```text
Status: "daemon failed to start: Samba detected misconfigured 'server role' and exited. Check logs for details"
```

`samba.service` は Active Directory のドメインコントローラー用のデーモン (unit の説明は「Samba AD Daemon」)。ファイル共有だけなら `smb.service` を使うので、`samba.service` は要らない。両方を有効にしていると、`samba.service` が `smb.conf` の server role と合わずに、起動のたびに失敗する。

```sh
systemctl is-enabled smb.service samba.service
sudo systemctl disable samba.service
```

### `xdg-desktop-portal-gtk` が `cannot open display` で失敗する

```text
xdg-desktop-portal-gtk[...]: cannot open display:
xdg-desktop-portal-gtk.service: Failed with result 'start-limit-hit'.
```

再起動のあと、デスクトップにはログインせずに SSH だけで入っていると出る。画面はログイン画面 (greeter) のままで、ユーザーのデスクトップのセッションがないのに、D-Bus 経由で portal が呼ばれて GTK の実装が起動され、表示先がないので失敗している。更新とは関係がなく、害もない。デスクトップにログインしていないことは、次のように確かめられる。

```sh
loginctl list-sessions                         # Class が user のセッションが pts (SSH) だけで、greeter が残っている
systemctl --user show-environment | grep -E '^(DISPLAY|WAYLAND_DISPLAY)='   # 何も出ない
```

デスクトップにログインしてから必要になれば、起動し直せばよい。

```sh
systemctl --user reset-failed xdg-desktop-portal-gtk.service
systemctl --user restart xdg-desktop-portal-gtk.service
```

最初は「ログイン直後に、`DISPLAY` が systemd のユーザー環境に渡る前に起動された競合」と見立てたが、違った。ログの `cannot open display` だけでは原因を決めず、まずデスクトップのセッションがあるかを `loginctl` で確かめる。

# SuiShow

**English** | [日本語](#日本語)

SuiShow turns your iPhone into a small remote screen and trackpad for your Mac. It was made for a foldable iPhone: the Mac screen on the top half, a keyboard and trackpad on the bottom half, with the same finger gestures you use on a MacBook. It also works on a regular iPhone and on iPad.

It consists of two apps:

- **SuiShow** — the iPhone app (App Store).
- **SuiShow Host** — a menu bar app for your Mac. Download it from [Releases](../../releases).

## Requirements

- macOS 27 or later, and iOS 27 or later
- The iPhone and the Mac on the same network (Wi-Fi or Tailscale)
- On the Mac, allow **Screen Recording** and **Accessibility** for SuiShow Host
- A Mac mini without a monitor: plug in an HDMI dummy plug so Desktop mode has a screen to show

## Getting started

1. On your Mac, download `SuiShowHost-<version>.dmg` from Releases and open it.
2. Drag SuiShow Host to the Applications folder, then double-click **Open SuiShow Host** in the same window. The installer is ejected automatically, and you can choose whether to move it to the Trash.
3. The **Setup** window shows what to allow. Allow Screen Recording and Accessibility, following the pictures in the window.
4. When both are allowed, a QR code appears. Open SuiShow on your iPhone and scan the QR code. (Later, add more devices from SuiShow → **Add Device** in the menu bar.)
5. Both screens show a 4-digit number. If they match, click **Allow** on the Mac.

## Modes

- **Desktop mode** — shows your whole Mac screen.
- **Single App mode** — shows just one app's window, resized to fit your iPhone. Switch apps and windows from the Apps screen (swipe up with four fingers).
- **Extended Display mode** — uses your iPhone as a second display for the Mac.

You can also use the iPhone's screen directly as a touch screen (Touch mode), and hide the on-screen keyboard to see more of the Mac.

## Key mapping tools

Support for key remapping apps, and unlocking a locked Mac with Face ID or Touch ID, are planned for a future update. In this version, keys are sent directly, so key remapping apps do not apply.

## Privacy and security

- Everything goes directly between your iPhone and your Mac, encrypted with a key unique to each device. Nothing is sent to a server.
- Each new device must be approved on the Mac with the 4-digit number.
- Typed text, window titles and keys are not written to logs.

## License

SuiShow Host is free to use, but may not be redistributed. See [LICENSE](LICENSE). The iPhone app is distributed through the App Store under its terms. The source code is not published.

---

## 日本語

SuiShow は、iPhone を Mac の小さなリモート画面とトラックパッドにするアプリです。折りたためる iPhone 向けに作りました。上半分に Mac の画面、下半分にキーボードとトラックパッドを出して、MacBook と同じ指の動きで操作できます。ふつうの iPhone と iPad でも使えます。

2 つのアプリでできています。

- **SuiShow** — iPhone のアプリ(App Store)。
- **SuiShow Host** — Mac のメニューバーに常駐するアプリ。[Releases](../../releases) からダウンロードします。

### 必要なもの

- macOS 27 以降、iOS 27 以降
- iPhone と Mac が同じネットワークにあること(Wi-Fi または Tailscale)
- Mac で、SuiShow Host に**画面収録**と**アクセシビリティ**を許可すること
- モニタをつないでいない Mac mini では、HDMI のダミープラグを挿してください(デスクトップモードで映す画面ができます)

### 接続のしかた

1. Mac で、Releases から `SuiShowHost-<バージョン>.dmg` をダウンロードして開きます。
2. SuiShow Host を「アプリケーション」フォルダにドラッグし、同じウインドウの「**SuiShow Host を開く**」をダブルクリックします。インストーラは自動で取り出され、ゴミ箱に入れるかを選べます。
3. 「**セットアップ**」のウインドウに、許可する項目が表示されます。ウインドウの絵に従って、画面収録とアクセシビリティを許可します。
4. 両方を許可すると QR コードが表示されます。iPhone で SuiShow を開き、QR コードを読み取ります(あとからデバイスを足す時は、メニューバーの SuiShow →「**デバイスを追加**」)。
5. 両方の画面に 4 桁の番号が表示されます。同じなら、Mac で「**許可**」をクリックします。

### モード

- **デスクトップモード** — Mac の画面全体を映します。
- **1 アプリモード** — 1 つのアプリのウインドウだけを、iPhone の大きさに合わせて映します。アプリやウインドウは、アプリ画面(4 本指で上へスワイプ)で切り替えます。
- **拡張ディスプレイモード** — iPhone を Mac のもう 1 枚のディスプレイとして使います。

そのほか、iPhone の画面を直接触って操作する(タッチモード)ことや、キーボードを隠して Mac を大きく表示することもできます。

### キー設定アプリとの組み合わせ

キー割り当てを変更するアプリへの対応と、ロックされた Mac を Face ID または Touch ID で解除する機能は、今後の更新で対応予定です。このバージョンではキーを直接送るため、それらのアプリの設定は反映されません。

### プライバシーと安全

- 通信は iPhone と Mac のあいだで直接行い、デバイスごとの鍵で暗号化します。サーバーには何も送りません。
- 新しいデバイスは、4 桁の番号を見比べて Mac で許可しないと使えません。
- 打った文字・ウインドウの題名・キーは、記録に出しません。

### ライセンス

SuiShow Host は無料で使えます。再配布はできません。[LICENSE](LICENSE) を見てください。iPhone アプリは App Store の規約のもとで配布します。ソースコードは公開していません。

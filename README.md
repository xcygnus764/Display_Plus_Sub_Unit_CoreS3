# Display Plus Sub Unit — M5Stack CoreS3

<a name="donate"></a>

## 寄付・サポート

このプロジェクトが役に立った方からの寄付を受け付けています（任意です）。日本国内の方は PayPay で送れます。

- PayPay アプリで「送る」→ 送金先の検索で PayPay ID **`xcygnus7641`** を入力して送金してください。

使っていただくだけでも大歓迎です。開発の継続の励みになります。

### サポートチャット（LINE オープンチャット）

質問・不具合報告・情報交換は、LINE オープンチャット「**のんちゃんの Display Plus**」へどうぞ。

- 参加リンク: **[のんちゃんの Display Plus に参加する](https://line.me/ti/g2/EJobyvhnVlSOtJZX2fo8GJFk9t2NbvoTp83M6g?utm_source=invitation&utm_medium=link_copy&utm_campaign=default)**
- または下の QR を LINE の QR リーダーで読み取ってください（画像をクリックでも開けます）。

<a href="https://line.me/ti/g2/EJobyvhnVlSOtJZX2fo8GJFk9t2NbvoTp83M6g?utm_source=invitation&utm_medium=link_copy&utm_campaign=default"><img src="docs/line_openchat_qr.png" width="240" alt="LINE オープンチャット のんちゃんの Display Plus に参加する"></a>

## これは何？

M5Stack Tab5 用の BLUETTI コントローラー「[Display Plus](https://github.com/xcygnus764/Bluetti-Tab5)」の**子機**です。
CoreS3 を Tab5 の USB-A につなぐと、CoreS3 の Bluetooth を使って、Tab5 が扱える号機を増やせます。

> **試作段階です。** Tab5 側は検証版（beta）の 2026-12-17.231521 以降が対応しています。公開版（release）は、まだ対応していません。

| | 同時接続の上限 |
|---|---|
| Tab5 だけ | 3 台 |
| Tab5 ＋ この子機 | 8 台（Tab5 直結 3 ＋ 子機 5） |

子機の 5 台は設計上の上限です。同時接続の安定性は確認中です。

## 特長

- **設定は不要です。** 号機の登録・操作・設定は、すべて Tab5 で行います。CoreS3 には何も保存しません。
- **Wi-Fi は使いません。** Tab5 とは USB ケーブル 1 本でつながり、電源も Tab5 から取ります。
- **中身は解釈しません。** 暗号の処理と値の読み取りは Tab5 が行い、CoreS3 は通信をそのまま中継します。

## 必要なもの

- M5Stack Tab5（Display Plus、子機対応版）
- M5Stack CoreS3
- **データ通信に対応した** USB A–C ケーブル（充電専用は使えません）

## 書き込み

> CoreS3 に入っている今のプログラムと設定は消えます。

### かんたん（Windows、開発環境は不要）

1. **[Sub_Unit.exe をダウンロード](https://github.com/xcygnus764/Display_Plus_Sub_Unit_CoreS3/raw/main/Sub_Unit.exe)** する（版：v3）
2. CoreS3 を USB ケーブルで PC につなぐ
3. `Sub_Unit.exe` を開き、CoreS3 の COM ポートを選んで書き込む

- 「Windows によって PC が保護されました」と出たら、「詳細情報」→「実行」を押します（署名のない個人製ソフトのためです）。
- COM ポートが出ないときは、CoreS3 のリセットボタンを緑の LED がつくまで約 3 秒長押ししてから、もう一度試してください。

### 開発者向け（VS Code ＋ PlatformIO）

このリポジトリを開き、CoreS3 を PC につないで Upload します。

ビルドすると、フォルダーの直下に `display-plus-cores3-subunit-merged.bin` もできます。EasyLoader Packer などでは、これ 1 つを **アドレス 0x0** に書き込んでください（ESP32-S3）。

### 書き込んだら

PC から外し、CoreS3 の USB-C を Tab5 の USB-A につなぎます。

## 画面の見方

| 表示 | 意味 |
|---|---|
| `TAB5 OK` | Tab5 と両方向で通信できている |
| `NO REPLY` | Tab5 の信号は届いているが、こちらの返事が届いていない |
| `NO TAB5` | Tab5 の信号が届いていない |

- **丸 5 つ：** 中継している号機の数です。緑は接続中、橙の枠は接続の途中です。
- **一番下：** CoreS3 自身の電池残量と充電状態です。
- Tab5 とつながって 30 秒たつと画面が暗くなります。触ると明るくなります。

## 開発メモ

- `src/relay_proto.h` は Tab5 側の `main/relay_proto.h` と**同じ内容**にしてください。片方だけ変えると通信できません。
- USB シリアルは Tab5 との通信専用です。`Serial` への出力やログは使えません。
- 送信は USB の FIFO に直接書いています（`usbWrite()`）。ESP-IDF 4.4 の標準ドライバーでは送信が止まることがあるためです。
- `CONFIG_BT_NIMBLE_MAX_CONNECTIONS=5` が、この環境（Arduino 2.0.17）での上限です。検索にも Bluetooth の枠を 1 つ使います。

---

BLUETTI 社とは関係のない、個人による非公式のプログラムです。ご利用は自己責任でお願いします。

制作：のんちゃん（Nonchan）

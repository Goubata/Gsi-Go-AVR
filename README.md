# Gsi-Go AVR

**English** | [日本語](#日本語)

Android 16 GSI images fixed for the **Lenovo Legion Y70 2026** (Motorola codename **avr**), with the stock CN game features (Game Assistant, MAXE, Motorola performance / throttling services from W3WWL36.65-48-7) ported in.

## Base GSIs

Each release has one image per base ROM. All base GSIs are built by **Doze-off** — many thanks.

| ROM | Source |
|---|---|
| crDroid | https://github.com/Doze-off/crdroid_gsi_treble |
| Lunaris | https://github.com/Doze-off/Lunaris-AOSP_gsi |
| EvolutionX | https://github.com/Doze-off/EvoX_treble |
| Infinity-X | https://github.com/Doze-off/ProjectInfinity-X_gsi |

Please report problems of the base ROM itself to its author, and problems of the avr fixes here.

## Download

Get the latest release from [Releases](../../releases):

- `<rom>-a16-gsi-go-gapps.img.xz` — the GSI image for that base ROM (xz compressed)
- `checksums.txt` — SHA-256 of the compressed and decompressed images

## Flashing

Flash from fastbootd:

```
xz -d <rom>-a16-gsi-go-gapps.img.xz
fastboot reboot fastboot
fastboot flash system <rom>-a16-gsi-go-gapps.img
```

## What is fixed / added (highlights)

- Under-display fingerprint (local HBM, screen-off unlock), lockscreen icon size
- Game Assistant with game toolbar (screenshot, screen / shadow recording with sound, cleaner, FPS, temperature), MAXE performance modes, per-game refresh rate, new games added automatically
- Ultra-wide camera, NFC
- Settings > Battery: **Battery protection** (charge limit 50-95 %) and **Bypass charging** (with a Quick Settings tile)
- LTPO: the panel drops to 1 Hz when the screen is completely still, normal 24-120 Hz VRR otherwise
- Brightness curve and HDR boost, SurfaceFlinger frame timing, faster recents button
- OLED burn-in protection: the whole status bar, the navigation bar and the lock screen move a few pixels over time (plus the Android standard AOD / lock screen shift)
- **AVR repair tool** (app list): shows whether every fix is running and repairs the usual problems (game features stopped by the start guard, display settings left off), no root

See each release note for the changes of a release, and [修正内容.md](修正内容.md) for every modification made to the images (Japanese / English).

> **Note on the LTPO display (1 Hz):** the GSI ROM reports the panel's 1 Hz mode as a 120 Hz refresh rate, but the panel actually runs at 1 Hz, so there is no problem. Even if the refresh rate shows 120 when the phone is left idle, it does not mean 120 Hz is being used — it is actually running at 1 Hz, so there is no need to worry.

## Notes

- **avr only.** Do not flash on other devices.
- Infinity-X: mobile data does not connect (the SIM is detected). Not in the latest release; the older images are still in earlier releases.
- Flash at your own risk.

---

# 日本語

[English](#gsi-go-avr) | **日本語**

**Lenovo Legion Y70 2026**（Motorola のコードネーム **avr**）向けに修正した Android 16 GSI のイメージです。中国版純正（W3WWL36.65-48-7）のゲーム機能（ゲームアシスタント、MAXE、Motorola の性能・スロットリング制御）を移植しています。

## ベースの GSI

リリースごとに、ベース ROM ごとのイメージがあります。ベースの GSI はすべて **Doze-off** さんによるものです。感謝します。

| ROM | 配布元 |
|---|---|
| crDroid | https://github.com/Doze-off/crdroid_gsi_treble |
| Lunaris | https://github.com/Doze-off/Lunaris-AOSP_gsi |
| EvolutionX | https://github.com/Doze-off/EvoX_treble |
| Infinity-X | https://github.com/Doze-off/ProjectInfinity-X_gsi |

ベース ROM 自体の不具合は配布元へ、この機種向けの修正の不具合はこちらへお願いします。

## ダウンロード

[Releases](../../releases) から最新版をダウンロードしてください。

- `<ROM名>-a16-gsi-go-gapps.img.xz`：そのベース ROM の GSI イメージ（xz 圧縮）
- `checksums.txt`：圧縮・展開後のイメージの SHA-256

## 焼き方

fastbootd から焼いてください。

```
xz -d <ROM名>-a16-gsi-go-gapps.img.xz
fastboot reboot fastboot
fastboot flash system <ROM名>-a16-gsi-go-gapps.img
```

## 主な修正・追加

- 画面内指紋（ローカル HBM、画面オフからの解除）、ロック画面のアイコンの大きさ
- ゲームアシスタントとゲームツールバー（スクリーンショット、画面録画・シャドウ録画（音声付き）、クリーナー、FPS、温度）、MAXE の性能モード、ゲームごとのリフレッシュレート、新しいゲームの自動追加
- 広角カメラ、NFC
- 設定 > 電池：**電池保護**（充電上限 50〜95%）と **バイパス給電**（クイック設定タイル付き）
- LTPO：画面が完全に止まると 1 Hz、それ以外は 24〜120 Hz の可変リフレッシュ
- 輝度カーブと HDR の明るさ、SurfaceFlinger のフレームタイミング、履歴ボタンの反応
- 有機 EL の焼き付き対策：ステータスバー全体・ナビゲーションバー・ロック画面を少しずつずらす（Android 標準の常時表示／ロック画面のずらしも有効）
- **AVR 修復ツール**（アプリ一覧）：すべての修正が動いているかを表示し、よくある不具合（安全装置で止まったゲーム機能、オフのままの画面の設定）を直す。root 不要

リリースごとの変更点は各リリースノートを、イメージに加えた変更の全一覧は [修正内容.md](修正内容.md)（日本語・英語）を見てください。

> **LTPO ディスプレイ（1 Hz）についての注意：** GSI の ROM では、パネルの 1 Hz モードが 120 Hz のリフレッシュレートとして表示されますが、実際には 1 Hz で動いているので問題ありません。放置したときにリフレッシュレートが 120 と表示されても 120 Hz で動いているわけではなく、実際には 1 Hz なので心配はいりません。

## 注意

- **avr 専用です。** 他の端末には焼かないでください。
- Infinity-X：SIM は認識されますがモバイルデータがつながりません。最新のリリースには入れていません（以前のイメージは過去のリリースにあります）。
- 書き込みは自己責任で行ってください。

<img width="432" height="432" alt="HCLアイコン" src="https://github.com/user-attachments/assets/dc713158-4e0f-406d-80d0-cc5117a28e2d" />

# HyperChargeLimit

English description: see the [English](#english) section at the bottom of this README.

HyperOS の「バッテリー保護」が固定している充電上限 (80%) を、
好きな値 (20〜100%、スライダーで設定) に変更する LSPosed モジュール。
Kotlin + Modern Xposed API (libxposed) 102 で実装。

## v1.4.0 の変更点
- アイコンの背景を白から黒に変更
- 設定画面の文案をシステム言語に追従させた (英語環境では英語で表示。日本語がデフォルト)

## v1.3.9 の変更点
- v1.3.3 をベースに、アイコンだけを変更。初期と同じベクター
  (VectorDrawable) 形式のまま、電池+稲妻のイラストに似せて描き直した
  (背景は白)。機能は v1.3.3 から変更なし

## v1.3.3 の変更点
- 設定画面がシステムのライト/ダークモードに追従するようにした
  (背景・文字・スライダーの色が切り替わる。ダーク時は AMOLED 向けに真っ黒)

## v1.3.2 の変更点
- 設定の保存が実際にはできていなかった問題を修正 (アプリがクラッシュする
  場合もあった)。Settings.System への書き込みは Android の制限で通常
  アプリからは拒否されるため、保存方式をモジュール内蔵の保存領域 +
  ContentProvider に変更。「システム設定の変更」の許可も不要になった

## v1.3.1 の変更点
- 能動適用の可否判定を、getMiChargePath の戻り値ベースから
  「set フックが最後に観測したモード」ベースに変更。
  実機ログで get の戻り値が set と別形式 ("16") だと判明し、
  v1.3 では能動適用が常にスキップされていたため

## 免責事項
使用は自己責任でお願いします。
本モジュールの使用によって生じた不具合・損害に
ついて、作者は責任を負いません。

## ライセンス・出典
- 本プロジェクトは Apache License 2.0 の下で公開しています
  (全文は同梱の LICENSE ファイルを参照)
- 本モジュールのコードは独自実装。充電制御の値エンコード
  (上限% を上位ビットに格納する方式) は、
  HyperSmartCharge ([buffcow](https://github.com/buffcow/HyperSmartCharge),
  Apache License 2.0) で知られた手法を参考にした
- アイコンは Pngtree のフリー素材イラストを基に、ベクター形式で描き直したもの
- 
  (https://pngtree.com/freepng/full-battery-charging-icon-with-lightning-bolt-power-symbol_24345457.html)
- 依存ライブラリ: libxposed API (Apache License 2.0) を
  compileOnly で使用

前提:
- 端末に「バッテリー保護」(充電上限) 機能があること
  (設定 → バッテリー → バッテリー保護 が表示される機種)
- API 102 対応の LSPosed フレームワーク

動作確認　Xiaomi 17Ultra HyperOS3

## 使い方

1. APK をインストール
2. LSPosed マネージャーでモジュールを有効化し、
   スコープで **セキュリティセンター** (`com.miui.securitycenter`) を選ぶ
   (scope.list で推奨スコープとして宣言済み)
3. 端末を再起動 (またはセキュリティセンターを強制停止して開き直す)
4. モジュールアプリ「HyperChargeLimit」を開き、スライダーで上限%を決める
   (スライダーを離した時点で保存される)
5. 設定 → バッテリー → バッテリー保護 を ON にする
   (既に ON の場合は OFF→ON し直すとすぐ反映される)

---

## English

# HyperChargeLimit

An LSPosed module that changes the charging limit fixed at 80% by HyperOS's
"Battery protection" to any value you like (20-100%, set with a slider).
Implemented in Kotlin with the Modern Xposed API (libxposed) 102.

## What's new in v1.4.0
- Changed the launcher icon background from white to black
- The settings screen now follows the system language
  (shown in English on English systems; Japanese by default)

## What's new in v1.3.9
- Icon only: based on v1.3.3, the icon was redrawn to resemble a
  battery-and-lightning-bolt illustration, still as a vector (VectorDrawable)
  like the original (white background). No functional changes from v1.3.3

## What's new in v1.3.3
- The settings screen now follows the system light/dark mode
  (background, text and slider colours switch; pure black in dark mode
  for AMOLED)

## What's new in v1.3.2
- Fixed settings not actually being saved (the app could also crash).
  Writes to Settings.System are rejected for ordinary apps by an Android
  restriction, so storage was changed to the module's own storage plus a
  ContentProvider. The "modify system settings" permission is no longer
  needed either

## What's new in v1.3.1
- Proactive application is now decided from "the mode the set hook last
  observed" instead of the return value of getMiChargePath. Device logs
  showed get returns a different format ("16") than set, so in v1.3
  proactive application was always being skipped

## Disclaimer
This module is provided "as is", without any warranty. Use it
at your own risk. The author takes no responsibility for any
damage or malfunction caused by using this module.

## License / Credits
- This project is released under the Apache License 2.0
  (see the LICENSE file included in the repository for the full text)
- The module's code is an original implementation. The charge-control
  value encoding (storing the limit % in the upper bits) is based on the
  method known from HyperSmartCharge by [buffcow](https://github.com/buffcow/HyperSmartCharge)
  (Apache License 2.0)
- The icon was redrawn in vector form based on a free illustration
  from Pngtree
  (https://pngtree.com/freepng/full-battery-charging-icon-with-lightning-bolt-power-symbol_24345457.html)
- Dependency: libxposed API (Apache License 2.0), used as compileOnly

Requirements:
- The device has the "Battery protection" (charging limit) feature
  (models where Settings → Battery → Battery protection is shown)
- An API 102-capable LSPosed framework

Tested on: Xiaomi 17 Ultra, HyperOS 3

## How to use

1. Install the APK
2. Enable the module in the LSPosed manager and select
   **Security Center** (`com.miui.securitycenter`) in its scope
   (already declared as the recommended scope in scope.list)
3. Reboot the device (or force-stop Security Center and reopen it)
4. Open the "HyperChargeLimit" app and set the limit with the slider
   (the value is saved when you release the slider)
5. Turn on Settings → Battery → Battery protection
   (if it is already ON, toggling it OFF → ON applies the new value
   right away)

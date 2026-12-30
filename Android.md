# Zeta Mesh 0.7.4 · Android ARM64

**Android 9+**　·　`org.ccdev.zetamesh`　·　[下載 · Download](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.4)  
**Translation set 2026.12.30.4**　·　HK v6-hk5 · TW v6-tw3 · EN v6-en4

Android 只支援套用補丁及四人房間連線測試。同步對戰及電腦接手功能需要四部電腦。  
Android supports **patching and room checks only**. Synchronized matches and CPU takeover require [four desktops](README.md). iOS and iPadOS are unsupported.

三種語言都可以直接匯入今版譯本。單機請在模擬器重新開機，主選單按 1P **SELECT**。  
All three editions use the same discs as desktop Mesh. To use the offline menu, boot the ISO directly in your emulator and press player 1 **SELECT** at the main menu. Skip old save states.

今版已修正 Android 連線功能啟動時讀取英文版本號嘅問題。更新後請重新匯入今版譯本。  
This release fixes an Android startup error caused by the English edition number. Import a current ISO after updating.

## 安裝及匯入 · Install and import

1. 先核對發佈頁及 `SHA256SUMS.txt` 的 SHA-256，再按檔名核對 APK。預留至少 4 GB。  
   Check `SHA256SUMS.txt` against the release page, then verify `Zeta-Mesh-0.7.4-android-arm64.apk` before installing. Leave at least 4 GB free.
2. 介面及遊戲語言分開設定。選香港繁中、台灣繁中或英文，再匯入自己備份的日版 SLPS-25305 v1.01 原檔。  
   Choose the interface independently of the game language. Pick HK, TW or English for your game and import your own clean Japanese SLPS-25305 v1.01 ISO.
3. 已製作譯本可選「已翻譯 ISO」。重新匯入會取代程式內的副本。更新、轉語言或核對失敗時，請由日版原檔重新製作。  
   For an exact translated image below choose **Already patched**. Each import replaces the app’s private copy. Keep your original and repatch from it for updates, language changes or failed checks. Some Japanese text remains.

## 建立私人房 · Check a private room

- 四人使用同一個可信任的私人 Wi-Fi 和 Zeta Mesh 0.7.4。電腦版要選「只測試連線」。  
  Use the same trusted private Wi-Fi and Zeta Mesh 0.7.4 on all four devices. Set any desktops to **Room check**.
- 房主只把私人房的完整 `zgp://` 邀請傳給三位朋友。其餘三人貼上邀請，測速後加入。  
  Host a private room and send the full `zgp://` invitation only to your three friends. Guests paste it, check the connection and join.
- 保持程式開啟。成功後四人可於兩分鐘內選擇再測試。清除程式資料會移除本機玩家編號、封鎖名單及匯入的副本。  
  Keep the app open. All four can vote to repeat a successful test within two minutes. Stop ends the session. Clearing app data removes the local player ID, block list and imported copy.

語音只適用於電腦版。  
Voice chat is available on desktop only.

## 光碟核對 · Disc checks

**SLPS-25305 v1.01** · 日版原碟 / Original Japanese ISO  
SHA-256 `b064e328e7137b30c4fc4ca68b4b395f357f4a597e7f88f3c5f3a912cae995b5`  
CRC-32 `D49BFA19`

| 譯本 · Language | 修訂 · Revision | PCSX2 CRC | ISO CRC-32 | 翻譯版 · Translated ISO SHA-256 |
| --- | --- | --- | --- | --- |
| zh-HK | v6-hk5 | `622AD54A` | `FDF10531` | `3d157e4910b10ce23ec540c477b1a2c73bb0b5d22f4f9d90682aca3fac84d0a9` |
| zh-TW | v6-tw3 | `F2833776` | `7FF729D8` | `144f6b59b987ff220d0a1bff374ab1ca64c5c6f0f6e719c6819f8bb8415cdea4` |
| en | v6-en4 | `98B94F0B` | `43928FFD` | `0dda4ad3a9ed8bcdc72b8aeb15703758639d647b1026bfd75600c7e8f1453033` |

[台灣繁中・日本語・完整說明 · Full guide and test limits](README.md)  
© 2026 CC Dev Project · [CC Dev Project Noncommercial License 1.0](LICENSE.md)

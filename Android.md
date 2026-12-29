# Zeta Mesh 0.7.1 · Android ARM64

**Android 9+**　·　`org.ccdev.zetamesh`　·　[下載 · Download](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.1)  
**Translation set 2026.12.29.2**　·　HK v6-hk3 · TW v6-side7b · EN v6-side7b

Android 只支援套用補丁及四人房間連線測試。同步對戰及電腦接手功能需要四部電腦。  
Android supports **patching and room checks only**. Synchronized matches and CPU takeover require [four desktops](README.md). iOS and iPadOS are unsupported.

## 安裝及匯入 · Install and import

1. 先核對發佈頁及 `SHA256SUMS.txt` 的 SHA-256，再按檔名核對 APK。預留至少 4 GB。  
   Check `SHA256SUMS.txt` against the release page, then verify `Zeta-Mesh-0.7.1-android-arm64.apk` before installing. Leave at least 4 GB free.
2. 介面及遊戲語言分開設定。選香港繁中、台灣繁中或英文，再匯入自己備份的日版 SLPS-25305 v1.01 原檔。  
   Choose the interface independently of the game language. Pick HK, TW or English for your game and import your own clean Japanese SLPS-25305 v1.01 ISO.
3. 已製作譯本可選「已翻譯 ISO」。重新匯入會取代程式內的副本。更新、轉語言或核對失敗時，請由日版原檔重新製作。  
   For an exact translated image below choose **Already patched**. Each import replaces the app’s private copy. Keep your original and repatch from it for updates, language changes or failed checks. Some Japanese text remains.

## 建立私人房 · Check a private room

- 四人使用同一個可信任的私人 Wi-Fi 和 Zeta Mesh 0.7.1。電腦版要選「只測試連線」。  
  Use the same trusted private Wi-Fi and Zeta Mesh 0.7.1 on all four devices. Set any desktops to **Room check**.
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
| zh-HK | v6-hk3 | `36936FE0` | `7B23FA01` | `53a26dd49697c41510ad170fb5a6a8c3d9a57f11aaac3e5c0841cc1a88efc91d` |
| zh-TW | v6-side7b | `897E370B` | `5B644785` | `803cef659f90b5a1688522181242d38c22c640230564a24d4fef3c43948ed4f0` |
| en | v6-side7b | `C362B340` | `8344B2E4` | `d5ba84b9eb9ce981b1d530bf81c18377895e2cc5d6cb6483c5565b576027804e` |

[台灣繁中・日本語・完整說明 · Full guide and test limits](README.md)  
© 2026 CC Dev Project · [CC Dev Project Noncommercial License 1.0](LICENSE.md)

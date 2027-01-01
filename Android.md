# Zeta Mesh · Android ARM64

## Zeta Mesh 對戰預覽版 · Battle preview

**Mac 0.9.0 + Android 0.8.0**　·　HK v6 · TW v6 · EN v6

| 逐步圖解 · Setup guides | 香港繁中 | 台灣繁中 | English |
| --- | --- | --- | --- |
| Desktop · Mac | [電腦開房與對戰](docs/desktop/README.md) | [電腦開房與對戰](docs/desktop/zh-TW.md) | [Host and play on Mac](docs/desktop/en.md) |
| Android · RG477M | [掌機設定與連線](docs/android/README.md) | [掌機設定與連線](docs/android/zh-TW.md) | [Set up and join on Android](docs/android/en.md) |

> [!TIP]
> **[下載對戰預覽版 · Download preview](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.9.0-preview)**　·　[離線教學 · Offline guides (ZIP)](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/download/v0.9.0-preview/Zeta-Mesh-0.9.0-Android-Mac-Guides.zip)
>
> 同朋友對戰，兩邊都要用預覽版。第一次玩建議連同一個 Wi-Fi，Mac 開私人房，揀單挑或者每邊加一個電腦隊友。如要離線睇教學，解壓後開啟 `START-HERE.txt`。
>
> 雙方請使用預覽版。Mac 與 RG477M 已在同一個 Wi-Fi 完成對戰與同房再戰，遊戲速度約為正常的一半。尚未實測 5G 或四位真人連線。
>
> Use the preview on **both** devices. Start on the same Wi-Fi with PCSX2 2.8.2 on Apple silicon and ARMSX2 3.1 on Android ARM64. A Mac and RG477M completed a match and rematch at roughly half speed. 5G and four separate players still need testing. For offline reading, extract the guide ZIP and open `START-HERE.txt`.

## 0.7.6 · 穩定版 · Stable Android

**Android 9+**　·　`org.ccdev.zetamesh`　·　[下載 · Download](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.6)  
**HK v6 · TW v6 · EN v6**

Android 0.7.6 只支援套用補丁及四人房間連線測試。同步對戰及電腦接手功能需要四部電腦。  
Android 0.7.6 supports **patching and room checks only**. Synchronized matches and CPU takeover require [four desktops](README.md). iOS and iPadOS are unsupported.

三種語言都可以直接匯入今版譯本。單機請在模擬器重新開機，喺主選單或任務地圖等候操作時按 1P **SELECT**。  
All three editions use the same discs as desktop Mesh. To use the offline menu, boot the ISO directly in your emulator and press player 1 **SELECT** at the main menu or while the mission map is idle. Skip old save states.

香港版補回任務劇情同目標嘅廣東話翻譯。三個版本由設定返回主選單後都可以再用 SELECT。開啟分數秘技後，過關賺到超過 9,999 嘅分數會保留。  
The HK edition adds Cantonese story captions and mission objectives. In all three editions, SELECT works after leaving Settings and the points option preserves scores above 9,999.

## 安裝及匯入 · Install and import

1. 先核對發佈頁及 `SHA256SUMS.txt` 的 SHA-256，再按檔名核對 APK。預留至少 4 GB。  
   Check `SHA256SUMS.txt` against the release page, then verify `Zeta-Mesh-0.7.6-android-arm64.apk` before installing. Leave at least 4 GB free.
2. 介面及遊戲語言分開設定。選香港繁中、台灣繁中或英文，再匯入自己備份的日版 SLPS-25305 v1.01 原檔。  
   Choose the interface independently of the game language. Pick HK, TW or English for your game and import your own clean Japanese SLPS-25305 v1.01 ISO.
3. 已製作譯本可選「已翻譯 ISO」。重新匯入會取代程式內的副本。更新、轉語言或核對失敗時，請由日版原檔重新製作。  
   For an exact translated image below choose **Already patched**. Each import replaces the app’s private copy. Keep your original and repatch from it for updates, language changes or failed checks. Some Japanese text remains.

## 建立私人房 · Check a private room

- 四人使用同一個可信任的私人 Wi-Fi 和 Zeta Mesh 0.7.6。電腦版要選「只測試連線」。  
  Use the same trusted private Wi-Fi and Zeta Mesh 0.7.6 on all four devices. Set any desktops to **Room check**.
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
| zh-HK | v6 | `9754ADFA` | `30891A5F` | `383f05f1c0ac150e28721a93fe282c75fa4690137593eb2fe3453cd79880b558` |
| zh-TW | v6 | `4F57247D` | `CF8F780F` | `5190ecc2dea071497eb4d34daffaa4b7859fcb5f2969ac99585ce4edd215c4ea` |
| en | v6 | `25695BC0` | `3ADCD162` | `a956873a5f7bb9df4b2d579685c766a4555c54d9992f6bb666c0cf3efbdfa388` |

[台灣繁中・日本語・完整說明 · Full guide and test limits](README.md)  
© 2026 CC Dev Project · [CC Dev Project Noncommercial License 1.0](LICENSE.md)

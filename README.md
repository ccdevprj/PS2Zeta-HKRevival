# PS2 · Z Gundam · A.E.U.G. vs. Titans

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

## 0.7.6 · 穩定版及翻譯工具 · Stable apps and patchers

**[下載 · Download Zeta Mesh 0.7.6](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.6)**　·　[Android](Android.md)　·　[台灣繁中 / 日本語](#quick-guides)

| 用途 · Choose a download | 檔案 · Release asset |
| --- | --- |
| 單機翻譯 · Offline patching | `Zeta-Patchers-HK-v6-TW-v6-EN-v6.zip` · macOS 12+ Universal / Windows x64 / Python 3.10+ |
| 四人對戰 · Desktop 2v2 | Zeta Mesh 0.7.6 · macOS ARM64 / Windows x64 / Linux x64 or ARM64 |
| 匯入及連線測試 · Import and room checks | Zeta Mesh 0.7.6 · Android 9+ ARM64 |
| 檔案核對 · Verify downloads | `SHA256SUMS.txt` |

**HK v6 · TW v6 · EN v6**　·　[遊戲畫面 · Gameplay](#gameplay)  
**日版 PS2 · Japanese PS2**　SLPS-25305 v1.01

**每種語言只需一個 ISO · One ISO per language**

- **單機**　直接開啟譯本，喺主選單或者任務地圖（等候操作時），用 1P 按 **SELECT** 開秘技選單。↑↓ 揀項目，←→ 改設定，△ 全關，× 返回。請另存進度。
- **連線**　四人更新至同一版電腦 Mesh，各自匯入平時單機用嘅譯本。每人可以用唔同語言。開局同留房再戰都會自動清除七項秘技並鎖住選單。檢查失敗會停止對戰。
- **Offline**　Start the ISO directly. At the main menu or while the mission map is idle, press **SELECT** on controller 1. Use ↑↓ to choose, ←→ to change, △ to reset all and × to close. Keep a separate save.
- **LAN**　Update all four desktop Mesh clients and choose the same ISO you use offline. Languages can differ. Mesh clears all seven built-in cheats, disables their menu and checks the lock throughout each battle and rematch. A failed check stops play. To play offline again, close Mesh and start the ISO fresh. Skip old save states.

## 今次更新 · What changed

今次統一咗翻譯版本號碼，亦加咗十張香港版遊戲畫面。如果現有譯本嘅 SHA-256 同下表一致，就可以繼續用，毋須改名或者再套補丁。連線時請四位玩家一齊更新電腦版 Mesh。

This update simplifies translation labels and adds ten HK gameplay screenshots. The game data is unchanged from [the previous release](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.5). If your ISO matches the full SHA-256 below, keep it. No renaming or repatching is needed. All four desktop players should update Mesh together.

## 任務模式 · Mission Mode

香港版補回任務劇情同目標嘅廣東話翻譯。三個版本由設定返回主選單後都可以再用 SELECT。開啟分數秘技後，過關賺到超過 9,999 嘅分數會保留。  
The HK edition adds Cantonese story captions and mission objectives. In all three editions, SELECT works after leaving Settings and the points option preserves scores above 9,999.

輸入機師名時揀「隨機」或 Auto，再按 ○ 換名。仍有部分日文，請自備遊戲、BIOS 同模擬器。  
Choose Auto at pilot name entry and press ○ again to cycle names. Some Japanese remains. Supply your own game, BIOS and emulator.

下載後，用發佈頁的 SHA-256 核對 `SHA256SUMS.txt`，再按檔名核對 ZIP 或 APK。核對失敗請勿使用。  
First check `SHA256SUMS.txt` against the SHA-256 on the release page. Then match your ZIP or APK by filename. If the hashes differ, stop and download again.

<a id="gameplay"></a>

## 遊戲畫面 · Gameplay

**HK v6**　·　PCSX2 2.8.2　·　任務模式 · Mission Mode　·　[下載 · Download](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.7.6)

| 任務過程 · Campaign | 出擊與戰果 · Battles and results |
| --- | --- |
| [![Lunar combat](https://github.com/user-attachments/assets/43e79aac-1482-4618-89d1-3d09bd8316c7)](https://github.com/user-attachments/assets/43e79aac-1482-4618-89d1-3d09bd8316c7)<br>月面戰鬥 · Lunar combat | [![Second sortie](https://github.com/user-attachments/assets/ed3bc4b3-281b-4190-80e6-dda13b4220a6)](https://github.com/user-attachments/assets/ed3bc4b3-281b-4190-80e6-dda13b4220a6)<br>第二次出擊 · Second sortie |
| [![Story subtitles](https://github.com/user-attachments/assets/04861792-6731-4ff3-8322-1738a121bbf8)](https://github.com/user-attachments/assets/04861792-6731-4ff3-8322-1738a121bbf8)<br>宇宙世紀 0087 · Story subtitles | [![AEUG mission map](https://github.com/user-attachments/assets/d35370dc-d472-4eb0-be54-013677d97d6c)](https://github.com/user-attachments/assets/d35370dc-d472-4eb0-be54-013677d97d6c)<br>奧干作戰地圖 · AEUG mission map |
| [![Training manoeuvres](https://github.com/user-attachments/assets/538f2ef0-f485-4ef9-8ac3-3422935b1bd8)](https://github.com/user-attachments/assets/538f2ef0-f485-4ef9-8ac3-3422935b1bd8)<br>訓練場機動 · Training manoeuvres | [![Mission success](https://github.com/user-attachments/assets/e5303c57-b9b9-4851-81b0-5708a6d426b1)](https://github.com/user-attachments/assets/e5303c57-b9b9-4851-81b0-5708a6d426b1)<br>作戰成功 · Mission success |
| [![Battle report](https://github.com/user-attachments/assets/d9ca0cfd-1ce3-4d82-baff-13a4f46f5759)](https://github.com/user-attachments/assets/d9ca0cfd-1ce3-4d82-baff-13a4f46f5759)<br>首戰戰果 · Battle report | [![Points carried forward](https://github.com/user-attachments/assets/7210fba5-d4c7-41a0-aa9f-b690f79b10d5)](https://github.com/user-attachments/assets/7210fba5-d4c7-41a0-aa9f-b690f79b10d5)<br>過關後保留 10,009 點 · Points carried forward |
| [![Next mission briefing](https://github.com/user-attachments/assets/a03bd037-f188-4734-b431-e6c08e29aab1)](https://github.com/user-attachments/assets/a03bd037-f188-4734-b431-e6c08e29aab1)<br>下一關作戰說明 · Next mission briefing | [![Offline practice menu](https://github.com/user-attachments/assets/34ff5413-db17-4fc1-998d-d3370b4e3970)](https://github.com/user-attachments/assets/34ff5413-db17-4fc1-998d-d3370b4e3970)<br>任務地圖秘技選單 · Offline practice menu |

## 製作翻譯版 · Patch your disc

1. 核對自己備份的**未修改日版 ISO**，預留至少 4 GB。每次更新或轉換語言都要由原檔重新製作。  
   Check your own **clean Japanese SLPS-25305 v1.01** image against the [ISO hashes](#disc-checks). Leave at least 4 GB free per copy. Keep the original. Always repatch from it when updating or switching languages.
2. **製作譯本**　解壓縮翻譯套裝，喺 Apps 揀系統同語言，雙擊光碟圖示，揀原檔另存新檔。亦可以使用下方 Python 3.10+ 指令。  
   **Patch your ISO**　Extract the translation ZIP. Under Apps, pick your platform and language, double-click the disc icon and save a new file. For Linux or command-line use, run this Python 3.10+ example from the extracted folder. On Windows use `py -3` in place of `python3`.

   ```sh
   python3 apply.py "Original.iso" Zeta-zh-HK-v6.bps "Zeta-zh-HK-v6.iso"
   ```

   台灣版及英文版請按下表更換 BPS 檔及輸出檔名。完成核對後，用模擬器開啟新 ISO。  
   For TW or English use the corresponding BPS below and change the output name. Boot the verified new ISO in your emulator.
3. **跟朋友玩**　Mesh 已包括同一套補丁。選擇原碟及翻譯語言，開房或加入時會另存副本。也可以直接選擇下表核對無誤的譯本。  
   **Playing with friends**　Mesh includes the same patches. Select the original and a patch language. Mesh makes a separate copy when you host or join. An imported ISO matching the table keeps its own game language.

畫面示例來自較早版本，版本號以本頁為準。  
Screenshots show an earlier interface. Use the version numbers above.

<img src="https://github.com/user-attachments/assets/649f65b6-bd76-482f-87da-cbdd840a9c75" width="544" alt="Zeta HK v6 macOS patcher and output filename" />

*圖中的檔名和網絡地址只供示範。請選擇本機 ISO 或貼上完整路徑，並選擇自己的區域網絡。*  
*The screenshots use an example filename and LAN address. Browse for your ISO or paste its full path, then select your own network.*

## 四人對戰 · Desktop LAN 2v2

四位玩家各用一部電腦，在同一個可信任的私人區域網絡使用 **Zeta Mesh 0.7.6**。全房可混用港、台及英文譯本。介面、遊戲、溝通及房間語言可分開選擇。  
Use **four desktops on one trusted LAN**, all with the same game, Mesh version and mode. Each player has their own view. HK, TW and English ISOs work together. You can switch the interface between 香港繁中, 台灣繁中 and English independently of the ISO, spoken language and room preference.

解壓縮整個套裝，開啟程式，保留本機瀏覽器控制頁。  
Extract the whole desktop ZIP and keep the local control page open. On Apple silicon open `Zeta Mesh.app` (ad hoc signature), on Windows x64 run `ZetaMesh.exe` (unsigned), or on Linux start `./zetamesh` from the folder for your architecture.

<img src="https://github.com/user-attachments/assets/5c9fbd88-411f-4e1c-9d04-aa1f6f49aed3" width="720" alt="Zeta Mesh 香港繁中四人對戰設定" />

<details>
<summary>台灣繁中 · 查看對戰設定</summary>

<img src="https://github.com/user-attachments/assets/59cc6bcb-b2c8-412e-b4c8-3c5a0ec1facd" width="720" alt="Zeta Mesh 台灣繁中介面" />

</details>

<details>
<summary>English · View desktop setup</summary>

<img src="https://github.com/user-attachments/assets/de942f4d-024a-4b02-bf42-198e0032a3bc" width="720" alt="Zeta Mesh desktop setup in English" />

</details>

### 建立私人房 · Invite your friends

| 步驟 | 香港繁中 | English |
| --- | --- | --- |
| 1 | 選擇網絡、ISO 和「四人對戰」，填入 PCSX2 2.8.2 及自備 4 MiB BIOS 的完整路徑。請先關閉其他模擬器視窗。 | Close other emulator sessions. Choose your LAN address, ISO and **Desktop 2v2**. Pick a non-portable PCSX2 2.8.2 executable (the app on Mac) and your own 4 MiB BIOS, or paste their full paths. |
| 2 | 房主建立私人房，只將完整的 `zgp://` 邀請私下傳給三位朋友。 | Host an **Invite only** room. Share the full `zgp://` invitation privately with your three friends. Private rooms stay off the LAN list. |
| 3 | 其餘三人貼上邀請，測速加入。六條連線都要通過。 | Guests paste the invitation and join. All six links must pass. |
| 4 | 投票選場，再選機體及適用武器，按「確認出擊」。選場及選機各限三分鐘。 | Preview the roster, vote for a stage, then choose a unit and any available weapon. Select **Lock in**. Each phase lasts up to three minutes. |
| 5 | 等四人確認及遊戲自動啟動，進入戰場後才操作。1P、2P 對 3P、4P。 | Wait until all four confirm and PCSX2 starts automatically. Players 1 and 2 face 3 and 4. Wait for the battlefield before touching controls. |

**百式 / 高渣古**　兩者都可選武器。想用高渣古改，先選「高渣古」，再選「高渣古改 · 鐳射發射器」。  
**Hyaku Shiki / Hizack**　Both have weapon choices. For **Hizack Custom**, pick **Hizack** and then **Hizack Custom · Beam Launcher**.

票數最多的戰場勝出。平票時首局由 1P 起計，往後每局順延一位，取首個投給平票戰場的選擇。  
The most votes win. For a tie, read the votes in seat order and use the first vote for a tied stage. Start at seat 1 in round one, seat 2 in round two and so on, wrapping after seat 4.

**操作**　切換到 PCSX2，用方向鍵及 I、J、K、L，或第一個手掣的十字掣及面掣。連線設定停用秘技和記憶卡。請勿暫停或讀取即時存檔。  
**Controls**　Focus PCSX2. Use the first SDL controller’s D-pad and face buttons, or the arrow keys with **I** △, **J** □, **K** × and **L** ○. Mesh uses a temporary profile with cheats and memory cards disabled. The kit contains unified translations only. Mesh rejects unsupported images, including cheat editions. Avoid pausing or loading a save state.

**語音及再戰**　在瀏覽器加入語音，可靜音或按住 V 發言，對戰時亦可按住 R3。四人完成一局後，核對結果碼，兩分鐘內全數同意便可留房再戰。  
**Voice and rematch**　Join voice in the browser. You can listen, mute or hold **V** to talk. During battle you can also hold **R3**. If all four finish, compare result codes and vote within two minutes to play again in the same room.

> **下次更新 · Team-only voice chat**  
> 目前電腦版使用全房語音。下次更新計劃加入隊內語音，讓你只跟隊友通話。  
> Desktop voice chat currently includes the whole room. The next Mesh update is planned to add team-only voice chat so you can talk privately with your teammate.

### 一人斷線，電腦接手 · Mesh CPU takeover

只限電腦版對戰進行中。一人斷線（包括房主），餘下三人必須對斷線座位及操作紀錄達成一致，Mesh 才會接手。再有一人斷線、紀錄不符或逾時，對戰即告結束。電腦接手打完一局後，請重新開四人房。

During active desktop combat, if one player drops out, even the host, the three survivors must agree on the lost seat and input history. Mesh can then generate controls for that unit and finish the round as **2v1 + CPU**. A second loss, mismatch or timeout ends the battle. Stay connected during setup and results. **Create a new four-player room after a CPU finish.** The translation patch alone cannot take over a seat.

### 連線貼士 · Connection tips

- 找不到房間時，核對版本、網絡、模式及邀請。避免使用會隔離裝置的訪客 Wi-Fi。  
  Check the version, LAN, mode and invitation. Avoid guest Wi-Fi that isolates devices. A green probe requires five replies with a median below 50 ms and a spread of at most 20 ms.
- 快速配對只搜尋區域網絡內的公開房，優先選人數多、延遲低的房間。沒有合適房間時會建立公開房。  
  **Quick match** prefers compatible public LAN rooms with more players, then lower latency. If none pass, it creates a public LAN room. There is no internet matchmaking.
- 玩家編號及封鎖名單儲存在本機，請勿分享個人設定。  
  Your random player ID and block list are local. Keep your profile private. You can block recent players after leaving.
- 只測試連線時，所有電腦都要選取相同模式。Android 只可匯入、套用補丁及測試房間。  
  Select **Room check** on every desktop for a 600-step test without PCSX2. [Android](Android.md) supports patching and room checks only. iOS and iPadOS are unsupported.

<details>
<summary>機體及戰場 · 47 selectable units and variants · 23 stages</summary>

**Units and variants** · Gundam, Guncannon, GM, Zaku I, Zaku II, Char's Zaku, Gouf, Dom, Rick Dom, Gelgoog, Char's Gelgoog, Gyan, Gogg, Acguy, Z'Gok, Char's Z'Gok, Zock, Guntank, Zeong, Gundam Ground, GM Ground, Gundam Mk-II, GM II, Rick Dias, Hyaku Shiki, Nemo, Z Gundam, Methuss, Dijeh, Hizack, Galbaldy Beta, Marasai, Messala, Asshimar, Gaplant, Psycho Gundam, Gabthley, Hambrabi, Baund Doc, The O, Qubeley, Baund Doc (B), Rick Dias (B), Hizack (B), Super Gundam, Ball, G-Defenser

**Stages** · Green Noa 1, Jaburo, Hong Kong City, Kilimanjaro, Moon, Inside Colony Laser, Orbit, Side 2 Area, Green Noa Sector, Zedan Gate, Gryps Sector, Kennedy Port, Dakar, Jaburo Below, Odessa, Belfast, Seattle, Grand Canyon, Ocean, Von Braun, Axis Sector, Jaburo 2, Black Sea Forest

| Battle environment | Available units | Stages |
| --- | --- | --- |
| Ground | 44 | Green Noa 1, Jaburo, Hong Kong City, Kilimanjaro, Kennedy Port, Dakar, Odessa, Belfast, Seattle, Grand Canyon, Ocean, Jaburo 2, Black Sea Forest |
| Space | 35 | Moon, Inside Colony Laser, Orbit, Side 2 Area, Green Noa Sector, Zedan Gate, Gryps Sector, Von Braun, Axis Sector |
| Ground | 42 | Jaburo Below |

Ground and space use different rosters. Gouf and Dom are ground units. Rick Dom and Zeong require space. Some venues further restrict large units or underwater craft. The stage preview lists each valid choice. A (B) suffix distinguishes a second in-game variant with the same translated name. Mesh cancels the launch if the actual lineup differs. Rematch opens a new selection. All peers must stay connected during setup and at the results screen.

</details>

<a id="quick-guides"></a>

## 台灣繁中 · 日本語

**台灣繁中**　從設定返回主選單後也能按 SELECT 開啟密技。啟用分數密技時，超過 9,999 的分數會保留。部分內容仍為日文。請核對自己備份的日版 SLPS-25305 v1.01 原始 ISO 與下方 SHA-256。單機版請解壓縮翻譯套件，在 Apps 資料夾中選取對應的修補程式，或以 Python 3.10 以上版本執行 `apply.py`，台灣版選 `Zeta-zh-TW-v6.bps`。更新或切換語言時請從原始 ISO 重新製作。四人對戰請在同一個可信任的區域網路上，使用四台電腦、Zeta Mesh 0.7.6、PCSX2 2.8.2 和各自的 4 MiB BIOS。可混用三種譯本。房主建立私人房間，其他人貼上邀請後加入。投票選擇場地後選機體。選「高薩克」再選「高薩克改 · 光束發射器」即可使用高薩克改。對戰中一人離線，其餘三人同步一致時可由電腦接手。第二人離線、紀錄不符或逾時即結束，電腦接手後請另開新房。Android 僅支援套用補丁及房間測試，未支援 iOS 和 iPadOS。

**日本語**　香港版は v6、台湾版は v6、英語版は v6 をお使いください。一部に日本語が残ります。ご自身の日本版 SLPS-25305 v1.01 から作成した未変更の ISO と下記の SHA-256 を照合してください。オフライン用には翻訳 ZIP を展開し、Python 3.10 以降で `apply.py` を実行します。更新や言語変更の際は必ず元の ISO から作り直してください。対戦は同じ信頼できる LAN 上の PC 4台で行い、各自が Zeta Mesh 0.7.6、PCSX2 2.8.2、4 MiB の BIOS を用意します。翻訳言語はプレイヤーごとに選べます。非公開ルームの招待を仲間だけに送り、ステージ投票後に機体と武器を選んでください。対戦中に1人が切断した場合、残る3人の記録が一致すると CPU が引き継ぎます。2人目の切断、記録の不一致、タイムアウトで試合は終了します。CPU が引き継いだ試合の後は新しいルームを作成してください。Android はパッチ適用と接続テストのみ対応し、iOS と iPadOS は非対応です。

<a id="disc-checks"></a>

## 光碟核對 · ISO and patch checks

PCSX2 的 CRC 只用來識別遊戲執行檔。匯入譯本時，Mesh 會核對整個 ISO 的 SHA-256。核對失敗時，請從日版原檔重做，切勿疊加補丁。  
PCSX2 CRC identifies the game executable. Mesh checks the whole ISO by SHA-256. If it differs, start again from the original Japanese ISO. Never stack patches.

**SLPS-25305 v1.01** · 日版原碟 / Original Japanese ISO  
SHA-256 `b064e328e7137b30c4fc4ca68b4b395f357f4a597e7f88f3c5f3a912cae995b5`  
CRC-32 `D49BFA19`

| 譯本 · Language | 修訂 · Revision | PCSX2 CRC | ISO CRC-32 | 翻譯版 · Translated ISO SHA-256 |
| --- | --- | --- | --- | --- |
| zh-HK | v6 | `9754ADFA` | `30891A5F` | `383f05f1c0ac150e28721a93fe282c75fa4690137593eb2fe3453cd79880b558` |
| zh-TW | v6 | `4F57247D` | `CF8F780F` | `5190ecc2dea071497eb4d34daffaa4b7859fcb5f2969ac99585ce4edd215c4ea` |
| en | v6 | `25695BC0` | `3ADCD162` | `a956873a5f7bb9df4b2d579685c766a4555c54d9992f6bb666c0cf3efbdfa388` |

| 補丁 · Patch | BPS SHA-256 |
| --- | --- |
| `Zeta-zh-HK-v6.bps` | `d3a74cfdd0556be3bc7931730070666baa0819b6f9b2ca3e989c96855e29cd24` |
| `Zeta-zh-TW-v6.bps` | `9f7578f626cf99e0d7ebc300441c68a9fd2dc9d9ba1700e94cf4aace3a5d8436` |
| `Zeta-en-v6.bps` | `8de8bdce89d6fda331b0087e4e79828e2400026861ef075e6df54dfc9bde946a` |

## 測試範圍 · What was tested

今次已核對三個版本嘅補丁、譯本匯入同連線秘技鎖定。未有再做四人實戰或手提機實機測試。  
This release passed patching, import and automated match and rematch cheat checks in all three languages. No new four-player session or physical handheld test was run.

四人投票測試涵蓋 23 個戰場的 998 種可用組合。

Automated four-peer voting covered 998 eligible stage, unit and weapon combinations across 23 stages. The previous Mesh 0.7.0 test used four Linux ARM64 virtual machines with mixed HK, TW and English copies on **Jaburo only**. During combat player four left, Mesh took over and all three remaining players finished with matching results.

早前版本已用四部 Linux ARM64 虛擬機，以香港繁中、台灣繁中同英文混合連線，完成一場 PCSX2 對戰同一次留房再戰，並逐幀核對秘技鎖定狀態。  
In a previous release, four Linux ARM64 virtual machines completed a mixed-language PCSX2 match and a same-room rematch. Each player’s built-in cheat lock was checked every frame. This test covered one setup. Physical handhelds, cross-platform matches, voice and disconnect recovery were outside this run.

## 翻譯與授權 · Translations and licensing

**[支持我們 · Support CC Dev Project](https://ko-fi.com/ccdevprj)**

鍾意《Zeta》嘅翻譯？歡迎留低少少心意，請我哋飲杯咖啡，或者請貓貓食零食。多謝你支持翻譯校對同四人連線測試！贊助全屬自願，補丁同 Mesh 都可以免費使用。

Enjoying the Zeta translation? Leave a tip, buy us a coffee or treat the cats. Your support helps us review translations and test four-player matches. The patches and Mesh are free for everyone.

[![Leave a tip, buy us a coffee or treat the cats on Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/ccdevprj)

**© 2026 CC Dev Project** · [CC Dev Project Noncommercial License 1.0](LICENSE.md)

歡迎為本授權涵蓋的作品建立分支、翻譯及免費分享。請保留署名和授權條款，註明修改內容。**禁止商業銷售本授權涵蓋的全部或任何部分。**

You may fork and translate the covered work and share your changes for free. Credit CC Dev Project, identify changes, label unofficial versions and keep the license and applicable third-party notices. Share your changes under the same terms. **Commercial sale of any covered part is prohibited**, including paid downloads, subscriptions, bundles and preinstalled copies.

翻訳やフォークを歓迎します。クレジットとライセンスを残し、変更点を明記したうえで無料で配布してください。**対象物の全部または一部の商業販売は禁止です。**

Independent fan project. The terms cover CC Dev Project’s original contributions to this revision. Earlier grants remain valid. Third-party components, fonts, game content and trademarks remain subject to their owners’ rights.

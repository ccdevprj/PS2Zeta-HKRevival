# Play Zeta Mesh on Android

[繁體中文（香港）](README.md) · [繁體中文（台灣）](zh-TW.md) · **English**　|　[Zeta home](https://github.com/ccdevprj/PS2Zeta-HKRevival) · [Mac guide](../desktop/en.md)

**Start with the Mac and Android device on the same Wi-Fi.** The Mac hosts a private room. On Android, paste the invitation in **Join a friend** and tap **Join**. Once everyone connects, Mesh starts ARMSX2 for you. No USB cable is needed.

> [!IMPORTANT]
> [Get the matching Zeta Mesh preview](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.9.1-preview) · **Mac 0.9.1 and Android 0.8.1 preview**  
> Game translations · **HK v6 · TW v6 · EN v6**  
> Start on the same Wi-Fi. Battles may run slowly depending on your devices and network. Some mobile networks prevent direct connections.

[Same Wi-Fi](#lan) · [Internet and 5G](#internet) · [Another round](#again) · [Troubleshooting](#help)

## 1 · Install the two apps

1. Download `Zeta-Mesh-0.8.1-preview-android-arm64.apk`. Compare its SHA-256 with `SHA256SUMS.txt` in the same release. Use a compatible **ARM64 Android phone, tablet or handheld**. Install **ARMSX2 3.1** from its developer. The build shown here (`a13-armv8.2-sdk33`) requires Android 13 or later and an ARMv8.2-compatible CPU. AetherSX2 can stay installed for offline play. These network battles require ARMSX2.
2. Open the APKs from Files. If Android asks, temporarily allow that file manager to install them and switch the permission off afterwards. Choose **Update** over an existing Zeta Mesh to preserve your player ID and imported disc.
3. Copy your own Japanese Zeta disc backup **SLPS-25305 v1.01** and PS2 BIOS into separate folders. Keep about **5 GB free on internal storage** after copying. The game and BIOS are not included.

## 2 · Set up ARMSX2 once

1. Open ARMSX2 and choose a writable data folder. Tap **Pick BIOS Folder**, allow access to your BIOS folder and choose **Use Selected BIOS**. If you already completed setup, use **BIOS Location** to change it.
2. At **Pick ROMs Folder**, select your games folder for an offline check. Tap **Apply & Finish**, verify the game boots, then close the game.
3. In **All Settings → Search settings**, search for `PINE`. Open **PINE (Remote Control)** and turn on **Enable PINE**. Keep port **28011** local to this device. Skip the computer command shown in the picture. Do not forward this port on your router.

![Enable PINE in ARMSX2 and leave the port at 28011](armsx2-pine.png)

4. Use the built-in controls or connect a gamepad. Open **All Settings → Controls → Controller Preview**. Check the D-pad, face buttons, L1 and R1 individually. Keep your controller on **Player 1** even if your room seat is 3P.

![Controller Preview in the Controls tab](armsx2-controls.png)

<details>
<summary>Fix a missing button</summary>

Find the PS2 action in the controller mapping, tap **Bind** and press the physical button. Verify it in Controller Preview. Android’s button names may differ from the letters printed on the controller. Global changes affect other games too.

![Example of four separate face-button bindings](armsx2-pad.png)
</details>

## 3 · Import the game in Zeta Mesh

Open **Zeta Mesh**. **Interface language** changes the app menus. Under **01 Game language**, choose the option matching your file, then tap **Import ISO**.

| Your file | Choose |
|---|---|
| Clean Japanese ISO | The game language you want. Mesh patches a local copy. |
| Supported translated ISO such as `Zeta-zh-HK-v6.iso` | **Already patched** |

Wait for **Verified** and check **SLPS-25305** and the edition. If the correct edition is already imported, skip this step. Each player may use their own supported game language.

![Pick the interface language above the separate game language and Import ISO button](Zeta-Mesh-en-setup.png)

## 4 · Choose the battle before joining

In **02 Battle room**, pick **Voice** first. Leave it **Off** for your first match. Choose **Whole room** to hear everyone on that channel, or **Team only** with a human teammate. While ARMSX2 is in front you can listen. To speak, use **Hold to talk** in Mesh and allow microphone access. Release to stop. Avoid switching apps during a battle.

1. Choose **Mobile suit**, then **Weapon** if it appears. **Gundam** and **Green Noa 1** are a good starting pair. **Stage vote** lists compatible terrain. A different stage can win if another suit cannot deploy there.
2. For **My side**, choose **AEUG**, **Titans** or **Auto**. In a two-person room, leave the guest on Auto to take the opposite side.
3. Only the host sets **Format when hosting**. Four players is the default. For two people, change it before opening the room.

| Format | Pilots | Ready |
|---|---|---|
| 1 vs 1 | Two opponents without CPU allies | 2/2 |
| One CPU ally each | Each person has a CPU partner | 2/2 |
| Four players | Two human teams of two | 4/4 |

![Change the default four-player format before hosting for two](Zeta-Mesh-en-battle.png)

## 5 · Join one room

<a id="lan"></a>
### On the same Wi-Fi

1. **Mac host** · Select **LAN** and the active Wi-Fi or Ethernet address under **Network interface**. Choose **Create private room → Copy invitation**. Send the full invitation privately.
2. **Android host** · Instead, under **Local network · LAN**, choose **Host private** and copy the single-room invitation. Only one player should host.
3. **Guest** · On Android, paste it under **Join a friend** and tap **Join**. On Mac, paste it in **Friend’s invitation** on LAN and click **Test and join**. No pairing code is needed.
4. **Public LAN room** · A host can also choose **Host public** on Android or **Public room** on Mac. Guests can search nearby rooms. On Android, **Find rooms** and tapping a room only tests it. Tap **Join** to take a seat.

![Host an Internet room above or a LAN room below](Zeta-Mesh-en-host.png)

![Paste the invite and tap Join on the right](Zeta-Mesh-en-join.png)

<a id="internet"></a>
### On different networks, including a 5G hotspot

1. Keep both devices online. The host chooses **Internet Battle → Friends room · 30 min** on Mac, or **Host a room → Start a friends room · 30 min** on Android. Mac requests a temporary UDP port when hosting or joining and requests removal on exit. **Advanced network settings** lets you opt out. Leave the manual address blank for automatic setup.
2. The host selects **First time · Copy pairing link**, sends it privately to each guest and leaves the room open.
3. Guests paste that link in **Friend’s invitation** in Internet Battle on Mac or **Join a friend** on Android. Tap **Join**. If the link opened Mesh, check the field and tap **Join**. An Android **Test** leaves the seat empty.
4. **Only if a countdown appears**, the guest copies the reply code and sends it to the host immediately, keeping Mesh open. On Android scroll to the top for **Copy reply code**. The host enters all **16 characters** in the reply field. Either case works. Dashes appear automatically and O counts as zero. There is no second approval. If 85 seconds expire, join again for a fresh reply.

**Check the roster on both devices.** A cleared reply field confirms submission only. Wait for **2/2 or 4/4**. After the disc and connection checks, Mesh launches the emulators. Skip the game’s original network service.

> Keep invitations and codes private. Direct peers can learn each other’s IP address. A pairing link can grant access to more rooms during the session. Some mobile carriers and routers block direct connections.

## 6 · Play the match

Leave Mesh running while ARMSX2 opens. The example below shows **HK v6**. You already chose your suit in Mesh, so let the game proceed through the briefing.

![Green Noa 1 briefing with a CPU ally on each side](Zeta-zh-HK-v6-briefing.png)

Try the D-pad to move and **□** to fire. On the Gundam, **○** swings the beam saber and **R1** fires the subweapon. With a CPU ally, **L1** cycles support orders. The available attacks depend on the suit.

<details>
<summary>Compare a duel with a CPU-partner match</summary>

![A duel with a single red opponent on the radar](Zeta-zh-HK-v6-duel.png)

![The support order above the red rear warning during a rematch](Zeta-zh-HK-v6-support.png)
</details>

## 7 · Rematch

<a id="again"></a>
**Same room** · Wait for the results and rematch prompt. In ARMSX2, choose **Close** to finish that game. Return to Zeta Mesh and tap **Rematch**. Mac players click **Play again**. Everyone has **two minutes** to vote. Mesh checks the disc and connection again and starts the next round without a new invitation.

**New Internet room** · During the 30-minute pairing session, leave Mesh running. The same host chooses **Next friends room** on Mac or **New room for this group** on Android. Send the fresh **10-character code** to paired guests. Enter it in the invitation field in either case and tap **Join**. Pair again if the session expires, the host changes, either app restarts or the host’s public address changes. A new LAN room has its own invitation.

Mesh disables built-in cheats for online play and rematches. Avoid pause, fast-forward, emulator settings and save states while a battle is running.

If you are finished, stop the room. You can turn PINE off in ARMSX2 until next time.

<a id="help"></a>
## Troubleshooting

| What happened | Try this |
|---|---|
| ISO rejected or CDVD error | Select the full-size ISO. Ignore tiny files starting with `._`. For an older translation, use the clean Japanese ISO and choose the language again. |
| Emulator did not start | Close other game sessions. Check the BIOS and PCSX2 2.8.2 on Mac. On Android, confirm ARMSX2 has PINE enabled on port 28011. Restart the room through Mesh. |
| Room stuck at 1/4 or 2/4 | For two humans, recreate it in a two-person format. A guest must choose Join. If a side is full, select Auto. |
| No rooms or no response | Check the selected network. Guest Wi-Fi may isolate devices. For LAN, try a private invitation. On the Internet, try another host or network. |
| Connection check fails | Stop large transfers and improve Wi-Fi reception. After a timeout or failed rematch check, open a fresh room. |
| No voice | Match the channels. Team only needs a human teammate. On Android, return to Mesh between rounds to speak. |
| A player disconnects | In a four-person battle, a CPU can take over one lost pilot if the others stay synchronized. Another loss or disagreement ends play. A two-person disconnect ends that match. Create a new room afterwards. |

For support, include the platform, Mesh version, game translation and last action. Hide links, codes, IDs, addresses and personal file paths in screenshots.

**© 2026 CC Dev Project** · [Noncommercial License 1.0](https://github.com/ccdevprj/PS2Zeta-HKRevival/blob/main/LICENSE.md)

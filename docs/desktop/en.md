# Zeta Mesh on Mac · Your first network battle

[繁體中文（香港）](README.md) · [繁體中文（台灣）](zh-TW.md) · **English**　|　[Zeta home](https://github.com/ccdevprj/PS2Zeta-HKRevival) · [Android guide](../android/en.md)

**For a first match, host a private LAN room on the Mac.** Choose **One CPU ally each** to try support orders. The second person can play on another Mac or join from an RG477M. Leave Zeta Mesh open and let it launch PCSX2.

> [!IMPORTANT]
> [Get the matching Zeta Mesh preview](https://github.com/ccdevprj/PS2Zeta-HKRevival/releases/tag/v0.9.0-preview) · **Mac 0.9.0 and Android 0.8.0 preview**  
> Game translations · **HK v6 · TW v6 · EN v6**  
> The Mac and RG477M completed a Wi-Fi match and rematch with HK v6. Gameplay ran slower than real time. Four people on separate devices, 5G and live microphones still need testing.

[Same Wi-Fi](#lan) · [Internet and 5G](#internet) · [Another round](#again) · [Troubleshooting](#help)

## 1 · Set up the Mac

1. Use an **Apple silicon Mac with macOS 12 or later**. Download `Zeta-Mesh-0.9.0-macos-arm64.zip`, compare the archive’s SHA-256 with `SHA256SUMS.txt` in the same release and extract **Zeta Mesh.app**. This walkthrough covers the Mac preview. Older Windows and Linux builds cannot join these rooms.
2. Have your own Japanese Zeta disc backup **SLPS-25305 v1.01**, your **4 MiB PS2 BIOS** and about **5 GB free per translation**. The game and BIOS are not included.
3. Use a separate, non-portable **PCSX2 2.8.2** installation. Connect your controller, configure the BIOS, test the game offline and close PCSX2.
4. Open **Zeta Mesh.app**. Choose **Interface language**. In **Local setup**, click **Browse** beside **Zeta ISO**, **PS2 BIOS** and **PCSX2**. Choose the ISO, the BIOS file and the PCSX2 application in that order.

![Choose your game, BIOS and PCSX2 on the Mac, then select LAN](Zeta-Mac-en.png)

## 2 · Check the language and controls

- For a clean Japanese ISO, choose **Patch language**. Mesh verifies the disc and creates a translated copy. A matching translated ISO such as `Zeta-zh-HK-v6.iso` keeps its language. To change the translation, select your original ISO again.
- **Spoken language** and **Room language** help players find a common language for conversation. Select **Any language** to welcome everyone. Players can use different supported game languages.
- Mesh uses a temporary PCSX2 profile with memory cards disabled. Keep your controller on Player 1 even if your room seat is 3P. The keyboard controls below are available in this profile.

## 3 · Choose your unit and side

1. Choose **Mobile suit**, then **Weapon** if it appears. **Gundam** and **Green Noa 1** are a good starting pair. **Stage vote** lists compatible terrain. A different stage can win if another suit cannot deploy there.
2. For **My side**, choose **AEUG**, **Titans** or **Auto**. In a two-person room, leave the guest on Auto to take the opposite side.
3. Only the host sets **Format when hosting**. Four players is the default. For two people, change it before opening the room.

| Format | Pilots | Ready |
|---|---|---|
| 1 vs 1 | Two opponents without CPU allies | 2/2 |
| One CPU ally each | Each person has a CPU partner | 2/2 |
| Four players | Two human teams of two | 4/4 |

## 4 · Choose who can hear you

In the room, select **Join voice** and allow microphone access, or **Listen only**. With **Push to talk**, hold **V** in Mesh or **V / R3** in PCSX2. Use **Mute** as needed.

- **Room** reaches everyone on the room channel. Android players choose **Whole room** before joining.
- **Team only** requires both human teammates to select it. Wait for both to connect before speaking. In a two-human room your friend is an opponent, so choose the room channel to chat together.
- On the handheld your friend can listen while playing and use **Hold to talk** when Mesh is in front.

## 5 · Join one room

<a id="lan"></a>
### On the same Wi-Fi

1. **Mac host** · Select **LAN** and the active Wi-Fi or Ethernet address under **Network interface**. Choose **Create private room → Copy invitation**. Send the full invitation privately.
2. **Android host** · Instead, under **Local network · LAN**, choose **Host private** and copy the single-room invitation. Only one player should host.
3. **Guest** · On Android, paste it under **Join a friend** and tap **Join**. On Mac, paste it in **Friend’s invitation** on LAN and click **Test and join**. No pairing code is needed.
4. **Public LAN room** · A host can also choose **Host public** on Android or **Public room** on Mac. Guests can search nearby rooms. On Android, **Find rooms** and tapping a room only tests it. Tap **Join** to take a seat.

<a id="internet"></a>
### On different networks, including a 5G hotspot

1. Keep both devices online. The host chooses **Internet Battle → Friends room · 30 min** on Mac, or **Host a room → Start a friends room · 30 min** on Android. Mac requests a temporary UDP port when hosting or joining and requests removal on exit. **Advanced network settings** lets you opt out. Leave the manual address blank for automatic setup.
2. The host selects **First time · Copy pairing link**, sends it privately to each guest and leaves the room open.
3. Guests paste that link in **Friend’s invitation** in Internet Battle on Mac or **Join a friend** on Android. Tap **Join**. If the link opened Mesh, check the field and tap **Join**. An Android **Test** leaves the seat empty.
4. **Only if a countdown appears**, the guest copies the reply code and sends it to the host immediately, keeping Mesh open. On Android scroll to the top for **Copy reply code**. The host enters all **16 characters** in the reply field. Either case works. Dashes appear automatically and O counts as zero. There is no second approval. If 85 seconds expire, join again for a fresh reply.

**Check the roster on both devices.** A cleared reply field confirms submission only. Wait for **2/2 or 4/4**. After the disc and connection checks, Mesh launches the emulators. Skip the game’s original network service.

> Keep invitations and codes private. Direct peers can learn each other’s IP address. A pairing link can grant access to more rooms during the session. Some mobile carriers and routers block direct connections.

## 6 · Play in PCSX2

Let the game load the lineup you selected in Mesh. The two human seats are **1P and 3P** in a two-person room. This **HK v6** duel shows the Titans pilot’s view.

![A one-on-one battle from the Titans seat in PCSX2](Zeta-zh-HK-v6-duel.png)

| Action on the Gundam | PS2 control | Keyboard |
|---|---|---|
| Move | D-pad | Arrow keys |
| Main weapon | □ | J |
| Beam saber | ○ | L |
| Subweapon | R1 | E |
| Change CPU ally order | L1 | Q |
| Talk in push-to-talk mode | R3 | V |

Weapons vary by suit. A CPU-partner battle adds a green ally and two red opponents to the radar when all are in range.

![Two opponents and a CPU partner in a battle on Green Noa 1](Zeta-zh-HK-v6-partners.png)

## 7 · Rematch

<a id="again"></a>
**Same room** · Wait for the results and rematch prompt. In ARMSX2, choose **Close** to finish that game. Return to Zeta Mesh and tap **Rematch**. Mac players click **Play again**. Everyone has **two minutes** to vote. Mesh checks the disc and connection again and starts the next round without a new invitation.

**New Internet room** · During the 30-minute pairing session, leave Mesh running. The same host chooses **Next friends room** on Mac or **New room for this group** on Android. Send the fresh **10-character code** to paired guests. Enter it in the invitation field in either case and tap **Join**. Pair again if the session expires, the host changes, either app restarts or the host’s public address changes. A new LAN room has its own invitation.

Mesh disables built-in cheats for online play and rematches. Avoid pause, fast-forward, emulator settings and save states while a battle is running.

![PCSX2 starting a second round in the same room](Zeta-zh-HK-v6-rematch.png)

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

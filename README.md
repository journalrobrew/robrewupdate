# RoBrew

RoBrew is a homebrew game for the Nintendo 3DS: build your own places, script them in Lua and play them online with others.
Our goal is to bring RoBrew to all JailBroken consoles starting with the 3DS.

Current version: **3.9** (build 3900)

## Download

The files are in the folder [`v3.9`](v3.9) and in the latest release.

| File | Use it when |
| --- | --- |
| `RoBrew.cia` | You want RoBrew on the HOME Menu. Install it with FBI. |
| `RoBrew.3dsx` | You start homebrew from the Homebrew Launcher. Put it in `/3ds/` on the SD card. |

You need a 3DS with custom firmware (Luma3DS). It also runs in the Azahar emulator.

## Updating

From 3.9 on RoBrew updates itself: **Settings > Updates > Update now**. It downloads the newest build over Wi-Fi, installs it over the old one and starts again. If something goes wrong the version you have keeps working.

On 3.8 or older, install 3.9 once the old way: the new `.cia` over the old one, or replace the `.3dsx`. Your account, places and items stay.
The server refuses versions older than the required build, so an old app has to update before it can go online.

## What is new

### 3.9
- Updates install from inside the app (Settings > Updates), no QR code or PC needed.
- Up to 100 friends (was 24).
- The chat with the newest message moves to the top of the list.

### 3.8
- Fixed a crash on real consoles: an explosion that hit 30 or more bricks could crash the 3DS (rockets and bombs).
- Doors: you are safe as soon as you step into a closet; Seek gives you a head start after his cutscene; a fix for sounds going silent after Screech.
- Natural Disaster Survival: no more pale see-through pieces in the distance, no jumping shadows.
- Zombie Attack: a leaderboard board on the square with everyone's cash.
- Printed shirts and patterned trousers now show on the woman, man and neutral bodies.
- Invites: a friend no longer stays on "Sent" in every next game.
- Old 3DS and 2DS: smooth edges are always off (four times the pixels) for a higher frame rate.
- RoBrew Goes out to the public

### 3.7
- Zooming into first person no longer jumps: the camera glides into your head and your character fades out, and back again when you zoom out.
- Signs: the text is written on the board itself and turns with it, in up to three lines.

### 3.6
- `/e dance`, `/e dance2` and Groove were remade pose by pose from reference clips. They look the same on every body type.
- Murder Mystery: the dark sheet over the lobby wall is gone.
- Catalog: three new hairs (Ponytail, Long Blonde Hair, Beanie Hair), and Pink Sweater and Red Shorts for the woman body. Acorn Top and Acorn Jeans now cost 10.

### 3.5
- Sounds in scripts. `game.SoundService:Play(name, volume, looped)`, `:Stop()` and `:GetSoundNames()`, and `Sound.SoundId = "robrew://name"`.
  Roblox asset ids cannot be loaded; use the names from `GetSoundNames()`.

### 3.4
- Murder Mystery: you are no longer sent back to the fountain in the middle of a round.
- A shirt print stays when you pick your own shirt colour.
- New door sound in Doors.

### 3.3
- Less to draw: very small triangles are left out of the maps (lobbies 14-15% smaller, Doors rooms 29%).

### 3.2
- Doors online: everyone in the same lift goes down together and gets a hotel of their own; Rush and Ambush come for everyone at the same moment.
- Doors lag: the Seek chase drew 139,000-313,000 vertices a frame, now about 49,000.
- Scripts: values the server keeps for the whole room (`RoBrew.SetShared`, `GetShared`, `SharedChanged`), `RoBrew.GetHost()`, `IsHost()`, `GetServerSeed()`; `Players:GetPlayers()` returns everyone.
- Two badges: Hotel Escapee and Obby Climber.
- No white flash on the loading screen.

## For the maintainer

What to do after each update is in [STEPS.md](STEPS.md).

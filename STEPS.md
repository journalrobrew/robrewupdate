# After an update: what to do

Three steps, in this order. This example is for 5.7 (build 5702). **It needs the new `goblocks_server.py` (robrew_server_5701.zip)**: the secret question, several consoles per account, more connections at once, and the server fetches the Wii files from GitHub by itself (nothing to join or copy for the Wii any more).

## 1. Server on the VPS

Only needed when the update says the server changed (last time: 4.8 build 4806 - NEW SERVER, put it on the VPS before the app: the lag fix (a 3DS that falls behind gets only the newest positions) and a guard against a position that froze every app in a game; 4803 has the same server as 4802 - saving in the background, positions sent together; 4801 - more limited copies and daily refills for sold-out limiteds; 4800: 1500 Parts, 96 owned items, daily restock, Zombie levels and kills, trading in a game; 4702: own colours for everyone, invites pay 5000 BrewBux; 4701/4700 brought invites, badges, the medal and limited restock; run `OPEN_INVITE_PORT.bat` once as administrator for the invite QR codes).

1. Make a copy of `goblocks_users.json` in the server folder first (the accounts).
2. Copy `goblocks_server.py` and `admin_panel.py` from the server zip to the server folder on the VPS, over the old ones.
3. Double-click `SERVER_HERSTART.bat` in that folder.
4. The server window shows `accounts backup: ...` and `accounts: <number>`. The number is the same as before the update.

Leave `key.pem`, the data file and `admin_token.txt` on the VPS as they are.
The `server` folder never goes on GitHub.

## 2. Admin panel

1. Open **App update**.
2. Set **Latest version** to `5.7`. Apps are told to update by themselves: from build 4303 in Settings > Updates, older ones with the QR code (the server knows about build 4816 by itself).
3. Set **Required build** to `4100` only after step 3 is done. The server refuses every app below it, so never set it higher than the build in the release.

To remove old games: **Published games**, search by title or maker, then **Remove** (for good) or **Hide** (only out of Discover).

## 3. GitHub release

1. **Draft a new release**, tag `v5.7`, title **RoBrew 5.7 (build 5702)**.
2. Drag in `RoBrew.cia` and `RoBrew.3dsx` from the folder `v5.7` here (not the ones in the `goblocks3d` folder on the PC: those hold the private SD-card game).
3. **Publish release**.

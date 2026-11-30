# After an update: what to do

Three steps, in this order. This example is for 3.7 (build 3700).

## 1. Server on the VPS

Only needed when the update says the server changed (last time: 3.6).

1. Copy `goblocks_server.py` and `admin_panel.py` from the server zip to the server folder on the VPS, over the old ones.
2. Double-click `SERVER_HERSTART.bat` in that folder.

Leave `key.pem`, the data file and `admin_token.txt` on the VPS as they are.
The `server` folder never goes on GitHub.

## 2. Admin panel

1. Open **App update**.
2. Set **Latest version** to `3.7`.
3. Set **Required build** to `3700` only after step 3 is done. The server refuses every app below it, so never set it higher than the build in the release.

To remove old games: **Published games**, search by title or maker, then **Remove** (for good) or **Hide** (only out of Discover).

## 3. GitHub release

1. **Draft a new release**, tag `v3.7`, title **RoBrew 3.7**.
2. Drag in `RoBrew.cia` and `RoBrew.3dsx` from the `goblocks3d` folder on the PC (the same files are in the folder `v3.7` here).
3. **Publish release**.

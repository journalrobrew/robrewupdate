# RoBrew 3.1 (build 3100): wat je moet doen

Drie stappen, in deze volgorde.

## Stap 1 – Server op de VPS

1. Kopieer deze twee bestanden van je pc naar de VPS, over de oude heen (heb je dat voor 3013 al gedaan, sla stap 1 dan over: de server is voor 3.1 niet veranderd):
   - `C:\Users\memez\goblocks3d\server\goblocks_server.py`
   - `C:\Users\memez\goblocks3d\server\admin_panel.py`
2. Herstart de server.
3. Klaar als het admin-paneel weer opent en er bij **Published games** een zoekvak staat.

Niet aankomen: `key.pem`, het databestand en `admin_token.txt` blijven op de VPS staan zoals ze zijn.

## Stap 2 – Oude games weg en oude apps blokkeren (admin-paneel)

1. Open **Published games**.
2. Typ een titel of maker in het zoekvak en klik **Search**.
3. Klik **Remove** bij elke game die weg moet (voorgoed), of **Hide** om hem alleen uit Discover te halen.
4. Open **App update** en zet **Latest version** op `3.1` en **Required build** op `3100`.
   Oudere apps (ook 2.9) komen dan niet meer online en kunnen niets meer publiceren.

## Stap 3 – Nieuwe app in de GitHub-release

1. Maak een nieuwe release: **Draft a new release**, tag `v3.1`, titel **RoBrew 3.1**.
2. (De oude release 3.0 mag blijven staan of weg.)
3. Sleep de nieuwe erin vanaf je pc: `C:\Users\memez\goblocks3d\RoBrew.cia` en `RoBrew.3dsx`
   (dezelfde bestanden staan ook in deze repo in de map `v3.1`).
4. Klik **Publish release**.

De map `server` komt nooit op GitHub.

## Wat er in 3.1 zit

- ForceField zoals in Roblox: blauwe gevulde bol met witte spikkels.
- Scripts: `RoBrew.GetHost()`, `RoBrew.IsHost()`, `RoBrew.GetServerSeed()`, `RoBrew.SeedFromName(naam)`;
  `Players:GetPlayers()` geeft nu alle spelers (host eerst), `PlayerAdded` / `PlayerRemoving` werken voor iedereen.
- Opgelost: `RoBrew.SpawnCoin` / `SpawnZombie` / `SpawnNoob` waren in scripts niet bereikbaar.
- RoBrew Visual Studio for PC 0.5: één exe (geen Python meer), startscherm met de 10 starter places.

## Eerder (3013)

- Dansen naar de GIFs: /e dance en /e dance2 bijgewerkt, nieuw: Groove (/e groove) en Running Man (/e run), gratis.
- Visits tellen nu ook als je een server joint, en zijn op elke 3DS gelijk.
- ModuleScripts in RoBrew Studio (Script-tab > Module).
- Nieuwe explosie, muren breken in stenen in plaats van in één stuk weg te vliegen.
- Nieuwe ForceField bij spawn.
- Games verwijderen: in het paneel, en met **Remove** op de pagina van je eigen game.

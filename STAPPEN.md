# RoBrew 3.4 (build 3400): wat je moet doen

Drie stappen, in deze volgorde.

## Stap 1 – Server op de VPS (deze keer nodig)

1. Kopieer dit bestand van je pc naar de VPS, over het oude heen:
   - `C:\Users\memez\goblocks3d\server\goblocks_server.py`
   - `C:\Users\memez\goblocks3d\server\admin_panel.py`
2. Herstart de server.
3. Doe je dit niet, dan werken de Doors-liften, Rush/Ambush, gedeelde waarden en de nieuwe badges niet.
   Daarna: dubbelklik `SERVER_HERSTART.bat` in de server-map op de VPS.

Niet aankomen: `key.pem`, het databestand en `admin_token.txt` blijven op de VPS staan zoals ze zijn.

## Stap 2 – Oude games weg en oude apps blokkeren (admin-paneel)

1. Open **Published games**.
2. Typ een titel of maker in het zoekvak en klik **Search**.
3. Klik **Remove** bij elke game die weg moet (voorgoed), of **Hide** om hem alleen uit Discover te halen.
4. Open **App update** en zet **Latest version** op `3.4` en **Required build** op `3400`.
   Oudere apps (ook 2.9) komen dan niet meer online en kunnen niets meer publiceren.

## Stap 3 – Nieuwe app in de GitHub-release

1. Maak een nieuwe release: **Draft a new release**, tag `v3.4`, titel **RoBrew 3.4**.
2. (De oude release 3.0 mag blijven staan of weg.)
3. Sleep de nieuwe erin vanaf je pc: `C:\Users\memez\goblocks3d\RoBrew.cia` en `RoBrew.3dsx`
   (dezelfde bestanden staan ook in deze repo in de map `v3.4`).
4. Klik **Publish release**.

De map `server` komt nooit op GitHub.

## Wat er in 3.4 zit

- Murder Mystery: niet meer midden in een ronde terug naar de fontein. Shirt-print blijft bij een eigen shirtkleur. Nieuw deurgeluid in Doors.

## Eerder (3.3)

- Minder tekenwerk: piepkleine driehoeken in de kaarten worden weggelaten (lobby's 14-15% minder, Doors-kamers 29% minder).

## Eerder (3.2)

- De server weigert nu zelf elke app onder Required build (het update-scherm was in oude apps te omzeilen). Zet Required build daarom nooit hoger dan de build die in de release staat.
- Laadscherm: geen witte flits meer.
- Twee nieuwe badges: Hotel Escapee (Doors uitspelen) en Obby Climber (stage 25 van Classic Obby).
- Murder Mystery: geen schaduwen meer in de lucht.
- Doors-lag opgelost: de Seek-gangen tekenden 139.000-313.000 hoekpunten per beeld, nu ongeveer 49.000; Seek rent iets minder hard.
- Draaien op de plek is in Doors zichtbaar voor anderen; korter laadscherm; Rush/Ambush alleen met een kast dichtbij.
- Doors online: iedereen in dezelfde lift gaat tegelijk naar beneden, elke lift krijgt een eigen hotel (je speelt met wie in je lift zat), Rush en Ambush komen voor iedereen tegelijk.
- Scripts: gedeelde waarden die de server bewaart, ook voor wie later joint: `RoBrew.SetShared` / `GetShared` / `SharedChanged`, `ReplicatedStorage:SetAttribute`, hernoemen in ReplicatedStorage.
- Shift Lock-cursor staat niet meer over "Leave game?".
- /e dance is de dans van de GIF; Groove heeft de andere.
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

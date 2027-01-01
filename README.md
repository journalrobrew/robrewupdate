# RoBrew

RoBrew is a homebrew game for the Nintendo 3DS: build your own places, script them in Lua and play them online with others.
Our goal is to bring RoBrew to all JailBroken consoles starting with the 3DS.
When sharing the QR code make sure its linked to this page

Current version: **5.7** (build 5721). On a Wii? See [RoBrew for Wii](https://github.com/journalrobrew/robrewforwii) - both get their updates at the same time.

Also on the [PS Vita](https://github.com/journalrobrew/robrewforpsvita), the [PSP](https://github.com/journalrobrew/-robrewforpsp) and the [Nintendo DSi](https://github.com/journalrobrew/-robrewfordsi) (beta).

## Download

The files are in the folder [`v5.7`](v5.7) and in the latest release. Every older download folder (and `latest`) holds the same newest build, so old QR codes still work.

| File | Use it when |
| --- | --- |
| `RoBrew.cia` | You want RoBrew on the HOME Menu. Install it with FBI. |
| `RoBrew.3dsx` | You start homebrew from the Homebrew Launcher. Put it in `/3ds/` on the SD card. |

You need a 3DS with custom firmware (Luma3DS). It also runs in the Azahar emulator.

## Updating

From build 4303 on RoBrew updates itself: **Settings > Updates > Update now** (or **Install the newest build again**). It downloads the newest build over Wi-Fi, installs it over the old one and starts again. If something goes wrong the version you have keeps working.

On 4.2, or 4.3 up to build 4302, the update inside the app cannot reach GitHub: install the newest version once the old way: the new `.cia` over the old one, or replace the `.3dsx`. Your account, places and items stay.
The server refuses versions older than the required build, so an old app has to update before it can go online.

## What is new

### 5.7

- Build 5721: You can publish four games now instead of two.
- Build 5720: **Updating from inside the app works again on a real 3DS** (error C8E083FC: every RoBrew.cia had version number 0, and a 3DS does not install the same number twice). Choose your own buttons: Settings > Buttons, or Settings in the in-game menu (the camera on the D-Pad, ZR uses your tool on a New 3DS). Mix bodies: torso, arms and legs from different bodies (Avatar > Body). Clothes follow the Woman, Man and Neutral bodies instead of lying around them like a box. Jumps are equally high at every frame rate. You no longer slide off the side of a truss: pull back to climb down, A to jump off. The Pinstripe Fedora has its stripes. A lost connection is noticed sooner and can no longer slow the console down. Icons for the PS Vita, DSi and PSP next to names.
- Build 5716: The RoBrew and Community labels are gone from the pictures of games: who made a game stands under its name.
- Build 5715: Donation Plaza has its own map now: a round road with 22 wooden stands, lamps, benches, cliffs and a shop where you can buy clothes. The pictures of games in Discover are complete again.
- Build 5714: New Home and Discover, Donation Plaza with a new map, new stands and your own donation buttons, a new Daily Brew map, Trail Ranger and Ironwood clothes, server size up to 10 for your own games, and a more reliable animation editor in RoBrew Studio.
- Build 5713: Same build as the Wii again. Groups tidied up inside, the letter you press on the keyboard is readable in dark mode.
- Build 5712: Donation Plaza is easier to read: gifts in one line at the top, what everybody got in the player list, and one card for the stand you are at.
- Build 5711: New game: Donation Plaza - claim a stand, write on it and give each other BrewBux, with coins, light and your avatars. Moderators: the RoBrew account can make players moderator.
- Build 5710: the same build as on the Wii (new Home, game page, Friends and Settings for a TV). Nothing changes on the 3DS.
- Build 5709: the same build as on the Wii (a new look for its menu in a game). Nothing changes on the 3DS.
- Build 5708: the same build as on the Wii (its menu in a game is laid out differently). Nothing changes on the 3DS.
- Build 5707: the same build as on the Wii, which has a new menu and new app pages made for a TV. Nothing changes on the 3DS.
- Build 5706: the menu in a game: "Record" no longer runs through the line above Leave and Reset.
- Build 5705: **scripts can hide any player**: everybody in the game has a Character now, `Transparency` works on every part of every player (head, torso, arms, legs), and `RoBrew.HidePlayer(player)` hides a whole player at once. A player who hides in a script is hidden for the others too.
- Build 5705: **signing in**: "No socket" is fixed - RoBrew gets the connection going again by itself. **Updating**: no more false "SD card full"; if the console refuses the update, RoBrew tries again and then saves RoBrew.cia for FBI.
- Build 5704: **the Christmas Event is always there**: on top of Home and Discover, also when you are offline or the server does not say so. Open until 30 December, 23:59 (Dutch time).
- Build 5703: **the Christmas Event is easy to find again**: Discover on the 3DS opens on it (it was just out of sight above the first row). Open until 30 December, 23:59 (Dutch time).
- Build 5702: **things to do in the 3DS Community**
  - Every few minutes something happens for everybody at once: the **Color Floor** on the stage (stand on the right color, ten rounds), a **Coin Rain** on the square and a hidden **Treasure**.
  - **Fishing** at the sea and the pond, with a book of 12 fish. The **Village Run**: through the rings and up the lighthouse, against the clock.
  - Ten **golden shells** to find and three **tasks** on the board every day. Villagers to talk to, and the football is the same ball for everybody now.
- Build 5701:
  - **Forgot your password?** Set a secret question (your pet's name, your favorite food ...) in Settings. On the log-in page "Forgot Password" asks it and lets you pick a new password.
  - No more being logged out by itself: when the server cannot be reached at the start RoBrew keeps trying, and every console keeps its own log-in (logging in on the Wii signed the 3DS out).
  - Games with very many Parts: Parts that a script clones or makes are drawn again (they stayed invisible).
  - Shadows no longer hang in the sky in some games.
  - The Pinstripe Fedora is no longer back to front.
- Build 5700:
  - **A new 3DS Community**: a village by the sea, with a square and fountain, a stage, a cafe, houses with a roof walk, a beach and a pier, a lighthouse you can climb, a windmill, a football field, a playground and a tree house.
  - Play and Join always start the game you picked. The rows on Discover are sorted again all the time, and a tap or A could start the game that had just moved into that place.
  - Players with this version get a server with the new Zombie Attack maps and the new 3DS Community, not one from an older version (needs the new server file).
  - Wii: a crash when you get hurt (the rumble) is fixed.

### 5.6

- Bee Swarm is now in the app for everybody: play it from Discover, also offline.
- Build 5624: Zombie Attack has four new maps (Dead Town, Old Farm, The Docks, Graveyard). The map changes after every boss wave and with every new run. Big waves run smoother, and zombies do not get stuck any more.
- Build 5623: the Christmas Event map is made anew: an evening Christmas market with a camp fire, stalls, a cabin and strings of lights. Doomspire Brickbattle shows all of its parts again.
- Build 5622: the Christmas Event (until 30 December): run to the stands for free Christmas clothes and 250,000 BrewBux. Three new shirts in the shop.
- Build 5621: the likes and visits of every game show up right after signing in.
- Build 5618: Settings > Updates > Check now finds the newest build again.
- Build 5617: a new start-up intro: under water, with rolling waves, rising bubbles and white letters.
- Build 5616: no more slowdown after leaving Doors when memory is tight.
- Build 5615: after leaving a game the menu shows the page of that same game (not another one).
- Build 5614: the Neutral body is no longer back to front (body, arms and legs), Leave no longer opens the same game again, the profile shows clearly on which consoles somebody plays (3DS + Wii).
- Build 5613: the head can be animated in the Animation Editor, a new Crown, hairs no longer cut through the head.
- Build 5612: a script can hide your character (Transparency on its parts), and the app sees new builds by itself.
- Build 5611: 35 hats and hairs fit the head better (Top Hat, Red Cap brim, Cowboy Hat, Bunny Ears band, Spiky Hair, Dominus, Valk Helm and more).
- Build 5610: the menu music is back (5609 had taken it out by mistake).
- Build 5606: a world going up to the server no longer stalls the connection on a slow line (players far from the server were dropped again and again).
- Build 5605: **Shadows** can be switched off (in a game: menu > Settings > Shadows) and are lighter; players near you keep their full look from much further away (they turned into plain blocks a few steps off).
- Build 5604: Settings > Updates now shows a new build of the same version ("A new update is out!", button **Update now**). On older builds that page says "This is the newest (5.6)" - press **Install again** there to get the newest build.
- Build 5603 (same server as 5601):
  - **Area 51**: a new look at the top (wave, killers left, a time bar and your kills) and **no cash**: upgrades and guns open at a number of kills in that game and are then free - you choose when. A heal comes back every 5 kills.
  - Groups: no more coloured stripes beside the wall posts and members (the role badge says who is who).
  - Wii: your avatar on the Avatar and Shop pages slides along with the page.
- Build 5602 (same server as 5601):
  - The Wii version is a **beta**: the intro says so, and every start reminds you that bugs can happen and to update when a new version is out.
  - Wii: no text on the TV while RoBrew starts, straight to the intro.
  - Wii: the trade window opens in a game (the Trade button showed nothing).
  - GAME OVER is no longer covered by the player list.
- Build 5601 (needs the new server, `robrew_server_5600.zip` of 18 Dec):
  - **Groups, bigger**: the list loads more as you scroll; search a name, a word or a **#tag**; tags under every group.
  - A group's page: tags, Edit next to About, the group's linked **games** (Play), and a longer wall (25 posts, then "Load older posts").
  - Every post and member has a **profile picture** (headshot) and a coloured role badge, so you see who is who.
  - **Roles of your own**: add up to 4 extra roles with your own names (Builder, VIP ...), rename every role, rank people up and down.
  - Manage: about, shout, tags, colour, private, "only staff post on the wall", picture, roles, link or unlink your published games.
  - The top screen shows the group: its banner, the staff, the roles and how many people have them, the shout.
  - On someone's profile: tap their head to see their profile picture big.
  - The official **RoBrew official** group.
  - The server limits how fast you can make, post and save things (no more automated group wall spam).
  - Area 51 has its own look (no Zombie Attack plate) and you start up on the sand next to the hole.
  - The Dominus hats sit all the way round the head on every body.
- Build 5600 (needs the new server, `robrew_server_5600.zip`):
  - **Animation Editor** in Studio (Avatar > Animate): pose the arms, legs and body on a timeline with keyframes, up to 8 animations per game. Play them from a script (`Humanoid:LoadAnimation(anim):Play()`, the AnimationId is the animation's name), with `/e <name>` in the chat, or on a Rig (Properties > Emote). Other players in the server see them too.
  - **Hide name tags**: Studio > Workspace > Show names, or `Humanoid.DisplayDistanceType = None` in a script.
  - Parts that scripts clone or take out of ServerStorage keep their texture (Wood, Brick ...).
  - Players who join a community game get the whole game (they could get a smaller copy after the host's scripts had changed it).
  - Bee Swarm: visits and likes on its page, apps that are too old are asked to update instead of getting an empty world.
  - After a dropped connection you go back into the same game server by yourself.
  - Avatar: the Neutral body's legs stand under the body, the Crown sits on the head, the Bighead is smooth.
  - Moderation on the server: bad words in chat are hidden and spammers muted; names with bad words are refused.
  - Scripts may be 60,000 letters per world, the Wii's About page shows 3DS and Wii.

### 5.5

- Build 5500 (needs the new server, `robrew_server_5500.zip`, for faster joining of RoBrew's own SD-card games):
  - The middle button's menu has **Groups** where Shop was (the Shop is still under Avatar).
  - Joining a game is faster: scripts start quicker and spread their setting up over a few frames, so the screen no longer hangs.
  - Discover: games on your SD card have their own icon and top picture.
  - Scripts: `SurfaceGui` frames are drawn in the world (a character in front of a board covers it), map music starts at the beginning, saves are written to the SD card sooner.
  - Map models on the SD card: parts of a model (like a character) can be animated by a script, more vertices per map.
  - Discover: tapping a game always opens that game (it could open a different one).
  - RoBrew's own games that are not inside the app (like Bee Swarm) are fetched from the RoBrew server the first time you play or join them.
  - Many smaller fixes and more fps.

### 5.4

- Build 5400 (Groups, the new Discover ranking and the BrewBux limit for own games need the new server, `robrew_server_5400.zip`; everything else works on the old one too):
  - Groups: Friends > Groups. Make a group (5,000 BrewBux, 2 per account), join it or ask to join a private one, a group wall, roles and ranks, a group picture, and your groups on your profile.
  - Discover: games are ranked by likes, playtime and players coming back the next day. Old games nobody plays move back, and a new, well-built game gets a chance even without visits. RoBrew's own games keep their place.
  - Discover: games that live on your SD card (in `goblocks3d/dlc/`) show up first under RoBrew Games and play straight from the card. There is no DLC download.
  - RoBrew Studio: Parts turn on every axis (Properties > Orientation X, Y, Z): slopes you can walk up, tilted walls, scripts read and set `Orientation` and the full `CFrame`.
  - RoBrew Studio: 2,500 Parts per place, Parts up to 512 studs, and a 512 x 512 Baseplate.
  - RoBrew Studio: playing your own test game is private; turn on "Friends can join" in Workspace if friends may join.
  - Scripts: nicer game UI - `UIGradient`, RoBrew icons in `ImageLabel` (`"icon:NAME"`), `SurfaceGui` and `BillboardGui`, a real `ScrollingFrame`, and the GUI only redraws what changed (more fps).
  - Scripts: `RoBrew.GiveBrewBux`, `SetCoinValue`, `SetBrewBuxLimit` and `GetBrewBuxLeft` for coins in your own game (300 BrewBux an hour per player by default).
  - Settings in a game: "Look with" L / R or A B X Y (for an old 3DS without the C-stick).
  - In-game menu > People: a Trade button next to every player.
  - Recording: no more lag while you record, and RoBrew no longer freezes when a recording stops.

### 5.3

- Build 5300 (RemoteEvents between devices and the exact shared clock need the new server, `robrew_server_5300.zip`; shared Values work on the old one too):
  - Scripts: networking. Every device in a game still runs every script itself, but these are now shared:
    - `IntValue`, `NumberValue`, `StringValue` and `BoolValue` objects straight in Workspace or ReplicatedStorage (or in Folders there) are the same on every device. Set `.Value` on one device and `.Changed` fires on all; somebody who joins later gets the current values. They are found by Name (1-20 letters, digits, `_ . -`), a text is 63 characters at most.
    - `RemoteEvent:FireAllClients(...)` reaches every device and `RemoteEvent:FireClient(player, ...)` one player. Numbers, strings, booleans, Vector3, Color3, Players and small tables go along (480 characters at most). `FireServer` stays on the device itself, as before.
    - `workspace:GetServerTimeNow()` / `RoBrew.GetServerTime()` is one clock for everybody: set `EndsAt.Value = workspace:GetServerTimeNow() + 60` on the host and every device counts down to the same moment.
    - `player.Chatted:Connect(function(message) ... end)` works for everybody in the game, and `RoBrew.Chatted:Connect(function(player, message) ... end)` hears all of it.
    - `RoBrew.GetPlayerPosition(player)`, `RoBrew.GetNearestPlayer(position, maxDistance)` and `player:DistanceFromCharacter(position)` tell where the others are.
    - Things that must happen once - a round loop, picking a seeker - go inside `if RoBrew.IsHost() then ... end`: one device in the game is the host. `RoBrew.GetServerSeed()` is one number per server, so `Random.new(RoBrew.GetServerSeed())` gives the same random numbers on every device.
    - Two new templates in RoBrew Studio (Script > Templates > Server) show it: **TagGame** and **SharedMatch**.
  - Games: your own published game no longer shows twice in the list (once as yours, once from the server), and the same game under two spellings is one row.
  - Games: the bar on the top screen of a game's page (icon, name, maker) could be half missing over the turning world. Fixed; the same for the pages of the in-game menu.
  - Games: a community game built on the empty baseplate that has no top picture shows its icon on the top screen instead of an empty grey baseplate, and a new top picture (Studio > File > Top picture) shows without restarting.
  - RoBrew Studio: button shortcuts. Hold START and press X to duplicate, Y to delete, A to save, B for fine steps.
  - Emulators: the in-game menu's Help page shows a keyboard layout to set in the emulator (W A S D to walk and so on). RoBrew cannot read the keyboard itself - the emulator decides which key is which 3DS button.

### 5.2

- Build 5200:
  - Games with many sounds (Doors and others) run smoothly again. Since 4.8 the short sounds were stored packed and had to be unpacked every time one played, which cost frames on a real 3DS. They are stored unpacked again; the download is about 1.8 MB bigger for it.

### 5.1

- Build 5100 (needs the new server, `robrew_server_5100.zip`, for the console marks and the new prices):
  - RoBrew Studio: a whole Model can be moved, turned, copied and deleted. Tap its row in the Explorer (or select one of its Parts twice) and all its Parts are taken; they move along on screen while you move it. One Part of a Model selected by itself is that Part only - Duplicate copies just that Part.
  - RoBrew Studio: a selection box. Double tap the look pad and drag on the second tap: every Part inside the blue box is selected, and Move, Rotate, Duplicate and Delete take them all.
  - RoBrew Studio: the Baseplate can be deleted. Select the ground twice in a row (or pick Baseplate in the Explorer) and press Delete.
  - The three spiky hairs (Brown, Blue, Black) sit higher: the fringe no longer hangs over the eyes.
  - The Sparkle Time Fedoras (gold, red, purple) were back to front; they face forward now.
  - Shop: the newer clothes (Skull Jacket, Red Flannel, Lace Top, Striped Top, Maid Outfit, Golden Suit, Cyan Hoodie, Blossom Top, Faded Jeans, Maid Skirt) show in 3D in the grid and cost more; the old pixel patterns (Gold, Galaxy, Tuxedo, Rainbow, Lava, Pizza) are cheap now. Diamond, Camo and Plaid are no longer sold (who has one keeps it).
  - Chats: the top screen shows when a friend's last message came ("5 min ago"), and the time between messages after a pause.
  - A small 3DS and / or Wii mark by a player's name (profile, chat, the player list in a game) shows which consoles the account plays on.

### 5.0

- Build 5004:
  - The hall of cubes behind your avatar now really shows in Modern RoBrew (Avatar, Customize and the Shop). It was tied to a theme nobody could pick. Classic 2017 keeps the room.
- Build 5003:
  - The start-up jingle is gone; the quiet menu track plays from the first picture of the intro.
- Build 5002:
  - The page slides are whole now: the header of the Shop and of Customize (and the RESTOCK badge) used to stand still at once while the rest slid, which looked like a flash. The copy for the slide no longer holds the game up.
  - A start-up jingle of RoBrew's own, a note for every letter of the intro; after it a quiet menu track plays on every menu page (the Shop and Customize keep their own).
  - Seven music files nobody could hear any more are gone: the download is 53 MB.
- Build 5001:
  - The Invite page in the in-game menu no longer shows the reward on the top screen (the screen a friend looks at); it is on the touch screen only.
- Build 5000:
  - Nobody has to update any more: nothing downloads by itself. When there is a newer RoBrew, a banner says so every few minutes; Settings > Updates installs it when you want (older apps hear it from the server every five minutes).
  - Invite: 50,000 BrewBux for every new player you bring (was 5,000). Your QR code is now also in the in-game menu (the icon in the corner > Invite): it opens on the top screen, next to the list.
  - The menus no longer hitch when you change page or tab on a real 3DS (the picture for the slide is copied by the graphics chip now).
  - All of 4.8's last builds: phone-style slides, 14 new items, template clothes in the shop, a 9 MB smaller download, the Modern hall, moving and copying whole Models in Studio.
  - Needs server 5000.

### 4.8
- Build 4816:
  - The update screens can show a line from the server about the new build (now: that the download is 9 MB smaller). Older builds see "(9 MB less)" next to the version. Needs server 4818.
- Build 4815:
  - Modern theme: the hall behind your avatar now has real light - a lamp above the middle, cubes with rounded edges that catch the light, walls that darken towards the floor, and soft shadows on the floor round every cube and under your avatar.
- Build 4814:
  - Modern theme: the hall behind your avatar is redone - smooth dark grey-blue cubes with a light top, small cubes before and on the big ones, and a passage that fades into black.
- Build 4813:
  - Shop > Clothing: the clothes made from templates were missing from the shop. They are there now: Skull Jacket, Red Flannel, Lace Top, Striped Top, Maid Outfit, Golden Suit, Cyan Hoodie, Blossom Top, Faded Jeans and Maid Skirt (needs server 4815).
- Build 4812:
  - RoBrew Studio: tap a Model in the Explorer and you hold the whole Model - Move moves all of its Parts, Duplicate copies all of it.
- Build 4811:
  - The download is about 9 MB smaller (58 MB instead of 67 MB). Music and sounds are packed without loss: they sound exactly the same.
- Build 4810:
  - The nine new hairs sit properly on the head: the head no longer shows through at the back, and Headband Hair and Messy Blond Hair sit higher so the eyes are free.
- Build 4809:
  - Menus move like on a phone: the page you leave slides out while the new one slides in (no more blank flash). The same for Marketplace <> Customize, the tabs and the small pills: the old items go out one side, the new ones come in from the other.
  - 14 new items in the shop: nine hairs (Headband Hair, Brown Spiky Hair, Silver Streak Hair, Blue Spiky Hair, Pink Braids, Messy Blond Hair, Mint Long Hair, Black Spiky Hair, Pink Long Hair) and five for your back (Angel Wings, Feather Wings, White Fox Tail, Fluffy Tail, Star Guitar). They need server 4811.
- Build 4808:
  - Area 51: you can no longer walk off the edge of the map. It shows the same wave display as Zombie Attack, without the level.
  - Studio: a Part that is in a Model takes the whole Model along when you move it, and Duplicate copies the whole Model.
  - Studio: fixed the shadows that stretched and jumped next to a Part once it had a decal.
  - Three new shirts: Golden Suit, Cyan Hoodie, Blossom Top.
  - Modern theme: your avatar stands in a dark hall of blocks (real 3D) in Customize and the Marketplace.
  - A small 3DS icon next to names on profiles and in the in-game People list. The website robrew.org is in About.
- Build 4807:
  - Zombie Attack: levels go up about twice as fast; more to spend cash on - Health up to level 10, a new Damage upgrade and a Heal you can buy any time. Cash and level look like the rest of the wave display.
  - Pages now slide in like on a phone instead of fading; the tab line and pills slide to what you pick. Marketplace and Customize share the same top bar.
  - In-game menu: rows no longer overlap and setting names are no longer cut off.
  - New pants: Maid Skirt (goes with the Maid Outfit).
- Build 4806 (needs the server of this build for the lag fix):
  - The big online lag fix: players and zombies no longer run seconds behind. A 3DS that could not keep up (a full game, Zombie Attack, weak wifi) kept working through old positions and fell further and further behind; now it always gets where everybody is right now.
  - Fixed a freeze: one broken position from another player could freeze the game for everybody in that server.
  - Zombie Attack: bites only count when the zombie is really next to you (no more dying with no zombie near); when everybody is down the run starts again at wave 1 for everyone.
- Build 4803:
  - Other players no longer stop and start while they walk: between two updates they keep walking at their own speed.
  - Online play keeps up on busy moments (big waves, Old 3DS): the network part of the game no longer waits for the picture.
- Build 4802:
  - Online play: fixes for lag and players jumping around. The server no longer pauses everybody when it saves, and positions reach every 3DS in fewer, steadier packets (needs the server of this build).
  - Zombie Attack with friends: in big waves the last zombies no longer fall over and come back for everybody but the host.
  - Your own position is sent at an even ten times a second.
- Build 4801:
  - Smoother online play: the game no longer stalls on a burst of messages (players stopped and jumped).
  - Zombie Attack: your cash and level sit next to the time under the wave bar; the hit marker sound plays on every zombie hit.
  - The chat stays its normal size while you type (a long message takes two rows).
  - Limiteds: about three times as many copies, and a sold-out limited gets copies back the next day. The LIMITED U badge shows in Customize too.
  - A clearer invite screen: the RoBrew logo, "Scan to download" and the three FBI steps.
- Build 4800 (everything since 4.7 build 4702):
  - **Profile** is a new hub: **Customize** (your look, Wii U music), **Shop** (two-line names, RESTOCK chips, sort button) and **My Profile** (banner, join date, User ID, badges, statistics). New hats and limiteds, three limiteds restock every day.
  - RoBrew updates itself: when a new build is out it starts the update in the menus (B: not now; switch it off in Settings > Updates).
  - **Drop your gear**: the Drop button throws the gear you hold on the ground; walk into it to pick it up again.
  - **Trade in a game**: player list > tap a player > Trade.
  - **Background music** for your own games: Studio > SoundService > BackgroundMusic (18 songs).
  - **Bigger places**: up to 1500 Parts (was 500). Places with more than 500 Parts need build 4703.
  - **Chat** grows wide while you type, so long messages are shown in full.
  - **Jump button**: game menu > Settings > Jump button (A, B, X or Y).
  - **Examine Avatar** shows the total BrewBux value of what someone owns.
  - Zombie Attack:
    - New green HUD (WAVE, Enemies Left, Waves Until Boss, Time Left), levels from your kills with Level/Kills in the player list, Quicksand font.
    - Guns unlock with your level and you receive them for free in the shop (a dropped gun has to be picked up again).
    - Every wave has a time limit. When you go down you wait in the waiting room (with its own spawn and leaderboard) until the wave is over; when everyone is down the wave starts again.
    - A smaller wave bar and a cleaner player list (Player / Level / Kills).
    - More zombies, tough ones, better boomer explosions, hit-marker sound, BrewBux milestones.
### 4.7
- Build 4702:
  - Big green bar at the top for the big moments (publishing, saving, buying, big BrewBux rewards, trades, gifts) and a red one when something goes wrong or is removed.
  - A message from a friend slides in on the top screen with their picture.
  - Everyone's own colours (Colours page) now show for the other players: no more yellow skin for everyone.
  - The visors fit the Woman, Man and Neutral heads.
  - Invites pay 5000 BrewBux; a nicer Invite button.
  - Zombie Attack: every gun has its own kick and camera shake, some bullets miss (more with the SMG and minigun), headshots can kill at once (INSTA KILL), good hits splat, the red zombie fizzes before it blows up, far-away zombies hurry and come to you, and the BrewBux per wave climb into the thousands after wave 10.
- Build 4701: invites pay a reward, new players can type who invited them, and the invite screen asks for a clear photo to share.
- Build 4700:
  - **Trade** is in the middle menu (instead of Avatar).
  - **Invite friends: +5000 BrewBux**: the middle menu > **Invite** makes your own QR code (blue, with the logo in the middle). Take a clear photo of it and share it everywhere. For every new player who installs RoBrew with your code, or types your name under **Who invited you?** (Invite page, in their first week), you get 5000 BrewBux.
  - Limited items: a few copies come back every day, and some are out of the shop for a day.
  - Zombie Attack:
    - **Headshots**: double damage (sniper and revolver 2.5x), a burst of sparks and a sound. Certain when the middle of the screen is on the head, otherwise a chance that depends on the gun.
    - Every hit shows its damage, so the guns are easy to tell apart. SMG, minigun, rifle and flamer keep firing while you hold X.
    - Zombies are easier to hit (a head over a wall counts).
    - Smarter zombies: they follow your footsteps round corners, walk along walls and take a detour when they are stuck.
    - Zombie sounds: each zombie on its own time, never the same groan twice in a row, quieter further away and from its side.
    - The red zombie flashes, beeps faster and really explodes (everyone in the server sees it).
    - **Build Tool** in the shop ($250): build walls against the zombies (other players see them too).
    - Guns you bought stay yours; a full hotbar (9) never throws one away.
    - The leaderboard is solid and its words no longer cover your character.
  - Badges: new pictures, sharper icons in the player list, "New badge" when you earn one (Builder when you publish a game), and the **medal** for all badges or a top 3 spot on an all-time leaderboard.

### 4.6
- Build 4600:
  - Discover: a row shows a game only once, and one name only once (no more rows full of the same "Classic Obby").
  - The Community row shows the community games again.
  - After an update in an emulator, the screen says to start RoBrew again yourself (on a 3DS it starts again by itself).
  - Everything from 4.5 (trading, game search, top-screen pictures, real ragdolls ...).

### 4.5
- Build 4502: Discover no longer crashes when there are many community games (and the Community row shows them again).
- Build 4501:
  - **Real ragdolls**: when you are slapped or flung (and with `RoBrew.Ragdoll` in scripts) the body goes limp: arms, legs and head swing and flop, you land in a heap and get up from how you lie. Clothes and hats stay on. In Slap Battles you lie a moment longer.
  - Recording no longer leaves the game slow after you stop it.
  - The visors (red, blue, green) are rebuilt: no shards, and they sit round the forehead.
  - The Dominus (white and gold) no longer lets the head show through at the sides and back.
  - The update inside the app tries again by itself (also via GitHub's other address) and shows a code when it fails.
- Build 4500:
  - **Trading**: trade avatar items with a friend. Open a friend and tap **Trade**, or **Friends > Trades**, or the middle button > **Trade**. Pick up to 4 of your items and up to 4 of theirs. Your friend gets a request like a friend request and taps Accept or Decline. Then you both see a 5-second countdown (either of you can still cancel) and the items are swapped. The server checks everything again at the end. Free items can not be traded.
  - **Game search**: a Search button in Discover and in every game list.
  - **Top-screen pictures**: in Studio > File, take a **Top picture (photo)** or **Draw top picture** (pixel art, 50 x 30). Games shows it big on the top screen when your game is selected, for everyone.
  - Studio: **StarterCharacterScripts** (scripts that run in your character, again after every respawn) and a + button on StarterPlayerScripts. A Script that is destroyed stops.
  - The hotbar has **9 slots**. In Studio games you can carry more than one gun.
  - **Daily Brew** has its own map: a town square with a fountain and the Daily Brew cafe - the golden chest is on the roof terrace.
  - Clothes no longer show grey spots or loose triangles, and the sparkle fedoras no longer have odd shards.
  - Tapping a game far down a long list no longer opens 3DS Community.

### 4.4
- Build 4400 (was build 4306 of 4.3):
  - Studio: Parts may overlap and sit inside each other. Up to **500 Parts** per place (it still runs at 60 fps). New shape: **Cone**. Tap Move, Scale or Rotate again for **fine steps** (0.2 stud, 5 degrees). Insert **StringValue**, **BoolValue** and **BindableEvent**.
  - Studio Toolbox > Items: **Hat giver**, **Shirt giver**, **Pants giver** and a red **Remover** pad. What they give is for that game only, and everyone in the server sees it.
  - Studio UI tab > **Decal**: draw 16 x 16 pixel art and put it on a face of a Part.
  - Rigs (NPCs) can play an emote (always, when touched or when you come near) and get their own hat, shirt and pants.
  - Scripts: `RoBrew.Ragdoll(3)` or `Humanoid:ChangeState(Enum.HumanoidStateType.Ragdoll)` makes you fall over and get up. A Ragdoll template in Studio.
  - New game **Daily Brew**: climb the tower to the golden chest for 500 BrewBux every day. Every first sign-in of the day gives 1000 BrewBux.
  - Settings > **Chat filter**: swears and slurs, only slurs, or off (hidden words become ###).
  - You hear other players shoot in shooter games. Long chat messages wrap in the chat bubbles.
  - Create: a bin button clears one of your 6 slots.
  - New clothes (Skull Jacket, Red Flannel, Lace Top, Striped Top, Maid Outfit, Faded Jeans) and fedoras: three sparkle fedoras (limited), a Domino-style crown fedora, pinstripe fedoras and visors (the red one is free).
  - The white Dominus now has exactly the gold one's shape: it sits on the head like it. In Doors the boombox no longer sits over the flashlight and the key.
  - News from RoBrew no longer drops out of the feed when there are many posts. A nicer intro, and the Info page shows the consoles RoBrew is coming to.

### 4.3
Everything listed under 4.2 below, released as 4.3.
- Build 4301: the joining screen no longer jumps up again when the game is found.
- Apps older than the newest version get a notice and a message from RoBrew with how to update (they can still play).
- Build 4305: no more stray Trusses (and balls or cylinders) in Doors and other games after playing a place with Trusses.
- Build 4304: the white Dominus (Dominus Albus) sits straight on the head.
- Build 4303: the update inside the app works again (it stopped at GitHub's redirect). News stays on top of the feed for a week.
- Build 4302:
  - New limited hats: **Dominus Aureus**, **Dominus Albus** and **Spiked Horns**. The **Domino Crown** is back with a new model. A new LIMITED badge in the shop.
  - Zombie Attack and Area 51: every wave pays more cash and BrewBux. Your cash, upgrades and guns are kept on your account when you leave. The ALL TIME board shows the cash of everyone who played.
  - Scripts can give gear: a `Tool` named after a gear (Sword, Rifle, SMG, Shotgun, Sniper, Rocket, Minigun, Flamer, Ray Gun ...) in the Backpack becomes that gear, with `Activated`, `Equipped` and `Unequipped`. Also `Humanoid:EquipTool` and `RoBrew.GiveGear("Rifle", true)`. With CameraMode LockFirstPerson you can make an FPS.
  - Zombies and Noobs made by scripts take `Health`, `WalkSpeed` and `Damage`.
  - Studio Toolbox > Props: **Pine**, **Oak**, **Palm**, **Birch**, **Hedge**, **Flowers** and **Fern**.
  - The part limit counts everything in a place: NPCs, props, coins and gear too.

### 4.2
- Clothes: jackets, suits, hoodies and the cardigans have long sleeves now - the arms take the shirt's colour, the hands stay bare.
- Avatar > Colours: **Reset to Noob** (tap twice) takes everything off, also items an older version gave you. Your items stay in your inventory.
- Settings: Auto-jump on/off. In-game menu (START) > Settings: Camera speed and Auto-jump.
- Doors: B is crouch. In other games B opens the chat.
- Studio Toolbox > Parts: **Ball**, **Cylinder** and **Truss** (players climb it).
- Studio Explorer > Camera: **CameraMode** (Classic / LockFirstPerson) and **MaxZoomDistance**. Scripts: `Player.CameraMode`, `CameraMaxZoomDistance`.
- Studio: select a Zombie or Rig for its **Humanoid** settings: MaxHealth, WalkSpeed, Damage and Respawns.
- Studio: StarterPack > Own gear (Boombox), and the camera goes much further out to build high.
- Scripts: `Humanoid.JumpPower = 0` stops jumping; `AutoJumpEnabled`; `TrussPart`. Parts a script Destroyed no longer count towards the 300-part limit.
- Gun spawners stay; only the gun goes, and it comes back after 5 seconds.
- Zombies in Studio games are the same for every player.
- RoBrew's own games pay BrewBux in random tens.
- Game pictures were upside down - fixed. Player counts on Discover update every second; Popular shows the games most people are playing now.
- News from RoBrew at the top of the feed.
- Ladders no longer let you climb up through a floor. The neutral body's legs face the right way.
- Fewer freezes online: the server writes its files less often, and the 3DS sends its messages in one go.
- Long-sleeved shirts have prints on the sleeves too; on the woman, man and neutral bodies the prints sit on the body itself.
- Discover: Popular first, then RoBrew Games, then Community. Games with little in them, copies and "free coins" games rank lower.
- Friend requests no longer disappear when you have many; joining a friend who is in someone else's game works.
- The RoBrew account can post news from Home; it is pinned at the top of everyone's feed.
- The Updates page buttons fit on the screen.
- Update now downloads over the same encryption as the game server. On a real 3DS the old way most likely did not work, so 3.9 - 4.1 need the QR code once more.

### 4.1
- Chat: romoji. The keyboard has a third page with 22 emoji for chat, messages and your bio.
- Zombie Attack: the leaderboard is bigger and has a second page, **All time**, with the best waves of every account.
- Area 51 has the same leaderboard, up on the sand next to the shaft.
- Words on boards and signs are sharp and stand straight from every angle.
- Studio: Parts have a **Shape**: Block, Ball or Cylinder (standing or lying). Scripts set it with `Part.Shape`. A round Part still collides as its box.
- Studio: a gun or sword you place has **HitsPlayers**. Switch it on and whoever picks it up can hurt other players.
- Guns: the Blaster, Rifle, Shotgun, SMG, Sniper, Minigun and Ray Gun have new textured models.
- Starter characters: pick the man body at sign-up and you start as the bacon (Bacon Hair, Biker Jacket, Dark Green Jeans); pick the woman body and you start as the acorn (Acorn Hair, Denim Jacket, Maroon Jeans). The four clothes are free for everybody.
- Eight new shirts in the shop: Grey Suit, Black Suit, Fade Hoodie, Red Hoodie, Black Hoodie, Red Dress, Plaid Cardigan, Pink Plaid.
- Discover: **RoBrew Games** is the first row, **Community** the second.
- Avatar: the skin tones are gone from the Body tab. They are under Colours.
- Friends: the Requests tab only lists requests you received, and the list no longer flickers.
- Discover: a new row, **Newest Games**. Community is sorted by like percentage; visits count a little.

### 4.0
- Shop: buying no longer fails with "Not enough" right after you earned BrewBux. The game first saves what you earned, then buys. If something still can not be bought, the screen says exactly why.
- Zombie Attack: what rockets and bombs break is repaired after every third wave.
- Natural Disaster Survival: the Boost machine is shared by the whole server. A boost during a disaster starts the extra disaster for everybody, and everybody sees how many are stacked.
- Studio: 39 script templates in five tabs (Part, Server, Replicated, StarterGui, Player). Each one lands in the right place by itself.
- Studio: ModuleScripts can live in ReplicatedStorage, LocalScripts in StarterPlayerScripts.
- Scripts: `workspace.CurrentCamera` gave an error and is fixed; a script can now take the camera (`CameraType = Scriptable`).
- Scripts: `bit32`, `math.pow`, `math.atan2`, `math.log10`, teams, tags, `TweenPosition` / `TweenSize`, `Humanoid.StateChanged` / `Jumping` / `FreeFalling` / `Running`, and many Roblox classes, services and enums that scripts expect to exist.
- After each game RoBrew writes `perf_log.txt` to `sd:/goblocks3d/`: frames per second and where the time goes. Send it along when you report lag.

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

## Credits

The romoji in chat are made from [OpenMoji](https://openmoji.org) artwork, licensed CC BY-SA 4.0, cropped and scaled down.

# Encounter Tokens (Owlbear Rodeo + D&D Beyond)

One browser extension that keeps Owlbear Rodeo in step with D&D Beyond, read in your own
signed-in browser the way Beyond20 and AboveVTT do. Nothing goes through a server and no
login cookie is copied anywhere.

## What it does

- **Encounter to tokens:** pick a D&D Beyond encounter in the Owlbear popover, press
  **Import creatures**, set art and borders, then **Add tokens to the scene**. Each token
  gets its size, HP and AC, an optional border ring and name tag, and a link to its D&D
  Beyond creature. Player characters get a green ring and monsters a red one unless you
  pick a color by hand.
- **HP, Temp HP and AC on the tokens:** Encounter Tokens draws them itself, for the GM and
  every player: an HP bar with "HP/max", a green Temp HP bubble and a blue AC bubble.
  Stat Bubbles for D&D and Pretty Sordid are no longer needed; turn them off in the room so
  the numbers are not drawn twice. Right-click a token, **Edit stats** (Shift+S): type
  "-5" in HP or use **Damage** and the damage comes off Temp HP first (2024 rules), "+5" or
  **Heal** heals up to max HP. Right-click several tokens, **Damage or heal**, for one roll
  on many tokens, each at none, 1/4, 1/2, x1 or x2. "Hide numbers from players" leaves
  players nothing on that token, or a plain bar with no numbers when the GM turns that on in
  Combat, Settings. Players can edit tokens they control whose numbers are not hidden.
  The **Name tag** box beside the name turns a tag on or off for that one token, also on a
  token you placed by hand; a token showing Owlbear's own label gets the label as its name
  and tag, and gets the label back when the tag is turned off. The name box edits the name
  the tag shows, a Stat Bubbles name included. AC goes up to 999.
- **HP tab (GM):** every token's HP, Max, Temp HP and AC in one table, with "Hide" per token.
  **Show** all tokens or only the ones selected on the map (clicking empty map keeps the last
  selection, and ticked tokens stay listed); selected tokens are outlined. Pick **Damage** or **Heal** to
  tick tokens (the last selected ones start ticked and ticks carry over between actions; the top box ticks all), type the amount or
  press **Use last roll**, set each token's multiplier with its arrows (or Left, Right and R
  on the row; click the multiplier to set it back to x1), see each token's new HP, and press Apply; damage comes off Temp HP first.
  **Overwrite Multiple** sets HP, Max, Temp HP or AC on every ticked token; a blank box
  leaves that number. In Heal and Overwrite Multiple the numbers stay editable per token;
  Damage and Heal leave out tokens with no max HP. Drag a row by `::` to set your own order,
  in any action (kept on the token as Stat Bubbles kept it). Click a picture to select the token (click
  again to deselect, Shift or Ctrl adds), double-click to center on it. In the Select tool,
  the Encounter Tokens button or Shift+S opens the panel on the Dice tab with the cursor in
  the roll box, or closes it if it is open.
- **Dice tab (everyone):** a roll line and the scene's shared roll log. Standard notation:
  `2d20kh1+5`, `4d6dl1`, `1d8+3d6`, `d%`, `2d6!`, `8d6/2` (a fraction is rounded down). Start the roll with a command,
  or pick it in the list (Up, Down, Tab or Shift+Tab in the box change it); the line under the box says what
  Enter will roll, or that the text is not a roll: GM `r` roll for all, `gr` roll
  only the GM sees, `d` damage roll and `h` healing roll, which open the HP tab with that
  total filled in; players `r` and `pr` (private, only they see it). Each roll in the log has
  **Roll again** (same kind of roll), and for the GM **Use roll**. The log shows the newest 50
  rolls in the scene, with Stat Bubbles' old rolls, and each player keeps their own newest 25.
- **Initiative:** the **Combat** tab is the tracker, for the GM and players (players do not
  see hidden tokens). Right-click tokens, **Add to initiative**. Two styles, picked in
  Settings, as Pretty Sordid has:
  - **Counting:** type each count, **Sort** (highest first, or lowest in Settings), **Next**
    and **Back** walk the turns and count the rounds.
  - **Checkbox:** Party and Adversaries lists (player characters go to Party, the rest to
    Adversaries). A ticked box means that token has not acted. Untick it to take the turn;
    tick the current token again to hand the turn back to the one before. **New round**
    ticks every box again and adds a round when everyone has acted, or all but one in a list
    of two or more. Players can tick only Party tokens, and press New round only when the
    round is done. **Edit order** lets the GM drag tokens within and between the lists, an
    empty list included (with the handle focused, Up and Down move a token, Left and Right
    move it to the other list). This style keeps its own turn: live sync still copies each
    count from D&D Beyond but does not take the turn from it or send the turn back.
  The round shows with **-**, **Reset** and **+** (Reset leaves **Undo reset** until the next
  round, and a notice unless turned off). Settings can hide Back and the round controls, or
  turn the round counter off, which tells other extensions there is no round. Other
  extensions can set the round on `general.initiative.setRound`. Double-click a row to find
  the token; the tokens selected on the map are marked. While a fight runs (a turn is set,
  the round is past 1, or in Checkbox style someone has acted), Encounter Tokens' button in
  Owlbear's top bar shows the round ("R3", or "On" with the round counter off) for everyone,
  and opening it goes straight to the Combat tab. With the round counter off, only a set turn
  or an acted flag counts. Once the fight ends, it opens on the tab used last again.
- **Settings (Combat, GM):** the bar's place (above or below the token, outside its border
  ring so the name tag below stays clear), space between token and bar (a negative number
  brings the bar and bubbles in over the token, as Stat Bubbles' offset could), the plain
  bar for players (0 to 20 steps), the turn marker, name tags, and the name tag's place (below
  the token, or past the HP bar, which is above it when the bar is on top, as Stat Bubbles
  drew it). The space runs from -200 to 200. **Change for: This scene only** gives the
  open scene its own value for any of those, with a box to go back to the room's.
- **Live sync, D&D Beyond to Owlbear:** HP, temp HP and AC of the players you pick, and of
  the encounter's monsters, go onto their tokens. Tokens made by the import
  are linked already. Other tokens are matched by name: monsters also by max HP and AC
  when the token already has them (a token with none set matches on name
  alone); players by full name, or first name when only one player has it. "Goblin 2"
  pairs with the second goblin still without a token, in the combat tracker's order, or in initiative order when
  no tracker tab is open. A second token linked to the same creature is listed in the
  popover and not synced. Any token can be linked by hand. The sync runs in
  Owlbear's background page about every 5 seconds, and at once when D&D Beyond announces
  a saved character on its game log.
- **Initiative sync:** D&D Beyond's initiative, turn order and round go into the Combat
  tab, in D&D Beyond's turn order, so Next walks the same turns. The current turn comes only
  from an open combat tracker tab; with none open, the current turn in Owlbear is left as it
  is. Entries you added by hand go in by their own count. A creature you take out of
  initiative stays out until its D&D Beyond initiative changes. The round is copied when it
  changes in D&D Beyond, so a round you set with Owlbear's buttons stays until D&D Beyond
  moves on. In Checkbox style only the counts are copied.
- **Temp HP first, from D&D Beyond too:** when D&D Beyond's HP drops while its Temp HP stays
  the same and above 0, the token gets the damage taken off Temp HP first, and with
  send-back on the corrected HP and Temp HP go back to D&D Beyond.
- **Owlbear to D&D Beyond (when "Send Owlbear changes back" is on):**
  - Player HP and temp HP: D&D Beyond's own character HP call (the one the sheet uses),
    after reading the character again just before writing. This works only for characters
    your D&D Beyond login can edit. Players' own characters usually are not, so their HP
    changed in Owlbear is refused and the popover says so.
  - Monster HP: sent with the same call D&D Beyond's combat tracker uses to save the
    encounter. The extension learns that call by watching the tracker save once in your
    browser (open an encounter's combat tracker on dndbeyond.com and change one HP or
    initiative there). Until then the change stays in Owlbear and the popover says so. An
    open combat tracker tab for that encounter is reloaded after each save, so it does not
    save its older copy over the change. HP and initiative of monsters D&D Beyond keeps as
    one entry with a count above 1 cannot be sent back one by one. Not tested against D&D Beyond yet.
  - Initiative: typed into the open combat tracker tab when there is one; otherwise sent
    with the learned save call. With neither, it stays in Owlbear and the popover says so.
  - Next turn: pressing Next in the Combat tab presses D&D Beyond's next-turn button, only
    while that encounter's combat tracker is open in a tab of this browser.
  - Max HP and AC are never sent back.
- **Paste-in** still works with no browser extension: paste stat blocks or quick lines
  (`3x Goblin AC 15 HP 7 (2d6) Small`) and press **Read**.

Only the GM's browser reads or writes D&D Beyond. Players need nothing beyond Encounter
Tokens being on in the room.

- **Encounters from the Multiverse Codex (0.6.0):** the Codex's Send button opens `codex.html` on
  the same Pages site. With the extension on, that page makes the encounter in your D&D Beyond
  campaign (monsters found by name, and your player characters), reads it
  back to check it, and marks it as the open encounter. Owlbear's main D&D Beyond button then
  places it. A Codex creature D&D Beyond does not have is placed in Owlbear with the Codex's HP
  and AC and tracked there only. Sending the same encounter twice does not make a second copy.
- **Codex creatures as D&D Beyond homebrew (0.7.0):** a Codex monster with a creator-facing stat
  block (the Butcher, Gorethian, the Maul) can be made as your homebrew monster on D&D Beyond from
  that block, so it is in the encounter on both sides. Your own homebrew with the same name is used
  instead of making another. The extension fills D&D Beyond's own homebrew builder forms from a
  dndbeyond.com tab (it opens one in the background if none is open); the method follows
  beyond-mcp's documented builder protocol (MIT). Anything the builder does not list (a resistance
  "of the type chosen", a language it lacks) is named on the page, not guessed. If the homebrew
  cannot be made, that creature goes to Owlbear only with the Codex's numbers, and the reason is shown.

## Install on a computer (Chrome, Vivaldi or Edge)

1. Unzip `encounter-tokens-extension.zip`. It holds one folder, `extension`, and this README.
2. Open the browser's extensions page (`chrome://extensions`), turn on **Developer mode**,
   press **Load unpacked**, pick the `extension` folder.
3. Sign in to dndbeyond.com in that browser.
4. Open an Owlbear Rodeo room. In Owlbear: Profile, **Add Extension**, paste this link, Add:
   `https://normackattack.github.io/encounter-tokens/manifest.json`
   (the extension's toolbar button and the bar in Owlbear also offer it to copy). Then turn
   **Encounter Tokens** on for the room. Or press **Set it up** on the bar Owlbear shows in a
   room without it: the extension then opens Add Extension, adds its own link, presses Add and
   turns it on in the room. If it cannot find Owlbear's buttons it stops and says which step is
   left. When you open Add Extension yourself, the extension leaves that box alone.
   After any change to the Owlbear link's manifest, clear the browser's cached images and files
   (in Vivaldi: Settings, Privacy and security, Clear browsing data, Cached images and files),
   or Owlbear may keep showing the old one and say "Unable to load extension".
5. If **Stat Bubbles for D&D** or **Pretty Sordid** is on in the room, turn it off: Encounter
   Tokens does both now. Tokens keep their HP, AC, Temp HP, hidden flag, list order,
   initiative, checkbox group and flag, and Stat Bubbles name tags. The room keeps Stat
   Bubbles' bar settings and each scene its own Stat Bubbles scene settings until you change
   them in Combat, Settings, and Pretty Sordid's sort, checkbox style and notice settings
   carry over, with Pretty Sordid's round counter and Back controls choices and its option to
   select the token whose turn it is. Stat Bubbles' old rolls show in the Dice tab's log.

## Install on an Android phone (Vivaldi)

Chrome, Brave, Opera and Samsung Internet on Android do not take extensions. Vivaldi for
Android does, and loads a folder in Developer Mode (Vivaldi help, "Extensions on Android").

1. Install Vivaldi from Google Play.
2. Download `encounter-tokens-extension.zip` and unzip it in your Files app, so there is a
   folder named `extension` and this README.md. Vivaldi loads a folder, not a zip.
3. In Vivaldi, turn on **Desktop site** in the menu (Vivaldi's help says to keep it on for
   extensions; it also gives D&D Beyond's desktop page layout, which this reads).
4. Tap the **Extensions** button on the address bar, then **Manage Extensions**. Turn on
   **Developer Mode** (top right), tap **Load unpacked**, find the `extension` folder,
   tap **Select Folder**.
5. Sign in to dndbeyond.com and owlbear.rodeo in Vivaldi, then add the Owlbear part as in
   steps 4 and 5 above.

On a phone, Android pauses tabs you are not looking at. While you look at D&D Beyond, the
Owlbear tab's sync pauses and catches up when you return. The combat tracker tab pauses
while you look at Owlbear, so on a phone the current turn does not come across (the turn
in the Combat tab is left alone), and the next-turn send-back and tab-typed initiative fail
with "the combat tracker tab did not answer". On a phone, press Next in the Combat tab and
in D&D Beyond yourself.

## What only your browser can test

Nothing here has run against D&D Beyond or Owlbear Rodeo; the sandbox it was built in may
not reach either, and must not sign in. Owlbear did not take the extension's own address
(`chrome-extension://lipbikfbgkdjopcpijdepanbmigapbcl/owlbear.json`), so this build points
Owlbear at the copy hosted on GitHub Pages instead. Untested until your browser proves it:
the Add Extension helper bar; the hosted pages reaching the browser extension; D&D Beyond accepting each call from the extension (sign-in reuse, party
summary, game log connection, HP write, encounter save); and how Owlbear lays out on a
phone.

Players load the Owlbear part from GitHub Pages, so they see the panel and the built-in
token art too. Only the GM's browser has the browser extension, so only the GM's copy reads
or writes D&D Beyond; on players' screens the panel offers paste-in. A build without
`OWL_ORIGIN` serves the pages from the browser extension instead; then players do not get
them, and **Add tokens** asks for art from your Owlbear library for each creature.

## How the pieces fit Owlbear

- Token: an Image item on the CHARACTER layer. Size, from the 2024 Free Rules, Playing
  the Game, Creature Size and Space table: Tiny, Small, Medium 1 square; Large 2 (10 by
  10 ft.); Huge 3 (15 by 15 ft.); Gargantuan 4 (20 by 20 ft.; the 2014 table says "20
  by 20 ft. or larger"). Tiny gets a full square so it can be clicked.
- Library art keeps the turn you set in Owlbear, and is scaled so
  its longer side covers the creature's squares, centered on the border ring.
- HP/AC: item metadata key `com.owlbear-rodeo-bubbles-extension/metadata` with
  `health`, `max health`, `temporary health`, `armor class` and `hide`, the same names
  Stat Bubbles for D&D uses, so tokens set up with it keep their numbers. The bar, bubbles,
  name tag and turn marker are drawn by Encounter Tokens' background page in each browser as
  local items attached to the token: they follow it and cannot be clicked. The name tag and the
  "Turn" marker are drawn as map text on a dark box, sized from the token (text 14% of its
  smaller side: about a seventh of a square for a Medium token, with the box about a fifth;
  twice that for a Large one), so
  they zoom with the map like the token. They are not Owlbear labels, which keep one size on
  screen at every zoom.
- Initiative: item key `com.pretty-initiative/metadata` (`count`, `active`, and for the
  checkbox style `group`, `ready`, `groupIndex`) and scene keys `com.pretty-initiative/order`,
  `com.pretty-initiative/roundCount` and `com.pretty-initiative/previousStack`, the same names
  Pretty Sordid uses, so tokens already in its tracker stay in initiative.
- Rolls: one scene key per player, `com.icon-encounter-tokens/rolls/<player id>`, newest first,
  so two people rolling at once do not overwrite each other. Owlbear's docs give no size limit
  for scene metadata, so each player keeps 25 rolls of at most 200 characters. Stat Bubbles'
  `com.owlbear-rodeo-bubbles-extension/diceRolls` is read, never written.
- Dice: @dice-roller/rpg-dice-roller 5.5.4 (MIT), built as its own `dice.js` and loaded the
  first time someone rolls, so the panel opens as fast as before. Round changes are also
  announced on `general.initiative.roundChange` for other extensions.
- Border: a Circle shape attached to the token, so it moves and deletes with it. The name
  tag is drawn below the token, outside the ring. Tokens placed by older versions with
  Owlbear's own label under the ring get their name moved to a tag once per scene.
- Images must allow other sites to load them (Owlbear's docs: the image URL "must
  have CORS enabled"). Art from your own Owlbear library always works. The bundled
  default token lives on GitHub Pages with the Owlbear pages, so that host must send
  `Access-Control-Allow-Origin` for it. GitHub staff said in 2021 that Pages does this for
  public sites; check it once hosted.

## Sources and licenses

Calls and field names come from reading these tools, with no code copied except where noted:
AboveVTT (`DDBApi.js`, AGPL-3.0: token, encounter and monster calls), Beyond in Owlbear
(`relay/relay.py`, no license file, facts only: party summary call, game log event,
HP write and re-read, campaign character list), dnd_bot_dashboard and ddb-importer (max HP
and AC rules), Beyond20 and Beyond Health (sheet reading), Pretty Sordid v1.6.2 and Stat
Bubbles for D&D 1.9.13 (GPL-3.0: metadata key names and how each feature behaves, read to
rebuild them; none of their code is used). The dice roller is @dice-roller/rpg-dice-roller
(MIT), used as a library. DDB Gamelog's license forbids reverse
engineering; its code was not opened.

## Build and test

```
npm install
npm run build     # dist/ (web-hosted Owlbear pages), extension/, build/encounter-tokens-extension.zip
npm test          # 354 tests: parsing, layout, D&D Beyond readers, extension hub, sync loop, HP and initiative rules, popover, built files
```

`npm run build` hosts the Owlbear pages at the `owlOrigin` address in package.json
(GitHub Pages); set `OWL_ORIGIN` to build for another address. The fixed public key in the
extension only matters for a build with `OWL_ORIGIN=` (empty), whose Owlbear link is inside
the extension; Owlbear did not accept that link. If esbuild, the SDK and jsdom are installed elsewhere:

```
ESBUILD_PATH=/path/node_modules/esbuild/lib/main.js NODE_PATH=/path/node_modules node build.mjs
JSDOM_PATH=/path/node_modules/jsdom/lib/api.js node --test tests/*.test.mjs
```

Hosting `dist/`: build with `OWL_ORIGIN` set to the address `dist/` is served at, for example
`OWL_ORIGIN=https://normackattack.github.io/encounter-tokens node build.mjs`. Owlbear reads
manifest paths from the site root, so the hosted manifest gets the folder in front
(`/encounter-tokens/index.html`), as other extensions hosted in a folder do. The browser
extension built this way also gets a small script for those pages, so they reach it.

## Player characters
The one press places the player characters in the encounter too, in one row, with their
current HP, Temp HP and AC from D&D Beyond. They are always visible, with their stats shown
to players, whatever the hide options say for monsters. They are placed one square (Medium),
since D&D Beyond does not give a character's size here. A character who already has a token
in the scene (linked, the same name, or a unique first name) gets no second token: that
token is linked and synced instead. When more than one token could be that character, none is
added or linked, and the panel names the character.

Under **Player characters to add and follow**, every character in the encounter just read
starts ticked. Untick one to leave it out: its row leaves the list, **Add** and the one press
do not place it, and the live sync does not follow it. The untick is kept in the room, so the
same character stays out of later encounters until it is ticked again, which brings its row
back.

## Token art
When an encounter is read from D&D Beyond, each creature's token, monsters and player
characters alike, uses its D&D Beyond art (a character's avatar),
cut round, with the border drawn on top. D&D Beyond's image links do not allow use from
another site, which every player's Owlbear needs, so the art is shown through wsrv.nl, a free
public image service that crops it and allows that. The GM's and each player's browser ask
wsrv.nl for the image: it gets the public art link and, as any website does, the browser's
address, and may see that the request came from Owlbear Rodeo.
Creatures with no art, or art that does not load, keep the default token, and the panel says
which ones. Art picked by hand (Owlbear library or an image link) still replaces it.

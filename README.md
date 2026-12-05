# Red Mound

A backyard war of fire ants. Four colonies share one yard, and the last colony standing wins. Red Mound is a browser game in one HTML file, with no build step and no install. The splash and menu pictures (`splash.jpg`, `menu.jpg`) and the theme music (`theme.mp3`) sit next to it.

## Play

Open `index.html` in any modern browser. Once GitHub Pages is on, you can also play it at
https://jasonadams76-eng.github.io/RedMound/

The game opens on a splash screen with the theme music, then a menu where you can start a new game, resume, play online, or step through the 13-page How to Play tutorial. New players see a banner pointing them to the tutorial until they open it. New Game asks for a difficulty and remembers your last pick, and the level shows in the top bar:

- **Easy:** rivals start with fewer ants and less food, gather about 20% slower, wait about 5 more days before attacking and want bigger armies. Creatures come less often, and you start with 30 extra food.
- **Normal:** the standard game.
- **Hard:** rivals start with more ants and food, gather about 20% faster, attack about 4 days sooner with smaller armies, and creatures come more often.

## Multiplayer

Up to four people can play online, each running one colony. Choose **Multiplayer** on the main menu:

- **Host a game** gives you a room code like ANT-K7Q2. Friends choose Multiplayer, type the code and click **Join**.
- In the lobby each player picks their colour with the **Pick** buttons and can switch until the match starts. The host sets every other colony to **Open**, **Computer** or **Empty**, picks the difficulty for the computer colonies, and clicks **Start match**. Open colonies that nobody took are run by the computer.
- The host's browser runs the match, and everyone sees only what their own colony can see. Only the host can pause or change the speed.
- If a player drops out, the computer runs their colony until they rejoin with the same code. If the host leaves, the match ends for everyone.
- A player whose colony is wiped out can keep watching the whole yard until the match ends.

Players connect browser to browser through [PeerJS](https://peerjs.com/) and its free public connection service, so there is no server to run. Some strict work or school networks block these connections.

When you play on the website and a new version is pushed, a popup offers a **Reload** button to load it (checked every 5 minutes and when you return to the tab). Little ants crawl through the tunnels in the menu picture. The Menu button or Esc pauses a match and opens the menu, and the end-of-match screen has a Return to Main Menu button.

## How to play

- **Win by wiping out every rival colony.** You play the red colony against the Black, Gold and Blue colonies, each with its own AI style.
- **Fog of war:** the yard stays dark until your ants explore it. Scouts report when they find a rival mound.
- **Foragers** lay an amber scent trail home from food. Use **Paint trail** to draw your own trails toward food.
- **Defenders** (pale ring) never leave their own mound. **Raiders** from all your mounds fight as one army. Use **Command raiders** to send them anywhere in the yard.
- **Creatures:** spiders, beetles and centipedes guard big prizes. Foragers flee them, but soldiers can bring them down. A red X marks where one killed your ants.
- **Recruit creatures:** right-click a creature with raiders selected and choose **Attack** or **Offer food** (20 for a spider, 25 for a beetle, 40 for a centipede). About half the time it joins you as a raider (red ring) and the prize it guarded is free to take. If it refuses, your raiders fight it. Each creature hears only one offer.
- **Patrol:** select raiders and press **Patrol** (or P). They spread out in a ring around the nearest of your mounds, intercept anything that comes near your workers, and return to their spots instead of chasing far.
- **Storming a mound:** raiders fight through an enemy nest chamber by chamber, from the entrance toward the queen. She keeps moving to her best-guarded room and can only be hurt once every other room has fallen. Taking a brood room destroys its eggs and larvae, and taking a food room carries off its stores. A raid window shows the inside of the mound you're storming. If attackers pull out, the defenders retake the rooms.
- **Alliances:** click **Offer alliance** on a colony you've found in the Colonies panel. Computer colonies decide in a few seconds; another player gets a popup to accept or decline. Allies' ants don't fight each other and computer allies won't attack you. Ordering an attack on an ally (or clicking **Allied ✓** to break it) asks you to confirm first. A computer ally may betray you once it grows much stronger. When only allies are left, every colony votes on sharing the victory: all yes is a shared win, and any no ends every alliance so the fight goes on.
- **Outposts:** wipe out a mound, hold it with raiders for a day, and a young queen moves in as your outpost.
- **Workforce:** each mound has its own sliders that add up to 100%. They set what new ants become when they hatch (foragers, diggers, nurses, defenders or raiders). Home and Outpost tabs switch between mounds in the Workforce and Nest panels.
- **Retrain** lets you set how many ants each mound should have in each job. Ants switch jobs a few at a time, about 12 per game day.
- **Upgrades** (U, or the Upgrades button at the top, which glows when you can afford one): spend food to make every ant in a job better, at all of your mounds. Each job has 3 tiers costing 40, 90 and 160 food, and each takes one game day to research, one at a time. Only 2 jobs can reach tier 3, so each colony picks its specialties (forager food memory, raider siege breakers, defender fortress, digger tunnel network and so on). Computer colonies upgrade too, and a ★ in the Colonies list shows how many upgrades a colony has.
- **Diggers** at a fully dug mound move to one of your mounds that still has room. When every nest is full, the Diggers slider locks at 0% and the diggers retrain into other jobs.
- Alerts and banners warn you when a mound is under attack, with a button to jump there.

**Keys:** Space pauses, 1 2 3 set the speed, + and - zoom, arrow keys pan, A selects all raiders, P sets them to patrol, R releases them, Esc clears.

## Hosting on GitHub Pages

1. On GitHub, open the repo and go to **Settings**, then **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Pick the **main** branch and the **/ (root)** folder, then click **Save**.
4. After a minute or two, the game is live at the address shown on that page.

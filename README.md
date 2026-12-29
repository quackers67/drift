# Drift

Called Driftline before its first release; the source still uses that name inside.

A Windows fishing macro for the Roblox game Fisch. It casts, shakes, reels, notices whether the fish was caught, and goes again. It can also place, wait for and claim crab cages.

It looks at the picture on your screen and uses ordinary mouse clicks and key presses. It does not touch Roblox's memory or files or need administrator rights. It uses the internet for one thing only: looking for its own updates, once an update address is set. You can turn that off in Settings.

> **Tried in the real game with one rod only, Lullaby.** In the latest run it made 10 casts and lost nothing. Every other rod's ability has only been tested on a simulated reel or on pictures, and some not even that. If something goes wrong, switch *Play the rod's ability* and *Perfect cast* off in Settings. See [What was tested](#what-was-tested).

## Read this first: the risk

Any macro can cost you your account. Nobody can promise otherwise.

- **Fisch:** the rule quoted from its Discord is "While macros are allowed within Fisch, any form of sharing is disallowed and can result in an immediate Ban and possibly an additional Game Ban." That quote is second hand and dates from March 2025. An older quote of the FAQ calls macros frowned upon and bannable in some cases. In October 2026 players reported more bans, which is not officially confirmed.
- **Roblox:** its Community Standards forbid cheating, exploits, and automation used to disrupt games. They do not name macros. Roblox's Terms of Use could not be opened during the research, so they were not checked.
- **So:** read the current rules in the Fisch Discord before you start, and do not share, link or stream this macro there.

Drift does nothing to hide itself, on purpose.

Sources: [robloxguides.org](https://robloxguides.org/is-macroing-allowed-in-fisch.html), [roonby.com, October 2026](https://roonby.com/2026/10/03/fisch-is-banning-macros-more-now/), [roonby.com, March 2025](https://roonby.com/2025/03/05/fisch-macro-controversy-is-it-bannable-now/), [Roblox Community Standards](https://about.roblox.com/community-standards)

## Setup

1. You need Windows 10 or 11 (64-bit) and the **.NET 10 Desktop Runtime** from Microsoft. The PC it was built on already has it.
2. Open `dist/Drift.exe`. You can move that one file anywhere.
3. Press **Practice** to watch it play a simulated reel. Your mouse is not used.
4. In Fisch: hold your rod, stand facing water, and keep the reel visible.
5. Press **Start**, or **F6** with the game in front.

| Key | What it does |
|---|---|
| F6 | Start and stop: fishing or crab cages, whichever page you opened last |
| F8 | Emergency stop |
| F7 | Take a picture for calibration |
| Mouse into the top left corner of the main screen | Also an emergency stop |

The keys can be changed in Settings. If you switch to another window, Drift lets go of the mouse button and sends nothing until Roblox is in front again.

## Rods and abilities

At every start Drift reads the rod's name from slot 1 of the hotbar, takes it in hand, and plays its ability while reeling. You can also choose the rod yourself under Settings.

| Rod | What it does | Checked on |
|---|---|---|
| Lullaby | Presses only while the arm is over a lit part of the ring. Learns your click delay from its misses | **Live**, simulation and 192 real pictures |
| Black Fairy | Right clicks as the line crosses the hole in the knife | Reel: 188 real pictures. Knife: simulation only |
| Maelstrom | Lets go when the charge is full, with the fish always inside | Simulation |
| Dreambreaker | Notices when hold and release swap | Simulation |
| Cupid's Bow, Requiem, Jinglestar Rod, Lemonade Serenade, Santa's Wishkeeper | Times holds and releases to the rod's rhythm | Steering only, in simulation |
| Oppressor, Record Breaker, Xorcist, Dutchman's Rod, Meteoric Rod, Nutcracker Caster, Pinion's Aria, Starshell Rod, Santa's Miracle Rod, Halibut Harpoon, Fruitline | Plays the rod's own small game | **Never seen working.** Only checked that they do not crash or click for no reason |

All other rods reel normally. MiguRod, Noiseform and Stellarwave Melody have minigames that the owner's macro plays and Drift does not.

Rods that press a key use the *Special key* from Settings. It must be the same as Special Action in Fisch's own settings.

**If an ability is missed:** the log says after every reel how many were seen and pressed. Switch on *Save pictures of ability reels* to keep pictures of what Drift saw. They stay on your PC.

**Perfect cast** watches the power bar and lets go when it is full. For that it sets the camera zoom at every start. If it cannot see the bar it holds for the time in your profile.

## Crab cages

1. Put your crab cages in **hotbar slot 9** and stand at the water's edge.
2. On the **Crab cages** page choose the kind of cage. Leave the number at 0 to place them all.
3. Press Start or F6. You have 4 seconds to point the mouse at the water until the preview turns green.

Drift holds the left button until slot 9 is empty, waits, then holds E to claim. Stay where you are: claiming only works next to the cages. While it waits you can use your PC, or let it fish.

| Cage | Wait after the last one |
|---|---|
| Reinforced | 10 min |
| Relic | 6 min |
| Crab Cage | 5 min |
| Golden | 4 min |
| Coral | 2 min |

100 Reinforced cages take about 14 minutes: 100 s to place, 10 min to wait, up to 2 min to claim. The times come from [fischipedia.org](https://fischipedia.org/wiki/Crab_Cages). Fisch keeps unclaimed cages when you leave, and **Claim only** collects them later.

The number of cages shown is worked out from the time, at one a second. If your game is slower or faster, change *Time for one cage*.

## Sending out updates

Every copy looks for a new version at start and every 3 hours, downloads it, and puts it in with *Restart and update* or when the window closes. It only accepts files signed with your key.

Updates come from [quackers67/drift](https://github.com/quackers67/drift/releases). For every new version, run this with the next number:

```powershell
.\release.ps1 -Version 1.2.0 -Notes "What is new, in one sentence."
```

It puts three files into `release`. Drop them into a new release on GitHub, and everyone gets it. Copies from before the first release (called Driftline) have no update address, so those people need to download it once more.

**Keep a safe copy of the signing key** (`.drift\signing-key.pem` in your user folder) and never share or upload it. Without it you cannot send updates to existing users. Anyone who has it could.

## Calibration

The standard positions should fit most window sizes, so try without it first. If the live reel view stays empty while you are reeling:

1. Press **F7** in the game while a reel is on screen and the fish is inside the bar.
2. On the Calibrate page press **Find the reel for me**, then **Check reading**.
3. If it is still off, drag the boxes yourself. Scroll to zoom, use the arrow keys to nudge, and hold Shift with the arrows to resize.
4. Press **Save calibration**. Each game window size keeps its own.

If your rod has a coloured skin, choose the *Coloured rod* profile and use **Pick fish colour** and **Pick bar colour**.

## Settings

Changes save themselves to `drift-settings.json` next to the exe, or to `%APPDATA%\Drift` if that folder is read-only.

**Profiles** hold one set of numbers per rod. Four are included, and you can copy them to make your own.

| Profile | For |
|---|---|
| All-rounder | Most rods. Start here |
| Small bar | Rods with low Control |
| Slow PC | Low FPS or lag |
| Coloured rod | Skins that recolour the bar or fish |

| If this happens | Change this |
|---|---|
| The cast is too short or too long | Hold the cast for |
| Casts go missing after a catch | Raise *Wait before the next cast* |
| The emote menu opens while casting | Press `\` (`#` on a UK keyboard) once in the game, in case it is still choosing buttons |
| Shaking does nothing | *How to shake*: try *Click* instead of *Smart* |
| The bar jitters around the fish | Lower *Steering strength* |
| The bar lags behind the fish | Raise *Steering strength* |
| The bar keeps overshooting | Raise *Delay to make up for* |
| It should stop by itself | *Stop after catches*, *Stop after minutes* or *Stop after fish lost in a row* |
| It should use a totem or potion | *Use an item while fishing* |

If nothing bites it casts again. After two failed casts it takes the rod out again (key 1 by default), and after eight it stops.

## What it cannot do

- The minigames of MiguRod, Noiseform and Stellarwave Melody
- Protect a catch streak: any lost fish ends it
- Selling, buying cages, walking, or anything else besides fishing and crab cages
- Run in the background: Roblox has to be the window in front

## What was tested

**Live, third run, 28 December 2026 (with abilities and perfect cast):** 3 minutes at 2560 x 1417 with a Lullaby rod. The game's streak counter went from 15 to 26, so nothing was lost.

- The rod's name was read correctly, the zoom was set, and 9 of 10 casts let go at the top of the power bar. One was just past it.
- Lullaby: in the 8 reels with a metronome result, 199 presses, 9 of them off the beat, all with the fast 0.79 s swing.
- One fault: the message after a catch was sometimes taken for a faded reel. Drift kept clicking for a few seconds, counted 3 reels as unclear, and showed 9 catches instead of 11. This is fixed and checked on 80 pictures from the run, and the owner reports that it works.
- Another fault, found by the owner afterwards: casting could open the emote menu. The likely cause is that Drift pressed the `\` key after every cast, before SHAKE was on screen, so Roblox's selector sat on the emote icon and Enter opened it. It now taps only Enter. For a SHAKE button that is stuck it presses `\`, S and Enter in that order, turns the selector off again, and otherwise uses the mouse. The owner reports that it works.

**Live, second run, 28 December 2026 (before abilities and perfect cast were added):** 3 minutes 13 seconds, 13 casts, 13 caught, 0 lost. The game's own catch messages confirm all 13. The fish was in the bar 93 to 98 % of the time, and it stopped by itself at the time limit.

**Live, first run, same day (older version):** about one minute at 2560 x 1440 with a Lullaby rod. All 4 finished casts reached a reel, with 3 fish caught and 1 lost. Casting, shaking with Enter, telling catches from losses, and the Stop button worked. Two things did not:

- The rod's rainbow bar was only half recognised. The reader now handles pale, colourful bars and emblems inside the bar.
- The rod has a metronome, and each press off the beat costs 5 % progress ([guide](https://allthings.how/fisch-lullaby-rod-every-mode-buff-stats-and-how-it-works/)). The many short presses most likely lost the fish. Bars wider than about half the track are now steered with roughly one press per reel.

**Not live, current version:** every check passes, 205 on the simulation and on nine strips cut from the live run, and 9 on two public screenshots of a real reel.

| Ability test (simulated) | Result |
|---|---|
| Lullaby, 1.5 s swing | 46 of 46 presses on the beat |
| Lullaby, 0.75 s swing | 76 of 79 |
| Lullaby, three small lit pieces | 73 of 75 |
| Lullaby at 20 looks a second with hitches | 40 of 43 |
| Black Fairy, knife | 20 of 20 hit |
| Maelstrom | 21 of 22 full charges paid |
| Dreambreaker | swap noticed 10 of 10 times |
| Perfect cast at three window sizes | 96 to 98 % power every time |

On pictures the owner's macro had saved: the metronome's arm was found in 142 of 192 Lullaby pictures and the reel in 106 of 188 Black Fairy pictures. Many of the rest show the catch message or no full reel. The power bar was found in 19 of 20 cast pictures, and the rod's name was read correctly in 6 of 6 hotbar pictures. Those pictures are not included.

| Steering test (simulated) | Time the fish was in the bar |
|---|---|
| Ordinary rod | 97 % |
| Small bar | 88 % |
| Wide bar with a metronome | 96 to 99 % |
| Very jumpy fish | 82 % |
| 20 FPS with 100 ms delay | 88 % |

The simulation was written for this project, so expect the real game to be harder. The reel reader also passed 9 of 9 checks on two public screenshots of a real reel. Those pictures are not included.

The exe was started normally: it loads in about a second, closes cleanly, and showed no network connections. On a very busy PC Windows itself can take 10 seconds or more to show any new window.

**Crab cages:** only tested on a simulation: 1, 7 and 100 cages, several rounds, losing the window, and stopping at any moment. Finding slot 9 was checked on 6 real hotbar pictures, but none shows a slot 9 in hand, so that was drawn in.

**Updates:** a real 1.1.0 found, downloaded and became 1.2.0 on this PC, from a test server. Unsigned, changed, damaged and stalled files are refused. Not tried from GitHub yet.

**Not tested live:** crab cages, using an item while fishing, fishing while cages fill, the abilities of all rods except Lullaby, reading other rods' names, other window sizes, long sessions, F6 and F8 and the corner stop, clicking the SHAKE button (Enter was enough), and recovery after missed casts.

## Macros studied

These were read as source code or documentation on the web. None were downloaded or run, and no code was copied from the ones in this table. Ideas came from the group as a whole.

| Project | Licence | Language | How it sees and shakes | How it reels |
|---|---|---|---|---|
| [ScentofStars/Fisch-Macro-V12](https://github.com/ScentofStars/Fisch-Macro-V12) (includes AsphaltCake's V11) | none | AutoHotkey 1 | Fish, bar and arrow by exact colour. Shakes by white pixel or Enter. The reel is over when the fish colour vanishes | Timed presses and counter-presses, tuned per Control stat |
| [Cweamy/Fisch-Cream-s-Macro](https://github.com/Cweamy/Fisch-Cream-s-Macro) | GPL-3.0 | AutoHotkey 1 | Colour lists for fish and bar | Control value sets the bar width, with side zones |
| [newsoyes/auto-fishc-roblox](https://github.com/newsoyes/auto-fishc-roblox) | MIT | AutoHotkey 1 | Colours with widening tolerance. Click or navigation shake | Timed presses |
| [yatonomacro/DeepFish](https://github.com/yatonomacro/DeepFish) * | none | AutoHotkey 1 | Colours, profiles, totem and webhook settings | Not studied closely |
| [aloosh-code/fisch-macro](https://github.com/aloosh-code/fisch-macro) | MIT | C# | Colour share per column. Enter shake. Checks the window is in front | Speed and braking distance |
| [obfuscated-tm/fisch-macro](https://github.com/obfuscated-tm/fisch-macro) | none shown | Python | Shapes instead of colours. Progress strip decides the catch | Rapid on/off pulses with a predicted bar position |
| [benza505/Benz-Fisch-Macro](https://github.com/benza505/Benz-Fisch-Macro) | GPL-3.0 | Python | Shapes, SHAKE text matching | Delay-aware braking, learns the acceleration |
| [Ichirkuy/fisch-macro](https://github.com/Ichirkuy/fisch-macro) | none | Python | Segments, automatic calibration | Not studied closely |
| [frogboy5/fisch-macro-wayland](https://github.com/frogboy5/fisch-macro-wayland) | GPL-3.0 | Python | White bar mask, Enter shake, casts again after 20 s | Tap length control |
| [Patryk55o/FischMacroLinux](https://github.com/Patryk55o/FischMacroLinux) | GPL-3.0 | Python | Colour lists, a profile per rod | Not studied closely |
| [Filhao2019/Fisch-AFK-macro](https://github.com/Filhao2019/Fisch-AFK-macro) * | none | AutoHotkey 2 | Smart shake, takes the rod out again after failures | Not studied closely |
| [Derovkov/fisch-bot](https://github.com/Derovkov/fisch-bot) * | MIT | Python | Fixed reel area at 1920 wide | Not studied closely |

\* Only skimmed.

Also skimmed, or read only as documentation: [janleigh/yafm](https://github.com/janleigh/yafm), [Dimasbdev/Fisch-Flow-Macro](https://github.com/Dimasbdev/Fisch-Flow-Macro), [capplin/CapyFischMacro](https://github.com/capplin/CapyFischMacro), [mistermaker555555/FischMod](https://github.com/mistermaker555555/FischMod), [toshhiit/Reelwise](https://github.com/toshhiit/Reelwise), [HovDor/Scarlet-Hub](https://github.com/HovDor/Scarlet-Hub), [XxdMkbMark/AutoFisching](https://github.com/XxdMkbMark/AutoFisching), Arvin2A's CMMDT, [freew-w/Fisch-Macro](https://github.com/freew-w/Fisch-Macro).

**Read but not followed, because they read Roblox's memory:** termx3/OpenMacro-XTernal, KimShaga/Hikari-fisch-macro, fuyumura2ono/Stockfisch, Isaraiscool/lurebound-fisch-macro.

A GitHub search showed more than 230 matching projects. Many looked like fake "hacks" carrying malware and were skipped.

### Credits

Thanks to the authors above. The best shared ideas were reading shapes before colours (obfuscated-tm, benza505, Ichirkuy), braking in time and allowing for delay (aloosh-code, benza505), and the common fish colours (ScentofStars, Cweamy). 

**Rod abilities, perfect cast and rod reading** build on the owner's own FischMacro, which in turn uses [Fisch-Macros](https://github.com/JustAn0rdinaryPerson/Fisch-Macros) by JustAn0rdinaryPerson (MIT, Copyright (c) 2026 Parallax contributors). From there come the rod drawings, the measurements and rules of the rods' small games, the charge meter and the power bar. The Lullaby swing tracking, the exact timing of clicks and the learning from fish to fish are new.

The owner's macro also credits [Solar Fishing Lite](https://github.com/Catman2608/Solar-Fishing-Lite) by Catman2608, IRUS IDIOTPROOF by AsphaltCake (perfect cast idea), and FischDB (rod stats). Rod names are read with Source Sans Pro by Adobe (SIL Open Font License 1.1).

The full licence texts are in [LICENCES.txt](LICENCES.txt) and inside the program, under *Rules and risk*.

## Building it yourself

You need the .NET 10 SDK. No packages are used, and `nuget.config` stops the build from downloading any.

```powershell
dotnet publish src/Driftline.csproj -c Release -o dist
```

```powershell
dotnet run --project tests/Driftline.Tests.csproj -c Release
```

`src/Core` holds the reading, steering and fishing loop, `src/Core/Rods` the abilities, `src/Win` the screen capture and input, and `src/UI` the window.

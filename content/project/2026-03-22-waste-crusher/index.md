---

title: Waste Crusher
description: Puzzle game where you need to strategically fit waste in a landfill.
image: waste-crusher.png
frame: "#e8c51c" # homepage frame color
date: 2026-03-22
role: Team Lead, Puzzle Designer & Artist
teamSize: 5
award: Selected for Jampack
tech: [Godot, Aseprite]
play: https://redorange.itch.io/waste-crusher
highlights:
  - Led the team to finish in 72 hours for BGDJam 2026
  - Designed the puzzle mechanics and all 20 levels
  - Built a web level editor, and drew the UI and machines
---

{{< mp4 src="waste-crusher.mp4" >}}
Playable build (free): [https://redorange.itch.io/waste-crusher](https://redorange.itch.io/waste-crusher)

Also on Jampack: [https://jampack.org/games/waste-crusher/](https://jampack.org/games/waste-crusher/) (needs a subscription; same version as the free one on itch.io)

Waste Crusher is a puzzle game where the players work at waste management site and they need to strategically fit waste into a landfill. The game features a tile-based grid where players arrange variety of waste types (normal, metal, toxic, and magnets).

{{< gif-grid columns="4" >}}
{{< gif-card src="mechanics/normal.gif" name="Normal waste" color="#74b8dc" text="No special rules" alt="Normal waste being placed in the landfill" >}}
{{< gif-card src="mechanics/metal.gif" name="Metal waste" color="#c3c6d1" text="Can't be pressed or cut" alt="Metal waste resisting the hydraulic press" >}}
{{< gif-card src="mechanics/magnet.gif" name="Magnet waste" color="#ff7f7f" text="Can't be placed next to another magnet" alt="Magnet waste being placed in the landfill" >}}
{{< gif-card src="mechanics/toxic.gif" name="Toxic waste" color="#96d684" text="Can't be exposed on the surface" alt="Toxic waste being buried in the landfill" >}}
{{< /gif-grid >}}


Players are required to think outside the box by using machines (hydraulic press, cutter, and incinerator) to reshape the waste.

{{< gif-grid columns="3" >}}
{{< gif-card src="mechanics/press.gif" name="Hydraulic press" color="#86a5ff" text="Change the shape of trash" alt="A hydraulic press squashing trash" >}}
{{< gif-card src="mechanics/cutter.gif" name="Waste cutter" color="#ff7f7f" text="Slice oversized trash into manageable pieces" alt="A waste cutter slicing trash" >}}
{{< gif-card src="mechanics/incinerator.gif" name="Incinerator" color="#ff9a3d" text="Burn trash into ashes" alt="The incinerator burning trash" >}}
{{< /gif-grid >}}

## Team

**Artist**
- Fredo Melvern Tanzil (team leader)
- Muhammad Radhitya Utomo

**Programmer**
- Benedictus Lucky Win Ziraluo
- Muhammad Hilmy Abdul Aziz

**Audio Artist**
- Davin Edbert

Made in 72 hours (3 days) for submission to [BGDJam 2026](https://itch.io/jam/bgdjam-2026).
- Jam Theme: Under Pressure
- Interpretation: The game utilizes a hydraulic press mechanic, allowing players to apply pressure to waste blocks to change their form


## Other Things I Did
- made the itch.io thumbnail and game background
- designed itch io page
- recorded & edited the game trailer


## Thought Process

I wanted to make a puzzle game at the time. As soon as the gamejam theme is revealed ("under pressure"), I can't stop thinking about hydraulic press.

{{< gif-grid columns="3" >}}
{{< gif-card src="inspiration/bento-blocks.gif" name="Bento Blocks" color="#ff7f7f" text="Puzzle game" alt="Bento Blocks gameplay: rice blocks being cut and placed on a red square" >}}
{{< gif-card src="inspiration/dungeon-slime.gif" name="Dungeon Slime" color="#96d684" text="Puzzle game" alt="Dungeon Slime gameplay: a green slime sliding through a dungeon room" >}}
{{< gif-card src="inspiration/wall-e.gif" name="Wall-E" color="#ff9a3d" text="Film" alt="Wall-E standing on a wall of compacted trash cubes" >}}
{{< /gif-grid >}}

With inspiration from [Dungeon Slime](https://store.steampowered.com/app/1455230/Dungeon_Slime__Puzzles_Adventure), [Bento Blocks](https://store.steampowered.com/app/3311670/Bento_Blocks/), and [Wall-E](https://www.imdb.com/title/tt0910970/), I wrote the idea as soon as possible at a piece of paper:

{{< img src="waste-crusher-idea.jpg" width="400px" caption="Initial idea I wrote on piece of paper" >}}

After my idea accepted well by the team, I designed some levels using discussed puzzle mechanics:

{{< gallery-folder folder="levels/" src_prefix="/project/2026-03-22-waste-crusher/levels/" >}}


I also created simple game prototype using html & JavaScript equipped with level editor to make my job & probably others who continue this game easier.
{{< mp4 src="waste-crusher-level-editor.mp4" >}}
[Demo](https://bgdjam.netlify.app) | [Source Code](https://github.com/Frmeta/waste-crusher-level-editor)

Throughout the development, I also helped with the visual art:

{{< art-row >}}
{{< art src="gallery/waste-crusher-thumbnail.png" width="387px" caption="itch.io thumbnail" alt="Waste Crusher thumbnail with a hydraulic press crushing a block of trash" >}}
{{< art src="gallery/bg.png" width="477px" caption="Sunset background" >}}
{{< /art-row >}}
{{< art-row >}}
{{< art src="gallery/play.png" width="560px" caption="In the game" >}}
{{< art src="gallery/cutter.png" width="128px" caption="Waste cutter" >}}
{{< art src="gallery/press.png" width="128px" caption="Hydraulic press" >}}
{{< /art-row >}}
{{< art-row align="start" >}}
{{< art src="gallery/tutorial.png" width="298px" caption="Tutorial signs" >}}
{{< art-column width="370px" >}}
{{< art src="gallery/waste-crusher-game.png" width="100%" caption="Level select" >}}
{{< art src="gallery/X.png" width="100%" caption="Red cross tiles" alt="Landfill grid with three red cross tiles" >}}
{{< /art-column >}}
{{< art-column width="176px" >}}
{{< art src="gallery/burn.gif" width="96px" caption="Incinerator button" pixel="true" >}}
{{< art src="gallery/retry.gif" width="64px" caption="Retry button" pixel="true" >}}
{{< art src="gallery/inventory.png" width="100%" caption="Inventory panel" >}}
{{< /art-column >}}
{{< /art-row >}}

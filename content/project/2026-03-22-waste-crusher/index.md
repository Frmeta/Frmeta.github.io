---

title: Waste Crusher
description: Puzzle game where you need to strategically fit waste in a landfill.
image: waste-crusher.png
date: 2026-03-22
---

{{< mp4 src="waste-crusher.mp4" >}}
Playable build (free): [https://redorange.itch.io/waste-crusher](https://redorange.itch.io/waste-crusher)

Also on Jampack: [https://jampack.org/games/waste-crusher/](https://jampack.org/games/waste-crusher/) (needs a subscription; same version as the free one on itch.io)

Waste Crusher is a puzzle game where the players work at waste management site and they need to strategically fit waste into a landfill. The game features a tile-based grid where players arrange variety of waste types (normal, metal, toxic, and magnets).

{{< img src="waste-types.gif" >}}


Players are required to think outside the box by using machines (hydraulic press, cutter, and incenerator) to reshape the waste.

{{< img src="machine-types.gif" >}}

## Team
Team size: 5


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


Tech Stack:
- Aseprite
- Godot


## My Contributions
- designed the puzzle mechanics & the entire 20 levels
- made art for itch.io thumbnail, game background, hydraulic press, cutter, incinerator, and all UI
- designed itch io page
- recorded & edited the game trailer



## Thought Process

I wanted to make a puzzle game at the time. As soon as the gamejam theme is revealed ("under pressure"), I can't stop thinking about hydraulic press.

{{< img src="inspiration.gif" >}}

With inspiration from [Dungeon Slime](https://store.steampowered.com/app/1455230/Dungeon_Slime__Puzzles_Adventure), [Bento Blocks](https://store.steampowered.com/app/3311670/Bento_Blocks/), and [Wall-E](https://www.imdb.com/title/tt0910970/), I wrote the idea as soon as possible at a piece of paper:

{{< img src="waste-crusher-idea.jpg" width="400px" caption="Initial idea I wrote on piece of paper" >}}

After my idea accepted well by the team, I designed some levels using discussed puzzle mechanics:

{{< gallery-folder folder="levels/" src_prefix="/project/2026-03-22-waste-crusher/levels/" >}}


I also created simple game prototype using html & JavaScript equipped with level editor to make my job & probably others who continue this game easier.
{{< mp4 src="waste-crusher-level-editor.mp4" >}}
[Demo](https://bgdjam.netlify.app) | [Source Code](https://github.com/Frmeta/waste-crusher-level-editor)

Throughout the development, I also helped with the visual art:
{{< gallery-folder folder="gallery/" src_prefix="/project/2026-03-22-waste-crusher/gallery/" image_class="pixel-art" >}}
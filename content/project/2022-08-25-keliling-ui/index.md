---

title: Keliling UI
description: 2D side-scrolling arcade game
image: keliling-ui.png
date: 2022-08-25
role: Solo Developer
teamSize: 1
tech: [Unity, Aseprite]
play: https://redorange.itch.io/keliling-ui
highlights:
  - Designed two-way combat, where players stomp enemies from above or headbutt them from below
  - Programmed random obstacle and coin spawning, with touch and keyboard controls
---

{{< mp4 src="keliling-ui.mp4" >}}
Playable build: [https://redorange.itch.io/keliling-ui](https://redorange.itch.io/keliling-ui)

Keliling UI is a mobile-friendly 2D pixel art arcade game. It reimagines the iconic Universitas Indonesia landscape through a retro lens, challenging players to navigate a randomized obstacle course using a versatile "stomp" combat system.

## How I Made It
Game Design

Designed a dual-directional combat system where players can defeat enemies by jumping on them from above or "headbutting" flying enemies from below.

Implemented a health system (with 3 health) to move away from "one-hit-kill" mechanics, allowing for a more forgiving yet engaging experience.

converting real-world UI landscape photos into cohesive pixel art assets to maintain a consistent 8-bit aesthetic.

Game Programming

developed a cross-platform input handler supporting Spacebar/Mouse for PC and touch-input for mobile, featuring variable jump height logic based on input duration.

Scripted a procedural generation system that instantiates obstacle and coin prefabs at random intervals, ensuring a unique layout for every session.

Built a foundational coin collection system with real-time HUD updates.



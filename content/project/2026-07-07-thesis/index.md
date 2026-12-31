---
title: Learned Motion Matching
description: My undergraduate thesis, a 3D character controller that replaces a large animation database with small neural networks.
image: thesis.jpg
frame: "#7fcf7a" # homepage frame color
date: 2026-07-07
role: Programmer & Co-author
teamSize: 2
tech: [PyTorch, C++, Raylib, Blender] # shown on the project list
techGroups: # shown on this page instead of tech
  - name: Data pre-processing & ML
    tech: [Python, Jupyter, PyTorch, NumPy, Matplotlib, SciPy, scikit-learn]
  - name: Graphics & UI
    tech: [C++, Raylib, raygui, raymath]
  - name: Other tools
    tech: [Blender, FFmpeg]
source: https://github.com/Frmeta/learned-motion-matching
highlights:
  - Added uneven terrain, jump, cartwheel and crouch in C++
  - Cut animation memory by 91% on the larger database
  - Tested accuracy, memory and speed, and ran a user study
---

{{< mp4 src="demo.mp4" >}}

Full title: *Adaptive Multi-Action Synthesis of 3D Character Animation using Learned Motion Matching*

Undergraduate thesis at Universitas Indonesia, 2026.

## The Problem

Motion Matching is an industry standard for realistic, responsive character movement. While the game runs, it keeps searching a database of motion capture for the pose that best fits what the player is doing.

The cost is memory: the whole database has to stay loaded, and it grows with every animation added.

Learned Motion Matching replaces that database with three neural networks:
- **Projector:** finds the best matching motion
- **Stepper:** moves the motion forward to the next frame
- **Decompressor:** rebuilds the full body pose

## Results

| | Motion Matching | Learned Motion Matching |
|---|---:|---:|
| Memory, small database | 50.2 MB | 18.8 MB |
| Memory, large database | 212.6 MB | 18.8 MB |
| CPU time in our test, large database | 4.0 s | 6.2 s |

Memory stays the same however much animation is added. The trade-off is speed: the networks were slower in our test, which ran only on a CPU.

We also tried giving the networks extra history from previous frames. We expected it to help, but it made the animation less accurate and less natural.

## Multiple Actions

57 people rated how natural each clip looked, from 1 to 5. In each video, Motion Matching is on the left and Learned Motion Matching is on the right.

{{< gif-grid columns="3" >}}
{{< gif-card src="cartwheel.mp4" name="Cartwheel" color="#96d684" text="3.91 and 3.82. Almost the same." alt="Two characters doing a cartwheel, one with each method" >}}
{{< gif-card src="jump.mp4" name="Jump" color="#74b8dc" text="4.25 and 3.28. The learned version looks less natural in the air." alt="Two characters jumping, one with each method" >}}
{{< gif-card src="crouch.mp4" name="Crouch" color="#ff9a3d" text="2.65 and 2.14. Hard for both, partly because there was little crouching data." alt="Two characters crouching, one with each method" >}}
{{< /gif-grid >}}

## Team

**Fredo Melvern Tanzil**
- Motion Matching and Learned Motion Matching, uneven terrain and multiple actions
- accuracy, memory and speed analysis, and the experiment with previous frames
- ran the user study and coordinated the team's progress

**Sefriano Edsel Jieftara Djie**
- motion retargeting from the HumanML3D dataset to the LAFAN1 skeleton, and its analysis

**Supervisors**
- Adila Alfa Krisnadhi, S.Kom., M.Sc., Ph.D.
- Ikhsanul Habibie, S.Kom., M.Sc., Ph.D

## Credits

The code is built on Daniel Holden's open-source [Motion Matching](https://github.com/orangeduck/Motion-Matching) project, and the main animation data is Ubisoft's [LAFAN1 dataset](https://github.com/ubisoft/ubisoft-laforge-animation-dataset).

# Bouncy Ball (Flappy Bird on DE0-CV)

FPGA implementation of a Flappy-Bird-style game on the Intel DE0-CV using VHDL. The design includes VGA graphics, difficulty modes, pipe obstacle generation, collision detection, and modular rendering logic. The project was done as part of a 300 level Digital Design course. It was supposed to be completed in a group of three, however due to unforseen circumstances was done in a group of two. The project unpolished due to tight time constraints as a result of a lack of manpower.

This repository contains all VHDL modules, ROM files, and Quartus project assets needed to build and run the game.

## Features
- Title screen with adjustable difficulty
    - Training (6 lives)
    - Easy (6 lives)
    - Hard (3 lives)
    - Extreme (1 life)
- Player-controlled bouncing ball with gravity, velocity and mouse click jumping via PS/2 mouse
- Two psuedo-randomised moving pipes
- Difficulty- and score-based pipe speed scaling
- On-screen HUD: lives, score, current mode
- Collision detection
- VGA output at full-screen resolution
- Modular rendering pipeline with prioritised layers

## Project Structure
- `*.vhd` are VHDL source files
- `*.bdf` and `*.bsf` are block diagram and symbol files
- `*.mif` are ROM files
- `db/` files are Quartus intermediate build files
- `.qsys_edit/` files are auto-generated Quartus files

**Relevant files include:**
- `bouncy.ball.vhd` -- player physics and ball rendering
- `pipe.vhd` -- pipe behaviour and height selection
- `speed_calc.vhd` -- score based speed logic
- `speed_mod.vhd` -- difficulty speed adjustments
- `char_rom.vhd` -- character renderer
- `welcome_text.vhd` -- title screen text
- `game_text.vhd` -- HUD
- `collision_detection.vhd` -- ball/pipe collision detection
- `Vga_sync.vhd` -- VGA timing generator

## Requirements

- Quartus Prime (Lite)
- DE0-CV FPGA board
- VGA monitor
- PS/2 mouse

Open and compile the project in Quartus and program the DE0-CV via USB blaster. Connect the VGA screen and PS/2 mouse and use the switches on the FGPA to set difficulty and use the button to start and jump.

## Notes

You can read up on the report for more detail on how the design of each module connects together. Additionally, a WIP demonstration of the gameplay loop is provided as `wip-demo.mov`. The gameplay is same as the final although the colours drawn on the VGA are different to the final design.
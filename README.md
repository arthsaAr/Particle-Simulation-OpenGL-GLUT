# Particle Simulation - OpenGL/GLUT

**Tech Stack:** C++, OpenGL, GLUT

## About
This project is a real-time particle simulation demonstrating motion under forces like gravity and how the center of Black Hole attracts the particles. Particles are spawned from the user's mouse click and drag motion(Similar to drawing something on screen). The simulation includes fading, orbital motion near the center, functionality to clear the screen and multiple time step modes demonstrating different behaviours.

This project showcases understanding of:
- Particle system design
- Real-time animation
- Force accumulation and physics updates
- OpenGL rendering techniques

## Features
- Particle Spawning: **Left-click** to draw particles at the cursor position and drag as your wish.
- Gravity: Particles are continuously accelerated downward.
- Black Hole Attraction: Particles are pulled toward the screen center with increasing force as they get closer.
- Smooth Fading: Particles gradually lose alpha transparency and disappear.
- Dynamic Particle Size: Particles shrink slightly as they age.
- Two Time Step Modes: Press respective simulation key with upper or lower case to toggle between normal and slower update speeds.
- Clear Screen: Press **o** to instantly delete all particles.
- Console Debug Output: Displays the status of the simulator, and which simulation/mode is currently ON.
- Simulation Stop Control: Press **s** to pause particle generation while keeping existing particles animating.

## Controls

| Key / Action        | Description                                        |
|---------------------|----------------------------------------------------|
| **Left Mouse Click & Drag** | Spawn new particles at the mouse cursor position   |
| **s** or **S**                | Stop spawning new particles (simulation continues) |
| **o** or **O**                | Clear all particles from the screen                |
| **g**               | Enable Gravity simulation with small time step     |
| **G**               | Enable Gravity simulation with large time step     |
| **b**               | Enable Black-Hole simulation with small time step     |
| **B**               | Enable Black-Hole simulation with large time step     |

## Installation / How to Run
### Requirements
Make sure you have the following installed:
- C++ Compiler (g++)
- OpenGL Libraries
- GLUT (or FreeGLUT)
- GLU

### On Ubuntu / Linux
Install required libraries:
```bash
sudo apt-get update
sudo apt-get install freeglut3-dev mesa-utils mesa-common-dev
```

Compile the program:
```bash
g++ ParticleSimulator.cpp -o Particle -lGL -lGLU -lglut
```

Run the simulation:
```bash
./Particle
```

### On Windows
- Install FreeGLUT and configure include & lib directories (requires change in environment Variables)

Link the following libraries:
- opengl32.lib
- glu32.lib
- freeglut.lib

* Compile and run through your IDE or command line.
* Alternative way is to install Microsoft Visual Studio and run the .cpp by importing into it.

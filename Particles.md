# Particles and Particle Emitter
## Introduction
Particle Engines are facinating. It is a quite simply concept which enourmous potential and power. It enables you to simulated fluids and gases, can break solid objects apart or create realistic views of an explosion. The posibilities are endless and todays computer graphics cannot work without them.

This is reason enough to experiment with particle emitters on the CMM2.

## How it works
A particle engine consists out of two components: The Emitter and the Particle.

The **Particle** is the basic element. It has certain properties like a position, a life time, a color and maybe more. It will be moved over the screen according to movement rules and may change its visual depending on the life time or other properties. The particle will be removed from screen, when its life time expires.

The **Emitter** is responsible to create particles, move them and destroy them at the end of their life time. To do this, the emitter keeps track of all its particles in a list which is worked though and upodated on a regular basis.

### A Simple Example: Starfield.
The Particle is just a pixel with X and Y property for position, dX and dY property for movement and live for life time.

The Emitter creates a new particle at it's position and adds it to the list. Next round it updates the position of each particle by X=X+dX and Y=Y+dY and draws the pixel on the screen as long as life > 0.

As soon as a particle reaches its end of life a new particle is created to replace it.

The result is a starfield effect where pixel are moving from a center to the screen edges while the pixel size scaled with the age of the particle.

<img width="320" alt="Starfield animation" src="https://upload.wikimedia.org/wikipedia/commons/e/e4/StarfieldSimulation.gif?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=original" />

Creating such a particle engine in modern programming languages with objects and dynamic memory management is easy. It is a little more challenging to implement it in Basic, where you don't have this comfort.

## Objective
I started with a simple starfield simulation as described above but the effects just build with pixels is rather limited. I wanted more.
  1. Use an image as particle with a reasonable number of shapes
  2. Run fast
  3. More than one emitter possible
  4. Unlimited number of particles (yes, I know .. performance is limited)

The result is the GEM bobemitter.inc and his siblings. But before we come to it, let's talk about the CMM2 and MMBasic.

## CMM2 and Particle Emitter


## GEM BOBEmitter

<img width="640" height="400" alt="StarfieldEffect" src="https://github.com/user-attachments/assets/ef80c090-2f1b-4929-8130-1cdaa3f8e601" />

<img width="640" height="400" alt="SmokeEffect2_animated" src="https://github.com/user-attachments/assets/fa4ba3ab-46a0-436e-8110-821b8bc90fe3" />

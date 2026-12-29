# SONA · Acoustic assembly in water

**[Open the interactive 3D experiment ↗](https://antropos17.github.io/SONA/)** &nbsp; · &nbsp; [Save the offline viewer](https://github.com/antropos17/SONA/raw/refs/heads/main/docs/index.html) &nbsp; · &nbsp; [Results](#results)

Can one ultrasound field guide 48 individual spheres into a three-dimensional shape? Explore two simulated runs from the same starting positions. Only the particle material changes between them.

[![Simulated assembly of 48 polystyrene particles in water, viewed from the front and from a moving camera](figures/orbit.gif)](https://antropos17.github.io/SONA/)

*The rings mark targets. The dots represent separate 80 µm particles, enlarged for visibility. The camera on the right begins to orbit after five seconds.*

## Try it

| In the [interactive viewer](https://antropos17.github.io/SONA/) | What to look for |
|:--|:--|
| Drag either chamber at 5 seconds | The back of the skull separates from the face in projection. Both cameras move together. |
| Set the time to 4.60 seconds and the step to 0.5 ms | Switch from 100 to 2 µm. The same formation can pass one test and fail the other. |
| Change the integration step | Compare when all 48 particles first settle within tolerance for the rest of the run. |

## Results

A particle counts as held only when it stays within 100 µm of its assigned landmark at **every sample from 8 to 10 seconds**. The score includes depth, so a front view alone cannot tell you whether a particle reached its target.

| Particle model | Density | Held at 8–10 s | All held from · 1 ms step | All held from · 0.5 ms step |
|:--|--:|--:|--:|--:|
| Polystyrene | 1,050 kg/m³ | **48 / 48** | 4.018 s | 4.0655 s |
| Denser reference | 1,498 kg/m³ | **0 / 48** | Never | Never |

![The same launch at zero, one and a half, three and five seconds](figures/assembly.png)

The initial positions, target assignments and drive budget were held fixed. The material change affects both settling speed and acoustic response. We cannot attribute the difference to density alone.

![Assigned particle count and maximum three-dimensional error over time, with the scoring interval shaded](figures/error.png)

*The shaded interval is the final hold. The right-hand plot uses a logarithmic scale. Small residual errors describe numerical convergence under exact observation.*

## What this demonstration establishes

The model produced a recognizable three-dimensional arrangement in one starting cloud. Both integration steps used that same cloud. The spheres remained separate and under active control. The experiment does not establish repeatability across random starts, physical accuracy, power consumption or real-time operation.

A separate 12-particle study illustrates why feedback matters. Among the first 72 matched trials, the complete motion sequence passed 72 times with exact observations and zero times with simulated noise and a 20 ms delay. That result covers a different task with strict direction and geometry tests. It does not measure the success rate of the 48-particle formation.

**Simulation only.** The [viewer](https://antropos17.github.io/SONA/) replays sampled positions at 20 ms intervals. Display coordinates are rounded to 10 µm. Scores use the original positions before rounding. The offline HTML works without a network connection.

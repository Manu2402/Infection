# Infection

*A tiny virus spreads through a bouncing crowd: a small simulation built to prove I understood FSMs and physics.*

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat)
![OpenTK](https://img.shields.io/badge/OpenTK-3.2-black?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)

![Infection simulation running: balls transitioning from green to yellow to red as the virus spreads](https://github.com/user-attachments/assets/ee067130-b892-4f34-bf1a-4c3d01983264)

## 🔎 overview/

Infection is a small 2D simulation. 50 balls bounce around a window, one of them starts infected, and the infection spreads through the crowd by proximity and time: green is healthy, yellow is at risk, red is infected.

- **Why:** It's a first-year exam project for the "Video Game Programming" course at AIV (Accademia Italiana dei Videogiochi), built solo in about a week.
- **Engineering focus:** The simulation was a way to show that I could implement two of the year's core topics from scratch:
  - **Finite State Machines** driving each ball's infection status
  - **2D physics** (circle-circle collision detection and resolution, Newtonian-style motion)
- **What I learned:**
  - How to structure a per-entity FSM that is easy to extend: adding a state takes one class and one line.
  - "Physically correct" and "looks convincing" are different bars, and for a one-week exam the second is the right target.
  - Why brute-force collision checks are fine at 50 entities and a trap at 500.
- **Status:** Complete, with a frozen scope: it does exactly what the exam required.

## 🕹️ functional/

### Quick start

1. Clone the repo and open `Infection.sln` in Visual Studio.
2. Restore the NuGet packages (`Aiv.Fast2D 1.0.4` and `OpenTK 3.2`, both listed in `packages.config`).
3. Build and run (`net48` target). A `1280x720` window opens with V-Sync on.

There is no published demo or standalone executable, only the Visual Studio project.

### Usage

There is no player input: you sit back and watch. Each frame, the loop updates the balls, resolves physics and draws.

**Behavior at runtime:**

- 50 balls spawn at random positions, each with a random speed (100–200 px/s) and mass (0.8–1.2).
- One ball starts **infected** (red).
- Any healthy ball that enters an infected ball's vision radius turns **at risk** (yellow).
- If it's still near an infected ball after ~0.8s, it becomes **infected**. Otherwise it goes back to healthy.

### Configuration

There is no runtime config. Ball count (50), vision radius (64px), risk timer (0.8s) and speed range (100–200 px/s) are compile-time constants that I tuned by feel during development.

### Tech stack

C# / .NET Framework 4.8, with [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D) (a 2D rendering wrapper) on top of OpenTK 3.2 (OpenGL bindings).

## ⚙️ technical/

### Architecture

The loop in [`Program.cs`](Infection/Program.cs) is thin: it spawns the balls, then each frame it updates them, checks physics and draws. Everything else is delegated to static managers:

- **`BallMgr`** owns the `Ball[]` array and drives per-frame update and draw.
- **`PhysicsMgr`** owns a separate `List<Rigidbody>` and only cares about collisions. It knows nothing about infection states.
- **`Ball`** ties together a `StateMachine` (infection logic), a `Rigidbody` (movement and collision) and a `Sprite` (rendering) for a single entity.

Because `PhysicsMgr` and `BallMgr` are decoupled, the collision system has no idea what a "ball" *means*. It resolves circles bumping into circles, and only the FSM layer cares about red, yellow and green.

### Key algorithms & data structures

**FSM**

Three states (`NotInfected`, `AtRisk`, `Infected`) live in a `Dictionary<States, State>` inside `StateMachine`, with `GoTo()` handling the `OnExit`/`OnEnter` transitions. The interesting logic sits in `Update()`:

- `InfectedState` scans every other ball each frame and pushes into `AtRisk` anyone inside `VisionRadius` who isn't already infected or at risk.
- `AtRiskState` runs a countdown timer. When it hits zero, it checks again for nearby infected balls: if there is one, the ball becomes infected, otherwise it recovers to `NotInfected`.

The very first ball is hardcoded as patient zero through a static `firstInfected` flag on `Ball`.

**Physics**

Collision detection is brute-force and pairwise. `PhysicsMgr.CheckCollision()` runs an O(n²) nested loop over every rigidbody pair, comparing squared distance (`LengthSquared`) with the summed radius to skip the square root. Colliders use a small double-dispatch (`Collides(Collider other)` → `other.Collides(this)`), so new collider shapes could be added later without touching `PhysicsMgr`. That's overkill for a project with only circles, but I wanted to practice the pattern.

Collision *response* is a simplified approximation that aims to look right and doesn't model true impulse physics:

- The two balls swap their `maxSpeed` values, a "momentum trade" that stands in for a proper momentum calculation.
- Velocity on the dominant collision axis (X or Y, whichever separation is larger) is flipped if the two balls are moving toward each other on that axis.
- Overlap is resolved by pushing both balls apart along the collision angle, in proportion to how much their circles overlap.

### Design decisions

**Brute force vs. spatial partitioning**

- **Problem:** The collision checks and the per-ball infection vision checks are both O(n²): every ball looks at every other ball, every frame.
- **Options:** The "correct" answer would have been a uniform grid that buckets the balls spatially, so each one only checks its neighbors.
- **Choice:** I skipped the grid. At 50 balls the O(n²) cost is invisible, and building one within a one-week exam would have taken time away from the FSM and physics work being graded.
- **Cost:** I made this trade-off knowingly, and it's the first thing that would have to change if the simulation grew past a few hundred entities.

## License & credits

Released under the [MIT License](LICENSE).

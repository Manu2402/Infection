# Infection

*A tiny virus spreads through a bouncing crowd — built to prove I understood FSMs and physics, not just describe them.*

![C#](https://img.shields.io/badge/C%23-239120?style=flat&logo=csharp&logoColor=white)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.8-512BD4?style=flat)
![OpenTK](https://img.shields.io/badge/OpenTK-3.2-black?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat)

![Infection simulation running — balls transitioning from green to yellow to red as the virus spreads](https://github.com/user-attachments/assets/ee067130-b892-4f34-bf1a-4c3d01983264)

## 🔎 overview/

Infection is a small 2D simulation: 50 balls bounce around a window, one of them starts infected, and proximity + time spreads the infection through the crowd — green (healthy), yellow (at risk), red (infected).

- **Why:** It's an exam project from the first year of the "Video Game Programming" course at AIV (Accademia Italiana dei Videogiochi), built solo in about a week.
- **Engineering focus:** The point wasn't the simulation itself — it was proving I could implement, from scratch, two of the year's core topics:
  - **Finite State Machines** driving each ball's infection status
  - **2D physics** (circle-circle collision detection and resolution, Newtonian-style motion)
- **What I learned:**
  - How to structure a per-entity FSM that's easy to extend (adding a state = one class + one line)
  - That "physically correct" and "looks convincing" are different bars, and for a one-week exam the second one is the right target
  - Why brute-force collision checks are fine at 50 entities and a trap at 500
- **Status:** complete, scope-frozen — it does exactly what the exam required, no more.

## 🕹️ functional/

### Quick start

1. Clone the repo and open `Infection.sln` in Visual Studio.
2. Restore NuGet packages (`Aiv.Fast2D 1.0.4`, `OpenTK 3.2` — both listed in `packages.config`).
3. Build and run (`net48` target). A `1280x720` window opens with V-Sync on.

**Demo/build:** none published — Visual Studio project only, no standalone executable.

### Usage

**Interaction:** none — this is a pure "sit back and watch" simulation. There's no player input; the loop only updates the balls, resolves physics, and draws every frame.

**Behavior at runtime:**

- 50 balls spawn at random positions, each with a random speed (100–200 px/s) and mass (0.8–1.2).
- One ball starts **infected** (red).
- Any healthy ball that gets within an infected ball's vision radius turns **at risk** (yellow).
- If it's still near an infected ball after ~0.8s, it becomes **infected**. Otherwise it reverts to healthy.

### Configuration

No runtime config — these are compile-time constants tuned by feel during development: ball count (50), vision radius (64px), risk timer (0.8s), speed range (100–200 px/s).

### Tech stack

C# / .NET Framework 4.8, [Aiv.Fast2D](https://www.nuget.org/packages/Aiv.Fast2D) (2D rendering wrapper) on top of OpenTK 3.2 (OpenGL bindings).

## ⚙️ technical/

### Architecture

The loop in [`Program.cs`](Infection/Program.cs) is deliberately thin — spawn, then each frame: update balls, check physics, draw. Everything else is delegated to static managers:

- **`BallMgr`** owns the `Ball[]` array and drives per-frame update/draw.
- **`PhysicsMgr`** owns a separate `List<Rigidbody>` and only cares about collisions — it doesn't know about infection states at all.
- **`Ball`** ties together a `StateMachine` (infection logic), a `Rigidbody` (movement/collision), and a `Sprite` (rendering) for a single entity.

Keeping `PhysicsMgr` and `BallMgr` decoupled meant the collision system had zero knowledge of what a "ball" *means* — it just resolves circles bumping into circles. The FSM layer is the only place that cares about red/yellow/green.

### Key algorithms & data structures

**FSM**

Three states (`NotInfected`, `AtRisk`, `Infected`) live in a `Dictionary<States, State>` inside `StateMachine`, with `GoTo()` handling `OnExit`/`OnEnter` transitions. The interesting logic sits in `Update()`:

- `InfectedState` scans every other ball each frame; anyone inside `VisionRadius` and not already infected/at-risk gets pushed into `AtRisk`.
- `AtRiskState` runs a countdown timer; when it hits zero it re-checks for nearby infected balls — infected wins, otherwise the ball recovers back to `NotInfected`.

The very first ball is hardcoded as patient zero via a static `firstInfected` flag on `Ball`.

**Physics**

Collision detection is brute-force pairwise: `PhysicsMgr.CheckCollision()` runs an O(n²) nested loop over every rigidbody pair, using squared distance (`LengthSquared`) against summed radius to skip the square root. Colliders use a small double-dispatch (`Collides(Collider other)` → `other.Collides(this)`) so new collider shapes could be added later without touching `PhysicsMgr` — overkill for a project with only circles, but it was a deliberate exercise in the pattern.

Collision *response* is a simplified, visually-driven approximation rather than true impulse physics:
- The two balls swap `maxSpeed` values (a "momentum trade" rather than an actual momentum calculation).
- Velocity on the dominant collision axis (X or Y, whichever separation is larger) gets flipped if the two balls are moving toward each other on that axis.
- Positional overlap is resolved by pushing both balls apart along the collision angle, proportional to how much their circles overlap.

### Design decisions

**Brute force vs. spatial partitioning**

- **Problem:** Both the collision checks and the per-ball infection vision checks are O(n²) — every ball looks at every other ball, every frame.
- **Options:** The "correct" answer would have been a uniform grid to bucket balls spatially and only check neighbors.
- **Choice:** I deliberately skipped it: at 50 balls the O(n²) cost is invisible, and building a grid inside a one-week exam scope would have traded implementation time away from the FSM/physics work the exam was actually grading.
- **Cost:** It's a conscious trade-off, not an oversight — but it's the first thing that would need to change if this ever grew past a few hundred entities.

## License & credits

Released under the [MIT License](LICENSE).

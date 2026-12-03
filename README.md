# PMADS — Projectile Motion and Drag Simulator

A browser-based physics platform for high school and introductory college physics. Models projectile motion under quadratic aerodynamic drag, with 12 user-controlled variables, iterative variable inference, and a three-point energy analysis. Free, no sign-up, open source. Live at **[pmad-sim.org](https://pmad-sim.org)**.

Listed on [MERLOT](https://www.merlot.org/merlot/viewMaterial.htm?id=824240274) and [EdTechIndex](https://edtechindex.org/product/ultid/P469-6432-BA74-FB9A-AC/).

---

## How it works

The simulation integrates forces numerically at **1000 Hz**. At each 1 ms timestep, the drag force is recalculated from instantaneous velocity:

```
Fd = ½ρCdAv²
```

Because drag is velocity-dependent and nonlinear, it cannot be resolved analytically — high-frequency numerical integration is required for accuracy.

---

## Features

**Simulation**
- 4 launch parameters: initial velocity, height, launch angle, ambient gravity
- 14 aerodynamic drag presets (baseball, arrow, shuttlecock, etc.) with manual override
- 7 fluid density presets (air, vacuum, water, oil, etc.) with manual override
- Outputs: distance, peak height, time of flight, final velocity, impact angle
- Trajectory graph (matplotlib, base64-encoded PNG)
- Three-point energy analysis (initial, peak, final) with energy-time graph

**Variable Inference**
- Toggle any one of the 4 launch parameters as unknown
- Provide a known dependent variable (distance, peak height, time, or final velocity)
- Bisection-based iterative solver converges to 0.1% relative uncertainty
- Outputs inferred parameter value + convergence uncertainty

**Game**
- Randomly generates a challenge: 3 of 4 launch parameters locked, one hidden
- Target zone shown on trajectory graph (±2% band)
- Player adjusts the hidden variable to land within the target
- Weighted random preset selection across drag and density presets

---

## Stack

| Layer | Technology |
|---|---|
| Server | Python / Flask |
| Physics engine | Python (NumPy-free, pure integration loop) |
| Graphs | Matplotlib → base64 PNG |
| Frontend | Vanilla JS, HTML, CSS |
| Fonts | IBM Plex Sans / IBM Plex Mono |
| Deployment | Railway (Docker-less, Procfile) |

---

## Structure

```
server.py                  Flask server, routes /simulate /game_setup /game_run
requirements.txt
backend/
    simulation.py          1000 Hz force integration loop
    solver.py              Bisection iterative solver
    energyanalysis.py      Three-point KE/GPE/total energy analysis
    trajectorygraphing.py  Matplotlib graph export
    main.py                Simulation request handler
    game.py                Challenge generation and evaluation
frontend/
    sim.html               Simulator UI
    game.html              Game UI
    index.html             Home
    gameindex.html         Game landing page
    learn.html             Physics theory (MathJax)
    features.html          Feature overview
    results.html           Results explainer
    nav.css / stylesim.css / stylegame.css / ...
    images/
```

---

## Physics

Drag magnitude depends on total speed, then is decomposed into components:

```
v  = √(vx² + vy²)
Fd = ½ρCdAv²

Fy = -(mg + Fd·(vy/v))     ay = Fy / m
Fx = -(Fd·(vx/v))          ax = Fx / m
```

Mass no longer cancels once drag is introduced. Acceleration is recalculated at every timestep from instantaneous velocity, making the system non-analytically solvable and requiring numerical integration.

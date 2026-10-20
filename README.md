# PMADS - Projectile Motion and Drag Simulation

The PMAD Simulation (PMADS) is a browser-based physics platform built to compliment existing curriculums in projectile motion (2d kinematics) and drag force. As it stands, the PMAD Simulation is entirely free, requiring no sign-up or log-in, and is entirely open-source. The platform itself can be found at pmad-sim.org.

## Functions

**Simulation** Four launch parameters (initial velocity, height, launch angle, and ambient gravity) can be controlled to set a custom trajectory. The engine integrates forces at 1000 Hz and outputs trajectory data, as well as a three-point energy analysis.

**Game** A challenge is randomly generated with three parameters locked and one hidden. A target zone is shown on the graph. The variable slider can be adjusted to aim change trajectory towards the target. Once the trajectory reaches the target zone within ±2%, the challenge is completed.

**Variable Inference Feature (BETA)** The new variable inference feature is available by toggling the variable inference field near the bottom of the simulator. Toggling the slider allows a new feature: one initial parameter (independent variable) can be inferred through the other three, as well as a user-selected resultant variable (distance, peak height, time, final velocity). Alongside the final result, given in the parameters tab of the result, the simulator outputs an uncertainty value, measuring the distance in the given and predicted dependent variable. In an unlikely scenario (such as a sudden decrease in velocity for a projectile with a low drag coefficient), the function will likely output the nearest physically possible situation, followed by a high uncertainty value.

Alongside the other features, the PMAD Simulation offers academically relevant theory and explanations to how physical forces interact with kinematic properties, especially in two dimensions. PMADS features a theory page, a page explaining the variables inputted and outputted by the simulator, and a page expanding on the features of the simulator and platform, similar to the content of this README.

## Structure

server.py
requirements.txt
backend/
    simulation.py: Force integration
    solver.py: Iterative solver
    energyanalysis.py: Energy analysis
    trajectorygraphing.py: Trajectory graph creation and export
    main.py: Simulation request handler
    game.py: Challenge generation and regeneration
frontend/
    sim.html: Simulation interface
    game.html: Game interface
    index.html: Home
    gameindex.html: Game home page
    learn.html: Physics theory
    features.html: Feature list
    nav.css / stylesim.css / stylegame.css / ...: Various design files
    images/: Images within website

## Physics

Drag force at each 1 ms timestep:

Fd = 1/2 p A Cd v^2

Velocity at each 1 ms timestep:

v1=v0+a(t1-t0)

Because drag force is dependent on instantaneous velocity, it must be calculated at a frequent rate to accurately model projectile motion.

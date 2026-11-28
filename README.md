# rocket-sim

A 3-degree-of-freedom trajectory simulator for a single-stage rocket, from ignition on the pad to apogee, and an airbrake controller that brings the apogee down to a target. Written in Python for the ICLR Flight Dynamics fresher project. The briefs are `fresher_task.pdf` (Part 1, the simulator) and `fresher_task_part2.pdf` (Part 2, the controller).

## Results

- With the airbrakes closed, the rocket reaches 3273 m (Euler integration, dt = 0.01 s).
- With the controller, it reaches 2749.1 m against a 2750 m target.
- On rockets whose dry mass differs from what the flight computer assumes, it lands within 6 m of the target for dry masses from 70% to 110% of nominal.

## How it works

The code keeps two sides apart. The truth model knows the real rocket. The flight computer only knows the nominal rocket from `data/` and reads time, position and velocity.

- The truth model integrates the equations of motion at 100 Hz: thrust, Mach-dependent drag from the Cd table, the ISA atmosphere and gravity, with the rocket held on its launch rail until it leaves it. After burnout it adds the airbrake drag.
- The flight computer runs at 50 Hz. It predicts the apogee with a closed-form formula (vertical coast with quadratic drag), compares it with the target, and sends a flap command from a PI controller with anti-windup. It keeps its own estimate of where the flaps are by applying the actuator's rate limit to its own commands.
- The actuator keeps the flaps shut until 5.5 s, then moves them towards the command at no more than 2.0 per second.

## Files

| File | Contents |
| --- | --- |
| `rocket.py` | Loads `params.yaml` and the two CSVs; thrust, Cd and mass flow as functions |
| `atmosphere.py` | ISA troposphere: pressure, temperature, density and speed of sound |
| `aero.py` | Body drag force |
| `dynamics.py` | Equations of motion on the rail and in free flight, with the airbrake drag |
| `integrate.py` | Euler step |
| `flight_computer.py` | Apogee predictor, PI controller with anti-windup, flap estimate |
| `main.py` | The flight loop: truth model, flight computer and actuator; prints the apogee |
| `animate.py` | Animated side view of the flight |
| `data/` | `params.yaml`, `thrust_curve.csv`, `cd_mach.csv` |

## Run

```
pip install numpy matplotlib pyyaml
python main.py
python animate.py
```

## Assumptions

- Point mass with no attitude, flying in still air.
- ISA troposphere, which covers the whole flight since it stays below 11 km.
- Constant exhaust speed, and Cd held flat above Mach 2.
- The apogee predictor treats the coast as vertical, with density and Cd frozen at the current state.

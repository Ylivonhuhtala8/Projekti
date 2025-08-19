# Vehicle Dynamics Lab

Engineering tools for ride frequency, damper sizing, roll balance, and a clean single‑track step‑steer simulation.
No ML/AI dependencies. Pure numerics and clear documentation.

## Structure
```
/tools
  ride_damping_calc.py         # ride frequency, wheel rate, damping, roll stiffness, roll distribution
/simulations
  single_track_stepsteer.py    # linear single‑track (bicycle) model for step‑steer analysis
/examples
  example_car.yaml             # sample parameters
/docs
  (add test reports & figures here)
requirements.txt
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt

# Calculator with YAML inputs
python tools/ride_damping_calc.py --cfg examples/example_car.yaml

# Step‑steer simulation
python simulations/single_track_stepsteer.py --cfg examples/example_car.yaml --delta_deg 8 --speed_kmh 80
```
Outputs are written to `./docs`.

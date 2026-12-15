# WinGuard

**An Assistive Autonomous Wind Turbine Operations System** — cleaning and inspecting turbine blades while the rotor keeps turning.

Mini project (19AI701), Department of Artificial Intelligence and Machine Learning, Saveetha Engineering College.

---

## The idea

Blade cleaning and inspection today means either stopping the turbine or sending a person up on ropes. One costs generation, the other risks a life.

A three-blade rotor at 12 r/min brings a blade past any fixed point every 1.67 s, leaving about **1.39 s of clear time** at a fixed cleaning station. A compliant brush on a spring-return arm needs about **0.5 s** to engage, brush and retract. The work fits in the gap.

WinGuard reads the shaft encoder, predicts when the next blade will arrive, commits to a cycle only when the whole move fits before it gets there, and retracts before the blade reaches the station. The rotor never has to stop.

## Repository contents

| Path | What it is |
|---|---|
| `index.html` | Synchronisation simulator — a self-contained web page, no build step |
| `docs/WinGuard-IEEE-paper.docx` | Conference paper in IEEE two-column format |

## Running the simulator

Open `index.html` in any browser. There is nothing to install.

```bash
git clone https://github.com/Chan-dev12/winguard.git
cd winguard
# then just open index.html
```

### What it models

The simulator implements the control logic from the paper, not a physics engine:

- **Rotor** — three blades at a commanded speed, with a slow drift that mimics a PWM-driven DC motor under varying load, so the controller's prediction has to do real work.
- **Prediction** — blade arrival from encoder angle and an estimated rotor speed, with configurable speed-estimation error.
- **Actuator** — arm travel time with configurable repeatability, since servo jitter dominates the timing error budget.
- **Gates** — a cycle is refused if tip speed exceeds the brushing limit, or if the gap between blades is too short for engage + clean + retract + margin.
- **Interlocks** — seven fault conditions, each ending in retract and lockout, as in the paper's state machine.

### Inputs

Rotor speed, engagement window α, servo travel time τ_eng, servo repeatability, speed-estimation error, motor speed drift, and a toggle for the safety gates.

### Outputs

Engagements landing inside the window, mean prediction error, cycles attempted, cycles refused by the gates, retraction time after a fault, blade strikes, and a per-blade dirt index.

### Build stages

The simulator has two modes matching the planned hardware stages:

- **Stage 2** — the arm engages but stops short of the swept circle. Engagement statistics and fault injection are collected with nothing ever entering the blade path.
- **Stage 3** — the brush makes contact and the dirt index falls.

Turning the safety gates off and raising the rotor speed in Stage 3 shows why the gates exist.

## Status

| | |
|---|---|
| Conference paper | Complete |
| Synchronisation model, equations (1)–(5) | Complete |
| Timing robustness study | Complete |
| Simulator | Working |
| Hardware prototype | Not built |

**No hardware has been measured.** Every number produced by this repository is a model prediction. Component error magnitudes come from datasheets, not from a bench. Treat them as targets to be checked, not as results.

Two findings from the timing study that shape the build:

1. Servo travel-time repeatability accounts for roughly 90% of the timing error. The 12-bit encoder accounts for about 0.1%, so it is far more precise than this task needs.
2. At 12 r/min the design tolerates up to about 54 ms of servo variation and still lands 99% of engagements inside the window.

## Scope and limits

The laboratory rotor reaches 0.5–1.3 m/s at the tip. Utility-scale rotors reach 70–90 m/s.

**No claim is made that this mechanism is safe on an industrial turbine.** Contact cleaning at those speeds would impose forces and wear this prototype says nothing about. Full-scale work would need structural load analysis, blade deflection and tower clearance, certification against IEC 61400-1, and most likely a non-contact or co-rotating cleaner instead.

This project demonstrates a synchronisation method and a safety architecture. It does not establish industrial feasibility.

# Safe Autonomous Driving in Dynamic Traffic: Controllers and a Risk-Aware Warning Monitor

**ROB-GY 6323 Reinforcement Learning & Optimal Control (NYU Tandon), Fall 2026. Team project.**
Team: Sai Sriya Tulluri, Stavan Christian, Grishma Balgi, Fatemeh Naeinian.

We compared four driving controllers in the [MetaDrive](https://github.com/metadriverse/metadrive) simulator as traffic
gets denser, and I built a **risk-aware warning monitor** that predicts crashes and tells a human when to take over.

![Four controllers on the same road and traffic](media/controller_comparison_frame.png)

*Same road and traffic (seed 802, heavy traffic). IDM and PPO crash; MPC and MPPI reach the goal.
Full 60 s video: [`media/controller_comparison_seed802.mp4`](media/controller_comparison_seed802.mp4)*

---

## My contribution

- **Risk-aware warning monitor** (design, code, evaluation): everything in [`risk_monitor/`](risk_monitor/).
- **Threshold study** from 1 s to 5 s, showing the trade-off between early warnings and false alarms.
- **Presentation**: problem statement, results and the ethics section; comparison and warning videos.

The four controllers were built and evaluated by the team: MPC by Fatemeh Naeinian, MPPI by Grishma Balgi, and the
PPO and IDM integration by Stavan Christian. The PPO policy is **MetaDrive's publicly released pretrained PPO expert**;
we integrated and evaluated it, we did not train it.

---

## 1. The problem

A car must reach its goal on randomly generated 3-lane roads with moving traffic. An episode fails if the car
collides, leaves the road, or runs out of time (100 s). Our question: **as traffic gets denser, how do success, safety
and decision time change for different kinds of controllers?**

| Setting | Value |
|---|---|
| Simulator | MetaDrive 0.4.3 |
| Roads | 3 random blocks, 3 lanes of 3.5 m |
| Traffic density | 0, 0.05, 0.10, 0.20 |
| Control | Steering and throttle every 0.1 s (10 Hz) |
| Evaluation | 100 validation seeds (800–899) per density; same seeds for every controller |

## 2. Controllers

| Controller | Type | Sees |
|---|---|---|
| **PPO** (Proximal Policy Optimization) | Learned neural-network policy (pretrained expert) | LiDAR, own state, route |
| **MPC** (Model Predictive Control) | Optimizes a 2 s plan every step | Exact state of nearby cars |
| **MPPI** (Model Predictive Path Integral) | Samples 128 plans, blends them by cost | Exact state of nearby cars |
| **IDM** (Intelligent Driver Model) | Rule-based car following (baseline) | Simulator state |

## 3. Results: success rate vs traffic

| Traffic density | IDM | PPO | MPC | MPPI |
|---|---|---|---|---|
| 0.00 | 87% | 98% | 100% | 100% |
| 0.05 | 72% | 90% | 99% | 96% |
| 0.10 | 52% | 79% | 98% | 93% |
| 0.20 | 28% | 48% | **89%** | 78% |

- The planners (MPC, MPPI) stay safest in heavy traffic. Part of this advantage is that they use **exact** positions
  and speeds of other cars, while PPO only sees LiDAR.
- PPO decides fastest (about 4 ms per step); the planners take roughly 2–4× longer.

---

## 4. Risk-aware warning monitor (my part)

**Question:** if a self-driving controller is about to crash, can we warn a person early enough to step in?

![Warning monitor on PPO](media/risk_monitor_warning.gif)

*Green: no conflict → amber: "CAUTION" → red: "TAKE OVER" → crash.
Video: [`media/risk_monitor_warning_seed802.mp4`](media/risk_monitor_warning_seed802.mp4)*

### How it works

Every 0.1 s, the monitor:

1. **Looks** at our car and every car within 50 m (position, speed, heading).
2. **Predicts** a few seconds ahead: our car keeps its speed and turn rate; other cars keep going straight.
3. **Checks** when the cars' boxes would first overlap (0.3 m margin) → **time to collision (TTC)**, and when our car
   would leave the road.
4. **Warns** a human when a collision is predicted within the threshold.

It **only watches and warns**. It never changes the driving, so it works on top of any controller.
It takes about 2 ms per step on average.

### Evaluation

- Controllers: PPO and IDM (densities 0.10 and 0.20) and MPC (0.20); 450 runs on development seeds.
- Thresholds chosen on seeds 200–249; results reported on **separate** seeds 250–299 (250 runs, 68 crashes).
- A false alarm is a warning that is not followed by a crash.

### Results

With the chosen 1 s threshold, the monitor **warned before all 68 crashes**, a median **1.1 s** ahead, with
**0.9 false alarms per minute**.

![Warning thresholds from 1 s to 5 s](media/warning_thresholds_1_to_5s.png)

| Warn when a crash is predicted within | Median warning | False alarms / min |
|---|---|---|
| 1 s | 1.1 s | 0.9 |
| 3 s | 2.5 s | 2.7 |
| 5 s | 3.6 s | 4.1 (1 every 15 s) |

### What it means

A person needs about 1.5–2 s to notice a warning and react. Warnings at 1 s come too late; warning earlier makes
false alarms so frequent that people stop trusting them. Even at 5 s, 17 of 68 crashes get less than 2 s of warning.
**Keeping a human in the loop is not enough on its own: a self-driving car also needs an automatic fallback (such as
emergency braking) and clear rules about who is responsible.**

### Limitations

- Uses exact simulator positions. Real cars estimate other cars' speed and heading from radar, LiDAR and tracking,
  which adds noise and delay, so real warnings would be later. These results are a best case.
- Other cars are predicted to keep going straight, so sudden lane changes are only caught late.
- Not tested on MPPI.

---

## Repository layout

```
docs/presentation_slides.pdf     Final presentation (team)
media/                           Comparison video, warning clip and GIF, threshold table
risk_monitor/
  risk_oversight/                Monitor code (geometry, TTC, road-departure time)
  run_eval.py, run_mpc.py        Run a controller with the monitor attached and log signals
  analyze.py, analyze5.py        Scoring, threshold calibration, 1–5 s trade-off
  make_clip.py                   Draws the warning banner on a video
  tests_risk.py                  Unit tests
  docs/                          Design, literature, evaluation protocol
  results/                       Result tables and full report
  raw/, raw5/                    Per-step logs (3 s and 5.5 s prediction horizons)
```

## Reproduce the monitor results

```bash
# Python 3.11, MetaDrive 0.4.3 (commit fe54b03), numpy, pandas
cd risk_monitor
python -m pytest -q tests_risk.py   # unit tests
python analyze.py results           # 1 s results, from raw/*.jsonl.gz
python analyze5.py                  # 1–5 s trade-off, from raw5/*.jsonl.gz
```

Re-running the episodes themselves (`run_eval.py`) needs MetaDrive; `run_mpc.py` also needs the team's MPC
implementation, which is not included here.

---
license: apache-2.0
tags: [reinforcement-learning, autonomous-driving, residual-rl, safe-rl, stable-baselines3, ppo]
library_name: stable-baselines3
---
# Kookmin campus residual-RL checkpoints

PPO / SAC / α-RPO residual policies on top of a PID base controller for 8 campus pop-out & construction scenarios
(occluded pedestrian/bicycle, scooter cut-in, pedestrian dart-out, motorcycle crossing, construction, lane closure, parked-car pass).
Environment and training code: GitHub repo `rl/scenario_env.py`, `rl/train_compare.py` (stable-baselines3 2.3.2, gymnasium 0.29.1).

Layout: `rl/runs_v6/<variant>_s<seed>/{model.zip, eval.json, train_log.json}` (reward v6, 1.5 M steps); `rl/runs_v5/` algorithm comparison (reward v5).

| variant | modules | seeds | success | collision |
|---|---|---|---|---|
| `ppo` | PPO residual | 5 | 53.4 % | 2.3 % |
| `ppo+lag` | + PPO-Lagrangian (TTC cost, budget 2) | 3 | 67.3 % | 2.0 % |
| `ppo+occl+rlag` | + occlusion features + RSS oncoming cost + reference-normalised budget | 3 | **68.2 %** | 1.6 % |

```python
from stable_baselines3 import PPO
from scenario_env import ScenarioEnv
env = ScenarioEnv(mode="residual", reward_v=6, occl=True, cost_v="rss", cost_scale={"construction": 0.1, "construction_closure": 0.1})
m = PPO.load("rl/runs_v6/ppo+occl+rlag_s0/model.zip")
```
Note: earlier α-RPO / lag / curriculum runs affected by an SB3 `set_attr` bug are not included.

## License
Apache-2.0 (see `LICENSE`).

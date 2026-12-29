# CLAUDE.md

## What this is

Code of "Deep Residual Reinforcement Learning based Autonomous Blimp Control" (Liu, Price, Black, Ahmad,
IROS 2022, arXiv 2203.05360), branch `v2.0`. A PPO policy with an LSTM adds its action to a PID controller
(a "mixer") to fly a deformable blimp through way-points. Training and evaluation run in ROS Noetic and
Gazebo 11, with the LibrePilot flight controller firmware in software in the loop.

## Layout

- `blimp_env/blimp_env/envs/planar_navigate_env.py` - `ResidualPlanarNavigateEnv`: PID, mixer, reward (Table 3 terms).
- `blimp_env/blimp_env/envs/common/` - observation, action, way-points (`target.py`), ROS connection (`abstract.py`).
- `blimp_env/blimp_env/envs/script/` - starts roscore, Gazebo, firmware and blimp in `screen` sessions.
- `RL/rl/rllib_script/residualplanarnavigateenv_ppo.py`, `yawcontrolenv_ppo.py` - training (Experiments 1 and 2).
- `RL/rl/rllib_script/test_agent/` - robustness evaluation (Experiment 3): `run.sh`, `test_agent.py`, rosbag scripts.
- `RL/rl/trained_model/PPO_..._9d24f_.../checkpoint_001080` - the trained policy (ray 1.9.0, torch).
- `path_planner/` - ROS package with interactive goals.
- Simulator: https://github.com/Ootang2019/airship_simulation (branch `abcdrl`), a separate repository.

## Docker (replication)

- `Dockerfile` (`osrf/ros:noetic-desktop-full`): simulator, firmware `fw_simposix`, ray 1.9.0 with torch CPU. No GPU,
  no training, no ground-station GUI: the LibrePilot folder of the simulator already holds the saved settings
  (`AAD8BA90.o00` = FlightModeSettings: Always Armed, position 1 = ROSControlled).
- The simulator is pinned to `bb06d13` (9 March 2022). The next commit moves LibrePilot to a version with a geofence
  (default 30 m around the origin, 2 to 20 m high); outside it the firmware ignores `/actuatorcommand`.
- `docker/run_demo.sh` (default command): 240 s of the square trajectory with the released policy.
- `docker/eval_blimp.py`: runs the unmodified `test_agent.py`, with `PPOTrainer.train()` replaced by sampling only, and
  writes one CSV line per policy step. `docker/score_blimp.py` compares the averages with Table 3.

```bash
docker build -t blimp_drl:demo .
docker run --rm --cpus=3 --shm-size=2g blimp_drl:demo
# one cell of Table 3: two simulations of 22 minutes each (about 25 minutes of real time)
docker run --rm --cpus=3 --shm-size=2g -v <out>:/out blimp_drl:demo \
  /home/blimp/catkin_ws/src/AutonomousBlimpDRL/docker/run_eval.sh /out/square_w0_drrl \
  --arm drrl --traj square --wind 0 --robots 2 --sim-seconds 1320 --wall-limit 1750
python3 docker/score_blimp.py <out>
```

- `--arm pid_released` is `run.sh` with `run_pid`. `test_agent.py` asks for a pure PID with the key `beta`, but the
  environment reads `mixer_param` since commit `f5028c1` (10 Feb 2022), so the policy stays active (beta 0.7) and only
  the thrust-vectoring servo is disabled. `--arm pid_only` sets the mixer weight to 0.
- `<out>` must be writable by user id 1000. `GAZEBO_SPEED=2` gives the "double speed" mentioned in `run.sh`, but the firmware
  drops state messages when the CPUs are saturated (seen: 2 instead of 7 per second). Gazebo starts
  as many worker threads as it sees cores: on a large machine add `--cpuset-cpus` with three cores.
- Start-up is fragile when two simulations start together: `blimp_script.py` starts the blimp again if roslaunch dies, and
  an old firmware process can survive. `eval_blimp.py` removes firmware copies without UDP ports; `score_blimp.py` rejects
  a simulation whose position is frozen or whose state arrives less than 5.5 times per second (repeat that run).

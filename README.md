# so101-teleop

From-scratch teleoperation of the SO-101 robot arm: Xbox joystick and leader-follower control, built directly on the servo SDK.

I first validated the hardware with LeRobot's built-in examples, then reimplemented both teleop modes from the ground up (servo register reads and writes, position mapping, control loop) to understand the control loop rather than treat the library as a black box.

**Status:** complete. Both modes are validated on hardware.

## Demo

**Joystick teleop:** an Xbox controller drives the SO-101 follower arm in real time.

![Joystick teleop demo](docs/media/joystick/Joystick_Servo.gif)

**Leader-follower teleop:** the follower arm mirrors a hand-guided leader arm in real time.

![Leader-follower teleop demo](docs/media/leader-follower/leader-follower.gif)

## How It Works

- **Joystick:** controller input is read through pygame and turned into per-joint servo commands. Joints that aren't being driven hold their position.
- **Leader-follower:** the leader's torque is off so it can be posed by hand, while the follower's torque is on so it can track. The arms are calibrated independently, so each joint position is min-max normalized from the leader's range to the follower's.
- **Safety:** joint limits come from each arm's calibration. In leader-follower mode, out-of-range goals are skipped, and the spacebar homes the arm before shutting down.

## Results

Loop rate was measured over 30 s runs on a 1 Mbps servo bus, using `measure_hz.py` ([joystick](teleop/joystick/analysis/measure_hz.py), [leader-follower](teleop/leader-follower/analysis/measure_hz.py)).

| Teleop | Condition | Rate | Median cycle |
|---|---|---|---|
| Joystick | All joints held | 276 Hz | 3.60 ms |
| Joystick | All joints driven | 500 Hz | 2.00 ms |
| Joystick | Normal driving | 293 Hz | 3.41 ms |
| Leader-follower | Leader at rest | 144 Hz | 6.93 ms |
| Leader-follower | Normal teleop | 145 Hz | 6.90 ms |

Both loops are bus-bound: about 99.5% of each cycle is spent on serial round trips of roughly 0.3 ms each. The rate is therefore set by the number of calls per cycle (6–12 for joystick, 24 for leader-follower). Timing is consistent, with p99 within 15% of the median.

Full analysis: [Teleop loop rate](docs/phase_logs/phase1_teleop_loop_rate.md)

## Getting Started

Requires Linux, a calibrated SO-101 arm pair, and an Xbox controller for joystick mode.

```bash
git clone https://github.com/ppranav04/so101-teleop.git
cd so101-teleop
pip install ftservo-python-sdk pygame pyserial
```

> Use a separate Python environment from LeRobot for these packages.

| Mode | Run from the repo root | Stop |
|---|---|---|
| Joystick | `python teleop/joystick/joystick_teleop.py` | START button |
| Leader-follower | `python teleop/leader-follower/leader_follower_teleop.py` | Spacebar |

**Before running:** serial ports and joint limits are hardcoded for my arms. Replace them with your own ports and calibration values, or the arm may be driven past its safe range. See the [teleop README](teleop/teleop_README.md) for details.

## Exploratory: Imitation Learning

I also used LeRobot to run one imitation-learning experiment end to end: recording 15 demonstrations with a single camera, training an ACT policy for 20k steps, and running it on the arm. The task was to pick up a paper ball and drop it in a box.

**The policy failed the task.** It learned the overall sequence but not the precision: it stopped short of the ball, closed on nothing, and moved to the box anyway. I have not tested the possible causes, which include single-camera depth ambiguity, too few demonstrations, and no examples of recovering from a missed grasp.

Full write-up: [ACT smoke test](docs/phase_logs/phase2_act_smoketest.md)

## Hardware

- **Arms:** SO-101 leader-follower pair, an open-source design by [TheRobotStudio](https://github.com/TheRobotStudio/SO-ARM100) in collaboration with Hugging Face
- **Servos:** Feetech STS3215 serial bus servos, with two Feetech/Waveshare USB driver boards
- **Controller:** Xbox controller

## Repository Structure

```
so101-teleop/
├── teleop/
│   ├── joystick/          - Xbox controller teleop, from scratch
│   ├── leader-follower/   - leader-follower teleop, from scratch
│   └── lerobot-teleop/    - LeRobot API and camera tests
├── hardware/calibration/  - calibration snapshots for both arms
├── scripts/               - LeRobot environment setup
└── docs/
    ├── media/             - demo gifs and plots
    └── phase_logs/        - write-ups and analysis
```

## Acknowledgments

- [TheRobotStudio](https://github.com/TheRobotStudio/SO-ARM100): SO-101 / SO-ARM100 hardware design (Apache 2.0)
- [Hugging Face LeRobot](https://github.com/huggingface/lerobot): robot learning framework (Apache 2.0), used for hardware validation and the imitation-learning experiment
- 3D-printed parts come from TheRobotStudio's SO-ARM100 repo and/or community remixes. Check individual file licenses, as some are CC-BY-SA and require attribution.

## License

MIT. See [LICENSE](LICENSE).

# Teleop

Two from scratch teleop modes (my code) and a LeRobot API test.
Linux only.
Ports are hardcoded:
- Leader: `/dev/ttyACM1`
- Follower: `/dev/ttyACM0`

Check ports using `lerobot-find-ports`

## To run joystick teleop and leader follower (Self-coded)

```bash
pip install ftservo-python-sdk pygame pyserial
```

> Do not install this into the `lerobot` env.

| Mode | Run (from repo root) | Stop |
|---|---|---|
| Joystick | `python teleop/joystick/joystick_teleop.py` | START button |
| Leader-follower | `python teleop/leader-follower/leader_follower_teleop.py` | Spacebar (homes, then shuts down) |


## To run LeRobot API Test

``` bash
conda activate lerobot
python3 teleop/lerobot-teleop/teleop.py
```

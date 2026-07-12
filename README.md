# yuki-s2r 🌨️

> **Sim-to-Real** robotic arm — train a 3-DOF arm with RL in MuJoCo, deploy to real servo motors via STM32.

A summer project combining reinforcement learning, embedded systems, and robotics. Built by a electronic information engineering student aiming for embodied intelligence.

## Project Structure

```
yuki-s2r/
├── sim/              # MuJoCo simulation + RL training
│   ├── model.xml     # Robot arm model definition
│   ├── env.py        # Gymnasium environment wrapper
│   └── train.py      # PPO training script (SB3)
├── firmware/         # STM32F103C8T6 firmware
│   └── Core/         # CubeMX-generated project
├── host/             # Python scripts on PC side
│   └── serial_bridge.py  # Serial communication with STM32
└── README.md
```

## Pipeline

```
MuJoCo Simulation ──RL Training──> Policy ──> Domain Randomization ──> Real Arm
                                         └── serial (UART) ──> STM32 ──> PWM ──> Servos
```

## Hardware

| Component | Qty | Cost |
|-----------|:---:|:----:|
| SG90 servo | 3 | ~¥20 |
| PCA9685 PWM driver | 1 | ~¥15 |
| 5V/3A power supply | 1 | ~¥15 |
| Acrylic/cardboard frame | - | ~¥10 |
| **Total** | | **~¥60** |

## Schedule (45 days)

| Phase | Days | Milestone |
|:-----:|:----:|-----------|
| 🔵 Setup | 1-5 | MuJoCo running ✅ STM32 flashing ✅ |
| 🟢 Warm-up | 6-12 | Sim arm moves ✅ Real servo controlled ✅ |
| 🟡 RL | 13-22 | Policy trained, arm reaches target in sim |
| 🟠 Sim-to-Real | 23-35 | Same policy drives the real arm |
| 🔴 Polish | 36-45 | Demo video + project documentation |

## License

MIT
# WSL check

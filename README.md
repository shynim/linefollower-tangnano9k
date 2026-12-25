# FPGA Line Follower (Tang Nano 9K)

A line-following robot with no microcontroller. Sensor reading, calibration, position estimation, steering control and motor PWM are all written in Verilog and run as hardware on a Sipeed Tang Nano 9K FPGA at 27 MHz.

<img src="docs/robot.jpg" alt="The FPGA line follower with its curved sensor array" width="480">

## Signal chain

```mermaid
flowchart LR
    A[QTR-8RC<br/>8 sensors] --> B[Raw reader]
    B --> C[Normalizer<br/>0-1000]
    K[Calibration<br/>min / max] --> C
    C --> D[Line position<br/>0-7000]
    D --> E[PD controller<br/>setpoint 3500]
    E --> F[Motor mixer]
    F --> G[PWM driver] --> H[Two DC motors]
    U[UART tuning] -.-> E
    U -.-> F
```

| Stage | Module | What it does |
|---|---|---|
| Raw read | `qtr/read_raw.v` | Times the discharge of all 8 RC sensors |
| Calibration | `qtr/calibration.v` | Records each sensor's minimum and maximum over 5 seconds |
| Normalize | `qtr/normalizer.v` | Scales every sensor to 0-1000 using a pipelined divider |
| Position | `qtr/position.v` | Weighted average of the sensors; remembers the last side when the line is lost |
| Control | `pid/pid.v` | Fixed-point PD controller |
| Mixing | `pid/apply_pid.v` | Adds the correction to the base speed and clamps it |
| Output | `motor_control/driver.v`, `interfaces/pwm.v` | Direction and PWM signals for both motors |

## Operation

Button 1 resets the design. Button 2 moves through the run states, and the onboard LEDs show the current one:

`BOOT` → `CALIBRATING` (5 s) → `READY` → `COUNTDOWN` (1.5 s) → `RUNNING` ⇄ `PAUSED`

The motor driver's standby pin is only enabled in `RUNNING`, so the motors stay off in every other state.

## Live tuning over UART

Gains and speeds can be changed while the robot is running, at 115200 baud. The UART pins in the constraints file are set up for an HC-05 Bluetooth module.

```bash
pip install pyserial
python multi_uart_encoder.py   # set COM_PORT in the file first
```

| Command | Sets | Default |
|---|---|---|
| `p<n>` | Proportional gain | 20 |
| `d<n>` | Derivative gain | 0 |
| `b<n>` | Base speed (0-255) | 80 |
| `m<n>` | Maximum speed (0-255) | 150 |

The parser also accepts `i<n>`, but the controller does not use an integral term. The robot reports line position and both motor speeds ten times a second.

## Build and flash

The project is configured for [Lushay Code](https://github.com/lushaylabs/lushay-code) in VS Code (`fpga_line_follower.lushay.json`). Open the folder, choose the `fpga_line_follower` project, then build and program. Pin assignments are in `tangnano9k.cst`.

## Simulation

Each stage has a testbench in `tb/`. With [Icarus Verilog](https://github.com/steveicarus/iverilog) installed:

```bash
iverilog -g2012 -o sim interfaces/*.v interfaces/uart/*.v ip_cores/*.v \
    motor_control/*.v pid/*.v qtr/*.v tb/pid_tb.v
vvp sim
```

Replace `tb/pid_tb.v` with any other testbench. `tb/uart_tb.v` targets an earlier version of the top module and does not build against the current one.

## Repository layout

| Path | Contents |
|---|---|
| `top.v` | Top module: state machine and full signal chain |
| `qtr/`, `pid/`, `motor_control/` | Sensing, control and motor output |
| `interfaces/`, `ip_cores/` | PWM, UART and hardware dividers |
| `tb/` | Simulation testbenches |
| `test/` | Top modules for testing one stage at a time on the board |

## Author

Nimesh Muthunayaka

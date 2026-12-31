![Drone Workshop · ESP32 flight control](.github/board.svg)

[**Flight log**](logs/Day5.md) · [Controller](logs/CIRCUIT_DRONE2.jpeg) · [Transmitter](logs/CIRCUIT_DRONE4.jpeg) · [Profile](https://github.com/JOSLIN2026)

Our team assembled an F450 quadcopter with an ESP32 flight controller during a Nuke Labs internship at Government Engineering College Thrissur. These are my five daily logs, bench photos and test results from May 2026.

<p align="center">
  <a href="logs/CIRCUIT_DRONE2.jpeg"><img src="logs/CIRCUIT_DRONE2.jpeg" width="48%" alt="ESP32 flight controller mounted on perfboard"></a>
  <a href="logs/CIRCUIT_DRONE4.jpeg"><img src="logs/CIRCUIT_DRONE4.jpeg" width="48%" alt="Handheld transmitter with its case open and joystick wiring visible"></a>
</p>

## Why did only three motors spin?

The fourth motor ran normally when we tested its electronic speed controller (ESC) with a servo tester. That narrowed the search to the signal from the flight controller. On our board, moving the output from **GPIO 25 to GPIO 26** restored the motor.

We later lost two ESP32 boards. The cause remained uncertain. Another team lent us a working flight controller, and our quadcopter took off successfully. [Day 5](logs/Day5.md) records the tests and the final flight.

## Workshop log

| Day | What we worked on |
| --- | --- |
| [1 · Architecture](logs/Day1.md) | How the flight controller, radio, motors and ESCs work together. |
| [2 · Flight dynamics](logs/Day2.md) | Thrust, sensor fusion and the controller circuit. |
| [3 · Firmware](logs/Day3.md) | Continuity checks, ESP-FC flashing, Betaflight and transmitter assembly. |
| [4 · Power](logs/Day4.md) | The F450 power distribution board, ESC internals, batteries and motors. |
| [5 · Debugging](logs/Day5.md) | The stalled motor, failed boards and first flight. |

## Hardware and references

The build used an ESP32 LOLIN32, an MPU6050 motion sensor, A2212 1000 KV brushless motors, SimonK 30 A ESCs and a joystick transmitter. We used the open-source [ESP-FC firmware by rtlopez and contributors](https://github.com/rtlopez/esp-fc) and Betaflight Configurator.

- **Bench photos** · [Solder side](logs/CIRCUIT_DRONE.jpeg) and [transmitter assembly](logs/CIRCUIT_DRONE3.jpeg)
- **Betaflight** · [Setup](logs/BETAFLIGHT.jpeg) and [receiver channels](logs/BETA_RECIVER.jpeg)
- **Motor theory** · [Back EMF in a brushless motor](BACKEMF.md)

**Bench safety** · Remove propellers for motor tests. Check wiring and battery polarity before applying power and follow the battery manufacturer’s handling instructions.

My next design goal is a custom controller PCB with accessible test points for each motor signal.

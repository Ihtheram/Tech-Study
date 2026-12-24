# **Embedded Engineering Skills**

**[⇐ Embedded Engineering Roadmaps](./Embedded-Engineering-Roadmaps.md)**

## 1. **Core Embedded Engineering Skills**
|Skill                         | Niches                               | Target proficiency                | Priority  |
|------------------------------|--------------------------------------|-----------------------------------|-----------|
| C programming                | Firmware, Testing                    | Strong                            | 40%       |
| C++                          | Firmware, Testing                    | Intermediate                      | 40%       |
| Microcontrollers             | All                                  | Practical                         | 40%       |
| STM32                        | Firmware                             | Practical	                        | Essential |
| ARM Cortex-M                 | Firmware                             | Intermediate	                    | High      |
| UART, SPI, I2C               | Firmware                             | Practical                         | Essential |
| GPIO, timers, interrupts     | Firmware                             | Practical                         | Essential |
| Debugging with GDB           | Firmware                             | Practical                         | High      |
| FreeRTOS                     | Real-Time OS                         | Practical                         | 15%       |
| Python                       | Testing                              | Intermediate                      | 10%       |
| Git                          |                                      | Intermediate                      | High      |
| Linux                        |                                      | Intermediate                      | High      |
| Electronics fundamentals     | All                                  | Practical                         | 25%       |
| Testing and documentation    | Testing                              | Strong                            | 10%       |

### 1.1 C
Embedded development requires understanding how software interacts with memory and hardware.

Important Concepts for Embedded Systems:
- Pointers and pointer arithmetic.
- Structures, unions, and enums.
- Bitwise operators.
- Memory management.
- Stack versus heap.
- Static and volatile variables.
  Understand why hardware registers and variables modified by interrupts may need volatile qualification.
- Header files and modular programming.
- Function pointers.
- Memory-mapped registers.
- Interrupt Service Routines (ISRs).

### 1.2 Microcontrollers and ARM architecture
Start with STM32 and ARM Cortex-M.

- Microcontroller architecture.
- CPU registers.
- Flash and SRAM.
- Clock configuration.
- GPIO configuration.
- Timers and PWM.
- Interrupt controllers (NVIC).
- ADC and DAC.
- DMA.
- Bootloaders.

Tools to learn:
- STM32CubeIDE
- STM32CubeMX
- ST-LINK debugger
- GDB
- OpenOCD

### 1.3 Communication protocols
These are extremely important because embedded devices communicate with sensors, displays, processors, and other hardware.

- UART - Serial communication and debugging.
- I2C - Sensor and peripheral communication.
- SPI - High-speed peripheral communication.
- CAN - Reliable communication between controllers.

Master UART, I2C, and SPI first. Learn CAN afterward.

---

## 2. Electronics fundamentals
You don't need to become an electrical engineer, but you must understand the hardware your firmware controls.

Study:
- Voltage, current, resistance, power.
- Ohm's law and Kirchhoff's laws.
- Analog versus digital signals.
- Pull-up and pull-down resistors.
- Transistors and MOSFETs.
- Capacitors and resistors.
- ADC and DAC operation.
- Operational amplifiers.
- Basic sensor circuits.
- Reading electronic schematics and datasheets.

Practical instruments to learn:
- Oscilloscope - Observe signals and timing.
- Logic analyzer - Debug digital communication.
- Multimeter - Measure voltage, current, resistance.
- Soldering station - Build and repair prototypes.

## 3. RTOS and real-time programming
After learning bare-metal programming, move to FreeRTOS.

Learn:
1. Tasks and task scheduling.
2. Task priorities.
3. Queues.
4. Semaphores.
5. Mutexes.
6. Interrupt handling.
7. Race conditions.
8. Deadlocks.
9. Watchdog timers.
10. Timing constraints.
Build a small system with separate tasks for sensor acquisition, data processing, communication, and status monitoring.

You should be able to explain why an RTOS is useful and when bare-metal programming is preferable.


## 4. Python, testing and software engineering
This is an area where your CSE background can give you an advantage.

Learn:
- Python scripting.
- Pytest.
- Unit testing.
- Integration testing.
- Hardware-in-the-loop testing.
- Git and GitHub.
- Linux command line.
- CMake.
- GCC/ARM toolchains.
- Static analysis.
- CI/CD fundamentals.

Don't neglect documentation. Medical-device engineering involves requirements, test evidence, design reviews, and traceability.

## 5. Medical-device-specific knowledge
You don't need to master medical regulations before your first embedded job. However, start learning their fundamentals.
| Standard/regulation           |	What to understand                         |
|-------------------------------|--------------------------------------------|
| IEC 62304                     | Medical device software lifecycle          |
| ISO 14971                     |	Medical device risk management             |
| ISO 13485                     |	Medical device quality management          |
| FDA design controls           |	Requirements, verification and validation  |
| FDA cybersecurity guidance    | Security of connected medical devices      |
Pay particular attention to IEC 62304 and ISO 14971.

Understand these concepts:
- Software requirements.
- Software architecture.
- Risk analysis.
- Verification versus validation.
- Requirements traceability.
- Change management.
- Defect tracking.
- Software configuration management.
The FDA also publishes guidance on medical-device cybersecurity, including vulnerability assessment and security testing responsibilities. 
FDA

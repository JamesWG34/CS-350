This repository contains two project artifacts from my CS-350 course that best reflect my talents in emerging systems architectures and technologies. These assignments demonstrate my ability to write interface software to control hardware components, analyze hardware architecture design considerations, and justify technology choices based on business requirements.

Selected Artifacts
1. 3-3 Milestone Two: GPIO UART Lab

Description: This lab assignment focused on programming GPIO and UART communication on an embedded system. The project required configuring pins for input/output, enabling serial communication between the device and a terminal, and validating data transfer.

Why Included: This artifact highlights my ability to write interface software to control hardware components, particularly demonstrating how embedded systems rely on low-level hardware access for functionality. It also illustrates my understanding of synchronous vs. asynchronous communication.

2. Thermostat Final Project

Description: The thermostat project simulated an embedded system that reads input from a temperature sensor, applies logic to maintain a setpoint, and controls output devices such as LEDs to indicate system state. The design required concurrency, efficient scheduling, and careful management of limited resources.

Why Included: This project showcases my ability to design and implement a complete embedded application, analyze performance tradeoffs, and recommend technology approaches appropriate for real-time system requirements.

Reflection
Summarize the project and what problem it was solving

The GPIO UART Lab solved the problem of enabling reliable communication between hardware and external interfaces, ensuring data could be sent and received through low-level pin configurations. The Thermostat project solved the problem of regulating environmental conditions using sensor input and actuator output, simulating how embedded systems maintain stability in real-world scenarios.

What did you do particularly well?

In the UART lab, I configured hardware registers and communication settings accurately, which allowed the system to interact smoothly with external inputs. In the Thermostat project, I did well in structuring modular code, separating hardware interaction from control logic, making the system adaptable and easy to extend.

Where could you improve?

In the UART lab, I could improve by adding more robust error handling to account for invalid or noisy input. In the Thermostat project, I could enhance performance testing to validate response times under varying workloads.

What tools and/or resources are you adding to your support network?

I became comfortable using microcontroller datasheets, pin configuration documentation, and UART protocol references. Debugging tools, serial terminal programs, and FreeRTOS references were also added to my support toolkit.

What skills from this project will be particularly transferable to other projects and/or coursework?

Transferable skills include:

Configuring hardware interfaces such as GPIO and UART.

Designing real-time control systems.

Multithreading and synchronization.

Clean code organization and hardware abstraction.

These apply across embedded systems, IoT development, and real-time operating system design.

How did you make this project maintainable, readable, and adaptable?

I structured both projects with clear comments, consistent naming conventions, and layered design principles. In the UART lab, this meant separating configuration code from application logic. In the Thermostat, abstraction layers for sensors and actuators allowed the design to be reused with different hardware without significant rewrites.# CS-350

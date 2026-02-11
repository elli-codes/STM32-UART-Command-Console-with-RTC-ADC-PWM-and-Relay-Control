📌 Project Overview

This project implements a UART-based command console system on an STM32 microcontroller.
It allows the user to interact with hardware peripherals using simple text commands sent from a PC terminal.

The system integrates multiple STM32 peripherals together:

UART communication (command line interface)

Real Time Clock (RTC)

ADC with DMA for temperature measurement

PWM output control

Relay ON/OFF control

Interrupt-driven UART reception

This project is a practical example of building a small embedded “console application” on STM32.

🎯 Features
1. UART Command Interface

The user can send commands through a serial terminal (e.g., PuTTY, TeraTerm, Arduino Serial Monitor) to control the system.

Supported commands:

Command	Function
relay is on	Turns ON relay
relay is off	Turns OFF relay
time?	Shows current RTC time
temp?	Reads and displays temperature from ADC
pwm XX%

🔁 How the Program Works

System initializes:

UART

RTC

ADC with DMA

Timer PWM

UART reception interrupt collects characters

When user presses ENTER:

Command string is processed

Corresponding action is executed:

GPIO control

ADC read

RTC read

PWM update

💻 Written using:

STM32CubeMX for configuration

IAR Embedded Workbench for compiling

📽️Working demo video available on YouTube:https://youtube.com/@ellislearningjourney?si=BwUaMJ2tFr43R_uL

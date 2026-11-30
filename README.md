# Logic Buck-Converter 🚀
10/100 Ethernet Device used to signal to ESC/Motor Driver in an ROV enclosure to drive Brush/Brushless Motors. In principle used among other devices through a network switch and by commands sent from a main control unit on the surface. The board features diagnostic features such as leak detection to detect immediate certain leakage within a compartment and humidity sensor as an early warning mechanism of premature leaks from thermal and condensation effects.

## 📋 Features
* ⚡ Input Voltage: 3.75V - 10V
* ⚙️ Motor Control - Uses PWM to control motor speeds.
* 💡 LED Indication - Has extra programmable LEDs which can be used for visual indication
* 👷 Leak Detection - Analogue Peripheral for a basic leak detection (Variable Resistance/Capacitance)
* 📟 Humidity Sensor - Interpreted through surface software as an early warning mechanism
* 📏 Size - 81x46mm

## 🔌 Pinout
* Motor PWM and Signal GND - J3 
* Leak Detection - P2 (3V3, Analogue Output, GND)
* Power input - P1
* GPIO32 - Controllable LED

## 📦 Key Components
* TPS77833 - Regulator
* SHT40-AD1B-R2 - Humidity Sensor
* LAN8720AI-CP + MagJack - Ethernet 

## estimated price (as of 29/11/26)
£13.57 (components) + £3.76-£6.78 (JLPCB) = £17.33-£20.35
---
*Created by Daumantas Dauksas - 2026*

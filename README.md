# JOYSTICK_APP

This project is a **Mobile Joystick Controller** built using **MIT App Inventor** that communicates with an **ESP8266 (NodeMCU)** over **Wi-Fi using UDP protocol**.

## Features
- Touch joystick implemented using **Canvas + Ball**
- Sends **X and Y coordinates** to ESP8266 via UDP
- Displays live **X and Y values** on the screen
- Automatically resets joystick to **center position** when released
- **Laser / Action button** to send additional commands

## How it Works
1. The user drags the joystick on the screen.
2. The app calculates the **X and Y coordinates** relative to the center.
3. The coordinates are sent to the ESP8266 using **UDP packets**.
4. The ESP8266 receives the values and can control motors, robots, or other hardware.

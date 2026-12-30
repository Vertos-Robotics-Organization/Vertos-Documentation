# Overview

The Vertos Encoder Tool is a Windows desktop app for setting up Vertos Multi Turn Encoders. It talks to the encoders directly over CAN. No robot program or WPILib is needed. Use it to:

* find the encoders on a CAN bus, and spot two that share an ID;
* blink an encoder's LED to see which one it is;
* give an encoder a new CAN ID;
* set where its position reads 0;
* watch its position, velocity and faults live, and clear its faults.

This section covers:

1. [Connecting and identifying an encoder](connecting-and-identifying.md)
2. [Setting the CAN ID](setting-the-can-id.md)
3. [Tool functions](tool-functions.md): what every part of the window does

## What you need

* **`Vertos Encoder Tool.exe`.** It's a single file. Copy it anywhere and double-click it; there's nothing to install.
* **A way onto the encoders' CAN bus**, one of:
  * **Your robot's SystemCore** (recommended). The encoders stay wired to the robot, and your computer reaches the SystemCore over the robot network or USB.
  * **A PEAK PCAN-USB FD adapter**, with PEAK's driver installed.
  * **Any CAN FD adapter on Linux** (SocketCAN), for example a candleLight FD.

{% hint style="warning" %}
The encoders use **CAN FD** (1 Mbit/s arbitration, 8 Mbit/s data). Classic CAN adapters can't talk to them. On Windows, CANable and candleLight adapters don't work either, so use the SystemCore or a PEAK adapter.
{% endhint %}

* **Power and termination.** The encoders need +5 V. A CAN bus needs a 120 Ω terminator at each end. On a robot the bus is already terminated. On a bench with just an adapter and one encoder, turn on the adapter's terminator and terminate the far end.

{% hint style="info" %}
To try the tool without hardware, start it with `--demo` added to the end of a shortcut's target. It shows two simulated encoders.
{% endhint %}

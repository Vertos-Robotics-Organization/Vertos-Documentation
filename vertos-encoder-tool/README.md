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

<figure><img src="../.gitbook/assets/encoder-tool-window.png" alt="The Vertos Encoder Tool connected through a SystemCore, showing encoder ID 4 with its position, CAN ID and zero settings, and faults"><figcaption><p>The Vertos Encoder Tool with encoder ID 4 open.</p></figcaption></figure>

## Download

**[Download Vertos-Encoder-Tool.exe](https://vertos-robotics-organization.github.io/Vertos-Maven/tools/Vertos-Encoder-Tool.exe)** (26 MB). It's a single file: copy it anywhere and double-click it. There's nothing to install.

{% hint style="info" %}
Windows may warn that the app is from an unknown publisher. Click **More info**, then **Run anyway**.
{% endhint %}

{% hint style="warning" %}
This tool needs encoder firmware that takes commands on each encoder's own CAN ID. For encoders still on the firmware that shipped with VertosEncoder 0.2.1, use the older tool from the [encoder-tool-0.2.1 release](https://github.com/Vertos-Robotics-Organization/Vertos-Maven/releases/tag/encoder-tool-0.2.1).
{% endhint %}

## What you need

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

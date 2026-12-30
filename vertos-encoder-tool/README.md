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

## Download

Download **[Vertos-Encoder-Tool.exe](https://github.com/Vertos-Robotics-Organization/Vertos-Maven/releases/download/encoder-tool-0.2.1/Vertos-Encoder-Tool.exe)** from the [Vertos-Maven releases](https://github.com/Vertos-Robotics-Organization/Vertos-Maven/releases/tag/encoder-tool-0.2.1). It's a single file: copy it anywhere and double-click it. There's nothing to install except your CAN adapter's driver.

{% hint style="info" %}
This release goes with the **VertosEncoder 0.2.1** vendor dependency and the encoder firmware that ships with it. Windows may warn that the app is from an unknown publisher: click **More info**, then **Run anyway**.
{% endhint %}

## What you need

* **A CAN FD adapter**, one of:

| Adapter in the app | Hardware | Driver |
| --- | --- | --- |
| **PEAK PCAN-USB FD** | PEAK PCAN-USB FD or PCAN-USB Pro FD | PEAK's device driver |
| **Kvaser** | Kvaser CAN FD interfaces | Kvaser CANlib |
| **Vector** | Vector VN16xx and similar | Vector XL Driver Library |
| **SocketCAN (Linux)** | Any CAN FD adapter with a Linux driver, for example candleLight FD | Built into Linux |
| **Raspberry Pi (SSH)** | A Linux computer on your network with a CAN FD interface, for example a Raspberry Pi | None on this computer |

{% hint style="warning" %}
The encoders use **CAN FD** (1 Mbit/s arbitration, 8 Mbit/s data). Classic CAN adapters can't talk to them. On Windows, CANable and candleLight adapters don't work either.
{% endhint %}

* **Power and termination.** The encoders need +5 V. A CAN bus needs a 120 Ω terminator at each end. On a robot the bus is already terminated. On a bench with just an adapter and one encoder, turn on the adapter's terminator and terminate the far end.

{% hint style="info" %}
To try the tool without hardware, choose **Simulated encoders (demo)** as the adapter. It shows two simulated encoders.
{% endhint %}

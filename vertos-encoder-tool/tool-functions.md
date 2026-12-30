# Tool Functions

This page describes each part of the window, from top left to bottom right.

<figure><img src="../.gitbook/assets/encoder-tool-window.png" alt="The Vertos Encoder Tool window: CAN adapter at the top, the encoder list on the left, the open encoder's data, CAN ID and Zero position boxes and faults on the right"><figcaption><p>The tool's window.</p></figcaption></figure>

## CAN adapter

| Control | What it does |
| --- | --- |
| **Adapter** | How the tool reaches the bus: **Systemcore (robot controller)**, **PEAK PCAN-USB FD** or **SocketCAN (Linux)**. |
| **Team number or address** / **CAN bus** | For the SystemCore: which robot, and which of its CAN ports (**CAN S0** to **CAN S4**). |
| **Channel** | For the PEAK and Linux adapters: which adapter or interface. |
| **Connect** / **Disconnect** | Opens or closes the connection to the bus. |

## Encoders on the bus

A list of every encoder that answered the last search, with its **ID**, **Serial (UID)** and **Status**. The serial number is unique to each encoder and never changes.

| Control | What it does |
| --- | --- |
| **Find encoders** | Searches the bus again. Use it after plugging in an encoder or changing wiring. |
| *Click an encoder* | Opens it: reads its settings and firmware version, then shows its live data. |

## Encoder

What the open encoder is reporting right now.

| Item | What it shows |
| --- | --- |
| **Handshake** | Green when the encoder answered the tool's request for its settings. Shows its firmware version. |
| **Settings line** | The encoder's **ID**, its **zero offset** in rotations, and the state of its saved settings (**settings saved** when they're stored in the encoder). |
| **Absolute position** | The position in rotations, relative to the saved zero, over any number of turns. `3 turns +27.37°` is 3.0760 rotations. If the position stops being valid, the last good value stays, greyed out. |
| **Velocity** | The speed in rotations per second and RPM. |
| **Connected** | Green while the encoder's data is arriving. **updated … ms ago** shows the age of the newest data. |

## Faults

Each fault has two dots:

* **Left dot, active:** the problem is present now.
* **Right dot, sticky:** the problem happened at some point since the faults were last cleared.

Hover over a fault's name for what it means. See [Faults and LED Colors](../multi-turn-encoder/faults.md) for every fault and what to do about it.

| Control | What it does |
| --- | --- |
| **Clear sticky faults** | Accepts the encoder's current position, which clears **Position lost**, then clears all the sticky faults. |

{% hint style="info" %}
**Position lost** is on after every power-up. That's expected: the encoder can't vouch for the turn count until someone accepts it. Click **Clear sticky faults** once the position looks right. The encoder refuses the accept if it has no valid position or turn tracking failed; restart the encoder (cycle its power) to clear that.
{% endhint %}

## CAN ID

| Control | What it does |
| --- | --- |
| **Current ID** | The open encoder's ID. |
| **Blink LED** | Blinks the encoder's LED blue for about 11 seconds, to show which physical encoder it is. Changes nothing. |
| **New ID** / **Change ID** | Gives the encoder a new ID, saved in its flash memory. See [Setting the CAN ID](setting-the-can-id.md). |

## Zero position

| Control | What it does |
| --- | --- |
| **Zero here** | Makes the shaft's current position read **0**, and saves this zero in the encoder. Turn the shaft to where 0 should be, hold it still, then click **Zero here** and **Yes**. Whole turns counted so far are dropped too. |

The encoder refuses **Zero here** while its supply is low or it has no valid position.

{% hint style="warning" %}
Robot code that sets the zero itself (`zeroHere()` or `setZeroOffset()`) replaces the zero set here.
{% endhint %}

## Status bar

The bottom of the window shows the result of the last action on the left, and the bus traffic on the right.

| Message | What to do |
| --- | --- |
| **No CAN traffic** | Power the encoder, and check the wiring and termination. |
| **Error frames** in the traffic | Usually missing termination, or a device on the bus at a different bit rate. |
| **Could not open the … adapter** | Install the adapter's driver, plug it in, check the channel, and close other programs that use it. |
| **Could not connect to the Systemcore** | Check the team number or address, that your computer is on the robot network, and that key login is set up. |
| **OK (no reply)** in the list | The encoder's data arrives, but its search reply was lost. Click **Find encoders** again. |

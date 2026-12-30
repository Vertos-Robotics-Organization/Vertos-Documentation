# Tool Functions

This page describes each part of the window, from top left to bottom right.

## CAN adapter

| Control | What it does |
| --- | --- |
| **Adapter** | How the tool reaches the bus: **PEAK PCAN-USB FD**, **Kvaser**, **Vector**, **SocketCAN (Linux)**, **Raspberry Pi (SSH)**, or **Simulated encoders (demo)** to try the tool without hardware. |
| **Channel** | Which adapter channel or interface. Hover over it for the format. |
| **Connect** / **Disconnect** | Opens or closes the connection to the bus. |

## Encoders on the bus

A list of every encoder that answered the last search, with its **ID**, **Serial (UID)** and **Status**. The serial number is unique to each encoder and never changes.

| Control | What it does |
| --- | --- |
| **Find encoders** | Searches the bus again. Use it after plugging in an encoder or changing wiring. |
| *Click an encoder* | Opens it: reads its settings and firmware version, then shows its live data. |
| **Open by ID** / **Open** | Opens the encoder with the ID you type, even if it isn't in the list. Useful to check an encoder that didn't answer the search. |

## Encoder

What the open encoder is reporting right now.

| Item | What it shows |
| --- | --- |
| **Settings line** | The encoder's **ID**, its direction (**inverted** or **not inverted**), its **zero offset** in rotations, and the state of its saved settings. The tool shows the direction but doesn't change it: robot code sets it with `setInverted()`. |
| **Absolute position** | The position in rotations, relative to the saved zero, over any number of turns. `3 turns +27.37°` is 3.0760 rotations. If the position stops being valid, the last good value stays, greyed out. |
| **Velocity** | The speed in rotations per second and RPM. |
| **Sensor angle** | The magnet's angle within one turn, before the zero offset and direction are applied. |
| **Connected** | Green while the encoder's data is arriving. |
| **Position valid** / **Velocity valid** | Green while the encoder is sending a valid position or velocity. |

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

## Zero here

| Control | What it does |
| --- | --- |
| **Zero here** | Makes the shaft's current position read **0**, now and after every power-up, and saves this zero in the encoder. Turn the shaft to where 0 should be, hold it still, then click **Zero here** and **Yes**. The position starts again within one turn of zero: whole turns counted since power-up are dropped. |

The encoder refuses **Zero here** while its supply is low or it has no valid position.

{% hint style="warning" %}
Robot code that sets the zero itself (`zeroHere()` or `setZeroOffset()`) replaces the zero set here.
{% endhint %}

## CAN ID

| Control | What it does |
| --- | --- |
| **CAN ID** | The open encoder's current ID. |
| **New ID** / **Change ID** | Gives the encoder a new ID, saved in its flash memory. See [Setting the CAN ID](setting-the-can-id.md). |
| **Blink LED** | Blinks the encoder's LED blue for about 11 seconds, to show which physical encoder it is. Changes nothing. |

## Status bar

The bottom of the window shows the result of the last action on the left, and the bus traffic on the right.

| Message | What to do |
| --- | --- |
| **No CAN traffic** | Power the encoder, and check the wiring and termination. |
| **Error frames** in the traffic | Usually missing termination, or a device on the bus at a different bit rate. |
| **Could not open the … adapter** | Install the adapter's driver, plug it in, check the channel, and close other programs that use it. |
| **No encoder answered at ID …** | The encoder has no power, its CAN wires are open or swapped, or the ID is wrong. |
| **OK (no reply)** in the list | The encoder's data arrives, but its search reply was lost. Click **Find encoders** again. |

# Tool Functions

This page describes each part of the window, from top left to bottom right.

<figure><img src="../.gitbook/assets/encoder-tool-window.png" alt="The Vertos Encoder Tool window: CAN adapter at the top, the encoder list on the left, the open encoder's data, CAN ID and Zero position boxes and faults on the right"><figcaption><p>The tool's window.</p></figcaption></figure>

## CAN adapter

<figure><img src="../.gitbook/assets/tool-connect.png" alt="The CAN adapter bar with numbered arrows to its controls"><figcaption><p><strong>1</strong> Adapter, <strong>2</strong> Team number or address, <strong>3</strong> CAN bus, <strong>4</strong> Connect / Disconnect.</p></figcaption></figure>

| Control | What it does |
| --- | --- |
| **Adapter** | How the tool reaches the bus. Pick **Systemcore (robot controller)**. |
| **Team number or address** / **CAN bus** | Which robot, and which of the SystemCore's CAN ports (**CAN S0** to **CAN S4**). |
| **Connect** / **Disconnect** | Opens or closes the connection to the bus. |

## Encoders on the bus

<figure><img src="../.gitbook/assets/tool-find-encoders.png" alt="The encoder list with arrows to Find encoders and an encoder's row"><figcaption><p><strong>1</strong> Find encoders, <strong>2</strong> an encoder: click it to open it.</p></figcaption></figure>

A list of every encoder that answered the last search, with its **ID**, **Serial (UID)** and **Status**. The serial number is unique to each encoder and never changes.

| Control | What it does |
| --- | --- |
| **Find encoders** | Searches the bus again. Use it after plugging in an encoder or changing wiring. |
| *Click an encoder* | Opens it: reads its settings and firmware version, then shows its live data. |

## Encoder

What the open encoder is reporting right now.

<figure><img src="../.gitbook/assets/tool-handshake.png" alt="The Handshake line and settings line with arrows"><figcaption><p><strong>1</strong> Handshake and firmware version, <strong>2</strong> the settings line.</p></figcaption></figure>

<figure><img src="../.gitbook/assets/tool-live-data.png" alt="The absolute position, velocity and Connected readings"><figcaption><p>Absolute position, velocity and the <strong>Connected</strong> light.</p></figcaption></figure>

| Item | What it shows |
| --- | --- |
| **Handshake** | Green when the encoder answered the tool's request for its settings. Shows its firmware version. |
| **Settings line** | The encoder's **ID**, its **zero offset** in rotations, and the state of its saved settings (**settings saved** when they're stored in the encoder). |
| **Absolute position** | The position in rotations, relative to the saved zero, over any number of turns. `3 turns +27.37°` is 3.0760 rotations. If the position stops being valid, the last good value stays, greyed out. |
| **Velocity** | The speed in rotations per second and RPM. |
| **Connected** | Green while the encoder's data is arriving. **updated … ms ago** shows the age of the newest data. |

## Faults

<figure><img src="../.gitbook/assets/tool-faults.png" alt="The Faults area with an arrow to the Clear sticky faults button"><figcaption><p>The two dots before each fault name, and <strong>1</strong> Clear sticky faults.</p></figcaption></figure>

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

<figure><img src="../.gitbook/assets/tool-can-id.png" alt="The CAN ID box with arrows to Blink LED, the New ID box and Change ID"><figcaption><p><strong>1</strong> Blink LED, <strong>2</strong> New ID, <strong>3</strong> Change ID.</p></figcaption></figure>

| Control | What it does |
| --- | --- |
| **Current ID** | The open encoder's ID. |
| **Blink LED** | Blinks the encoder's LED blue for about 11 seconds, to show which physical encoder it is. Changes nothing. |
| **New ID** / **Change ID** | Gives the encoder a new ID, saved in its flash memory. See [Setting the CAN ID](setting-the-can-id.md). |

## Zero position

<figure><img src="../.gitbook/assets/tool-zero-here.png" alt="The Zero position box with an arrow to the Zero here button"><figcaption><p><strong>1</strong> Zero here.</p></figcaption></figure>

| Control | What it does |
| --- | --- |
| **Zero here** | Makes the shaft's current position read **0**, and saves this zero in the encoder. Turn the shaft to where 0 should be, hold it still, then click **Zero here** and **Yes**. Whole turns counted so far are dropped too. |

The encoder refuses **Zero here** while its supply is low or it has no valid position.

{% hint style="warning" %}
Robot code that sets the zero itself (`zeroHere()` or `setZeroOffset()`) replaces the zero set here.
{% endhint %}

## Factory reset

<figure><img src="../.gitbook/assets/tool-factory-reset.png" alt="The Factory reset button under the Zero position box, with an arrow to it"><figcaption><p><strong>1</strong> Factory reset, under the <strong>Zero position</strong> box.</p></figcaption></figure>

| Control | What it does |
| --- | --- |
| **Factory reset...** | Restores the open encoder's factory settings: **ID 0** and **zero offset 0**. The tool shows the encoder's ID and serial number and asks first. The encoder then restarts, and the tool opens it at ID 0. |

After a factory reset the whole turns are gone: the position starts over within half a turn of the zero, and **Position lost** is on. Robot code that used the old ID needs ID 0, or give the encoder a new ID with **Change ID**.

The tool won't reset an encoder when:

* **Its serial number isn't known.** The reset names the encoder by its serial number. Click **Find encoders**, then try again.
* **More than one encoder has its ID.** It isn't clear which one to reset. Disconnect all but one, then click **Find encoders**.
* **Another encoder already has ID 0.** Two encoders would end up on ID 0. Give the other encoder a new ID first, or disconnect it.

The encoder itself refuses while its supply is low.

{% hint style="warning" %}
Keep the shaft still while the encoder saves, and home the mechanism afterwards.
{% endhint %}

## Status bar

The bottom of the window shows the result of the last action on the left, and the bus traffic on the right.

<figure><img src="../.gitbook/assets/tool-status-bar.png" alt="The status bar with arrows to the last action's result on the left and the bus traffic on the right"><figcaption><p><strong>1</strong> The result of the last action, <strong>2</strong> the bus traffic.</p></figcaption></figure>

| Message | What to do |
| --- | --- |
| **No CAN traffic** | Power the encoder, and check the wiring and termination. |
| **Error frames** in the traffic | Usually missing termination, or a device on the bus at a different bit rate. |
| **Could not connect to the Systemcore** | Check the team number or address, that your computer is on the robot network, and that key login is set up. |
| **OK (no reply)** in the list | The encoder's data arrives, but its search reply was lost. Click **Find encoders** again. |

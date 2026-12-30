# Faults and LED Colors

The encoder reports eight faults in every telemetry frame (every 10 ms). Each fault has two states:

* **Active:** the condition is present now. Read it with `isPositionLost()`, `isMagnetFault()` and the other plain fault getters.
* **Sticky:** the condition happened at some point since the encoder booted or its faults were last cleared. Read it with `isStickyPositionLost()` and the other `isSticky...()` getters. A sticky fault stays set after the condition goes away, so short problems aren't missed. `clearStickyFaults()` clears it.

## Fault guide

**A fault's status light blinks when the fault is triggered.** Each active fault blinks the LED in its color below; the LED never stays solid for a fault. A fault that lasts only a moment still blinks once, so short problems are visible too. See [LED patterns](#led-patterns) for the timing.

| Fault | LED color (blinks) | Getters (active / sticky) | What it means | What to do |
| --- | --- | --- | --- | --- |
| **Boot** | White | `isBootFault()` / `isStickyBootFault()` | **Sticky:** the encoder restarted (set at every boot). **Active:** its stored settings are unusable, so factory defaults are in use, or the last save failed. | Sticky after a power-up is normal. If it is active, save a setting again (for example `setCanId` or `zeroHere`) with a good supply. |
| **Position lost** | Yellow | `isPositionLost()` / `isStickyPositionLost()` | The whole-turn count can't be vouched for. Set at every restart (a reset, or a complete power loss with no +5 V and no battery). Not set when the encoder only switches to battery mode after losing +5 V: it keeps counting turns there. Also set at once if turn tracking fails (a missed or impossible latch step, the latches disagreeing with the sensor, or the magnet drifting). The single-turn angle is always correct. | Home the mechanism, then call `clearStickyFaults()` or `acceptReference()`. Don't call them automatically at startup: after a complete power loss the whole turns are gone. After a tracking failure or magnet drift the encoder refuses to accept: restart it (cycle power), and check the magnet. |
| **Undervoltage** | Orange | `isUndervoltage()` / `isStickyUndervoltage()` | Supply low: the encoder's internal logic supply (VDD) fell below about 2.9 V, the sensor reported undervoltage, or +5 V dropped out briefly (stays active for 100 ms after). Sticky also after a brownout reset. While it is active, the encoder refuses settings changes. | Check the +5 V supply and the power wiring. |
| **Magnet** | Magenta | `isMagnetFault()` / `isStickyMagnetFault()` | The sensor reports a weak magnetic field: the magnet is too far from the sensor, or missing. | Check the magnet, its type and its distance from the sensor. |
| **Overspeed** | Cyan | `isOverspeed()` / `isStickyOverspeed()` | The shaft is turning at 8,000 RPM or faster (clears below 7,200 RPM), or the sensor flagged its own speed warning. Above about 10,000 RPM, counting is not guaranteed. | Keep the shaft below 8,000 RPM. |
| **CAN link** | Red | `isCanLinkFault()` / `isStickyCanLinkFault()` | **Encoder:** it heard nothing on CAN for 100 ms after the link had worked. **Library:** also active while no telemetry has arrived for 100 ms (never seen, or gone silent). | Check the CAN wiring, the termination and the encoder's power, and that the CAN ID matches. |
| **CAN degraded** | No color (sticky only) | none / `isStickyCanDegraded()` | 10 or more CAN errors in one second while the link was up. It describes an event, so it is never active. | Check the wiring, termination and stub lengths. A correctly wired bus never shows it. |
| **Sensor** | Green | `isSensorFault()` / `isStickySensorFault()` | The last sensor reading failed (no reply or a bad checksum). That frame has no position, and the getters keep the last good value. | An occasional one is harmless. Frequent ones point to a sensor or board problem. |

## LED patterns

The LED shows the active faults while the encoder has +5 V power. On battery power it stays dark to save the battery.

* **Fault cycle:** each active fault blinks once in its color (0.3 s on, 0.3 s off), in the order of the table above. Then the LED stays dark for 1.2 s and the cycle repeats. With Position lost and CAN link both active, for example: yellow, red, pause.
* **No faults:** the LED is dark.
* **Identify:** `identify()` (or **Blink LED** in the Vertos Encoder Tool) blinks the LED **blue**: six groups of three flashes, about 11 seconds. Identify takes over the LED while it runs; blue is never a fault color.

{% hint style="info" %}
A freshly powered or reset encoder blinks **yellow** (Position lost) until the position is accepted. **Don't accept it automatically at startup.** After a reset the whole turns are kept, but after a complete power loss (no +5 V and no battery) they are gone, and the robot can't tell which happened. Call `clearStickyFaults()` or `acceptReference()` after homing the mechanism. The only exception is a mechanism whose whole travel stays within half a rotation of the zero: there the position is right either way.
{% endhint %}

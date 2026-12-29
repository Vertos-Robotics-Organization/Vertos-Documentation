# Multi Turn Encoder

The Vertos Multi Turn Encoder is an absolute magnetic encoder on CAN FD. It reports the shaft position over any number of turns, at 2,097,152 counts (21 bits) per rotation. It also reports velocity, the raw single-turn angle, and a set of faults. With a battery fitted, it keeps counting turns while the robot is off.

This page covers:

1. [Installing the vendor dependency](#1-installing-the-vendor-dependency)
2. [Quick start: reading the position in Elastic](#2-quick-start-reading-the-position-in-elastic)
3. [Getter reference](#3-getter-reference)
4. [Faults and LED colors](#4-faults-and-led-colors)

## 1. Installing the vendor dependency

The Java and C++ libraries are published on GitHub, in the [Vertos-Maven repository](https://github.com/Vertos-Robotics-Organization/Vertos-Maven).

{% hint style="warning" %}
The vendor dependency targets **WPILib 2027** (2027.0.0-alpha-8, installed by the WPILib 2027 alpha 7 installer). Your robot project must use the same WPILib release, so its `build.gradle` needs `id "org.wpilib.GradleRIO" version "2027.0.0-alpha-8"`.
{% endhint %}

**1. Open your robot project in WPILib VS Code.**

**2. Open the Vendor Libraries manager.** Press **Ctrl+Shift+P**, then search for and select **WPILib: Manage Vendor Libraries**.

**3. Install from the online link.** Select **Install new library (online)**, paste this URL and press **Enter**:

```
https://vertos-robotics-organization.github.io/Vertos-Maven/VertosEncoder.json
```

**4. Check the installation.** Your project's `vendordeps` folder now has `VertosEncoder.json`. The next build downloads the library.

**Updating later:** run **WPILib: Manage Vendor Libraries**, then **Check for updates (online)**.

## 2. Quick start: reading the position in Elastic

This example reads the encoder's multi-turn position with `getAbsolutePosition()` and shows it in Elastic.

**Before you start**

* The encoder is wired to the robot's CAN bus (the SystemCore's CAN bus 0) and powered.
* You know its CAN ID. New encoders ship with ID **0**. Use the Vertos Encoder Tool to change it if two encoders share a bus.

### Robot.java

```java
package frc.robot;

import com.vertos.encoder.VertosEncoder;
import org.wpilib.framework.TimedRobot;
import org.wpilib.telemetry.Telemetry;

public class Robot extends TimedRobot {
  // CAN ID 0 is the factory default. Change it to match your encoder.
  private final VertosEncoder encoder = new VertosEncoder(0);

  @Override
  public void robotPeriodic() {
    // Multi-turn position in rotations, relative to the saved zero.
    Telemetry.log("Encoder/Position (rot)", encoder.getAbsolutePosition());
  }
}
```

### Code breakdown

1. **Import the library.** `import com.vertos.encoder.VertosEncoder;`
2. **Create the encoder.** `new VertosEncoder(0)` opens the encoder with CAN ID 0 on CAN bus 0. Make one `VertosEncoder` per encoder, once, as a field. Don't create it inside a periodic method.
3. **Read the position.** `encoder.getAbsolutePosition()` returns the position in rotations: within −0.5 to 0.5 at power-up, then continuous over any number of turns. No update call is needed, because the getters read new CAN frames themselves. The encoder sends a new position every 10 ms.
4. **Publish it.** `Telemetry.log(...)` publishes the value to NetworkTables under `/Telemetry/Encoder/Position (rot)`.

{% hint style="info" %}
WPILib 2027 replaced `SmartDashboard` with `Telemetry.log`, which publishes under `/Telemetry` instead of `/SmartDashboard`.
{% endhint %}

### View it in Elastic

1. **Deploy** the code to the robot (**WPILib: Deploy Robot Code**).
2. **Open Elastic** (**WPILib: Start Tool**, then **Elastic**).
3. **Connect.** In Elastic's settings, enter your team number. The connection indicator turns green once Elastic reaches the robot.
4. **Add the widget.** Click **Add Widget**, open **Telemetry**, then **Encoder**, and drag **Position (rot)** onto the dashboard. Right-click the widget to show it as a **Graph** instead of a number.
5. **Turn the shaft.** The value counts up in one direction and down in the other, by 1.0 per full turn, and keeps counting past one turn.

**Result:** Elastic shows a live widget **Position (rot)** that follows the shaft, by 1.0 per turn.

{% hint style="info" %}
**Position lost** is set every time the encoder powers up. The position is still published and still follows the shaft. The fault means the encoder can't vouch for the whole-turn count, because it doesn't know whether the shaft turned while it was off. See [Faults and LED colors](#4-faults-and-led-colors).
{% endhint %}

## 3. Getter reference

All getters are on `VertosEncoder`.

* **Units:** plain getters use rotations and rotations per second. Each also has a `...Radians()` and a `...Degrees()` form, for example `getAbsolutePositionDegrees()`.
* **Last good value:** each getter returns the last good value. A disconnected encoder, or one reporting an invalid position, leaves the previous value in place. Before the first value arrives, getters return `NaN`.
* **Is it current?** Use `isConnected()` and `isPositionValid()` to check whether a value is current.

### Position and angle

| Method | Returns |
| --- | --- |
| `getAbsolutePosition()` | Multi-turn position in rotations, relative to the saved zero. Within −0.5 to 0.5 at power-up, then continuous over any number of turns. |
| `getAbsolutePositionRadians()`, `getAbsolutePositionDegrees()` | The same in radians or degrees. |
| `getAngle()` | Single-turn angle in rotations, 0 up to (but not including) 1. Zero offset and direction applied, so it reads 0 at the saved zero. |
| `getAngleRadians()`, `getAngleDegrees()` | The same, 0 to 2π or 0 to 360. |
| `getRawAngle()` | Raw sensor angle in rotations (0 to 1), before the zero offset and direction. `NaN` if unavailable. |
| `getRawAngleRadians()`, `getRawAngleDegrees()` | The same in radians or degrees. |

### Velocity

| Method | Returns |
| --- | --- |
| `getVelocity()` | Velocity in rotations per second. |
| `getVelocityRadiansPerSecond()`, `getVelocityDegreesPerSecond()` | The same in radians or degrees per second. |

### Connection and validity

| Method | Returns |
| --- | --- |
| `isConnected()` | `true` if telemetry arrived within the last 100 ms. |
| `isPositionValid()` | `true` if the newest telemetry is current and carries a valid position. |
| `isVelocityValid()` | `true` if the newest telemetry is current and carries a valid velocity. |
| `hasLostConnection()` | `true` if the encoder was connected and then went silent at some point. Stays set until `clearStickyFaults()`. |
| `getDropoutCount()` | How many times the connection was lost since the robot program started. |

### Timestamps

| Method | Returns |
| --- | --- |
| `getPositionTimestampMicros()` | When the current position was received, in microseconds on WPILib's clock. 0 before the first. |
| `getTimestampMicros()` | When the newest telemetry frame was received. 0 before the first. |

### Faults

| Method | Returns |
| --- | --- |
| `isBootFault()`, `isPositionLost()`, `isUndervoltage()`, `isMagnetFault()`, `isOverspeed()`, `isCanLinkFault()`, `isSensorFault()` | `true` while that fault is active now. |
| `isStickyBootFault()`, `isStickyPositionLost()`, `isStickyUndervoltage()`, `isStickyMagnetFault()`, `isStickyOverspeed()`, `isStickyCanLinkFault()`, `isStickyCanDegraded()`, `isStickySensorFault()` | `true` if that fault happened since the encoder booted or its faults were last cleared. |

### Raw frames, configuration and diagnostics

| Method | Returns |
| --- | --- |
| `getTelemetry()` | `Optional` with the newest telemetry frame exactly as sent: flags, fault words, position and velocity in counts, and the raw angle. |
| `getConfig()` | `Optional` with the encoder's CAN ID, zero offset, direction and firmware version (`firmwareVersion()`). Arrives after `requestConfig()` and after every settings change. |
| `getDeviceId()` | The CAN ID this object talks to. |
| `getSource()` | Which CAN bus or interface it uses, for example `CAN bus 0`. |
| `getCanErrorCount()` | CAN errors seen by the library: failed reads or writes, refused commands. |
| `getLastCanError()` | The most recent CAN error as text. Empty if there has been none. |

### Commands

Commands never block. Each one returns a `Request`, which completes when the encoder acknowledges it. Check `request.succeeded()` in a later loop, or ignore it. Settings are saved in the encoder, so change them with the shaft stopped, not every loop.

| Method | Does |
| --- | --- |
| `clearStickyFaults()` | Accepts the current position, then clears the sticky faults. This clears **Position lost** too, when the encoder allows it. |
| `acceptReference()` | Accepts the current position only (clears **Position lost**). |
| `zeroHere()` | Saves the current angle as the zero: the position reads 0 here, now and after every power-up. |
| `setZeroOffset(rotations)` | Saves a zero offset. Only the part within one turn matters. |
| `setInverted(inverted)` | Saves the counting direction. |
| `setCanId(newId)` | Changes the encoder's CAN ID (0 to 63). The library follows it to the new ID. |
| `identify()` | Blinks the encoder's LED blue, to find it on the robot. |
| `requestConfig()` | Asks for the configuration and firmware version; `getConfig()` then has it. |

## 4. Faults and LED colors

The encoder reports eight faults in every telemetry frame (every 10 ms). Each fault has two states:

* **Active:** the condition is present now. Read it with `isPositionLost()`, `isMagnetFault()` and the other plain fault getters.
* **Sticky:** the condition happened at some point since the encoder booted or its faults were last cleared. Read it with `isStickyPositionLost()` and the other `isSticky...()` getters. A sticky fault stays set after the condition goes away, so short problems aren't missed. `clearStickyFaults()` clears it.

### Fault guide

| Fault | LED color | Getters (active / sticky) | What it means | What to do |
| --- | --- | --- | --- | --- |
| **Boot** | White | `isBootFault()` / `isStickyBootFault()` | **Sticky:** the encoder restarted (set at every boot). **Active:** its stored settings are unusable, so factory defaults are in use, or the last save failed. | Sticky after a power-up is normal. If it is active, save a setting again (for example `setCanId` or `zeroHere`) with a good supply. |
| **Position lost** | Yellow | `isPositionLost()` / `isStickyPositionLost()` | The whole-turn count can't be vouched for. Set at every power-up, and at once if turn tracking fails (a missed or impossible latch step, the latches disagreeing with the sensor, or the magnet drifting). The single-turn angle is always correct. | After a power-up, call `clearStickyFaults()` or `acceptReference()` once the robot trusts the position, for example after homing. After a tracking failure or magnet drift the encoder refuses to accept: restart it (cycle power), and check the magnet. |
| **Undervoltage** | Orange | `isUndervoltage()` / `isStickyUndervoltage()` | Supply low: the encoder's internal logic supply (VDD) fell below about 2.9 V, the sensor reported undervoltage, or +5 V dropped out briefly (stays active for 100 ms after). Sticky also after a brownout reset. While it is active, the encoder refuses settings changes. | Check the +5 V supply and the power wiring. |
| **Magnet** | Magenta | `isMagnetFault()` / `isStickyMagnetFault()` | The sensor reports a weak magnetic field: the magnet is too far from the sensor, or missing. | Check the magnet, its type and its distance from the sensor. |
| **Overspeed** | Cyan | `isOverspeed()` / `isStickyOverspeed()` | The shaft is turning at 8,000 RPM or faster (clears below 7,200 RPM), or the sensor flagged its own speed warning. Above about 10,000 RPM, counting is not guaranteed. | Keep the shaft below 8,000 RPM. |
| **CAN link** | Red | `isCanLinkFault()` / `isStickyCanLinkFault()` | **Encoder:** it heard nothing on CAN for 100 ms after the link had worked. **Library:** also active while no telemetry has arrived for 100 ms (never seen, or gone silent). | Check the CAN wiring, the termination and the encoder's power, and that the CAN ID matches. |
| **CAN degraded** | No color (sticky only) | none / `isStickyCanDegraded()` | 10 or more CAN errors in one second while the link was up. It describes an event, so it is never active. | Check the wiring, termination and stub lengths. A correctly wired bus never shows it. |
| **Sensor** | Green | `isSensorFault()` / `isStickySensorFault()` | The last sensor reading failed (no reply or a bad checksum). That frame has no position, and the getters keep the last good value. | An occasional one is harmless. Frequent ones point to a sensor or board problem. |

### LED patterns

The LED shows the active faults while the encoder has +5 V power. On battery power it stays dark to save the battery.

* **Fault cycle:** each active fault flashes once in its color (0.3 s on, 0.3 s off), in the order of the table above. Then the LED stays dark for 1.2 s and the cycle repeats. With Position lost and CAN link both active, for example: yellow, red, pause.
* **No faults:** the LED is dark.
* **Identify:** `identify()` (or **Blink LED** in the Vertos Encoder Tool) blinks the LED **blue**: six groups of three flashes, about 11 seconds. Identify takes over the LED while it runs; blue is never a fault color.

{% hint style="info" %}
A freshly powered encoder flashes **yellow** (Position lost) until the position is accepted. Calling `clearStickyFaults()` once at startup, or after homing, stops it.
{% endhint %}

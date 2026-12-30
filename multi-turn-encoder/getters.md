# Getter Reference

All getters are on `VertosEncoder`.

* **Units:** every position and velocity getter comes in rotations, radians and degrees, and the unit is in the method name, for example `getAbsolutePositionRotations()`, `getAbsolutePositionRadians()` and `getAbsolutePositionDegrees()`.
* **Last good value:** each getter returns the last good value. A disconnected encoder, or one reporting an invalid position, leaves the previous value in place. Before the first value arrives, getters return `NaN`.
* **Is it current?** Use `isConnected()` and `isPositionValid()` to check whether a value is current.

## Position and velocity

| Value | Rotations | Radians | Degrees |
| --- | --- | --- | --- |
| **Absolute position:** multi-turn, relative to the saved zero, continuous over any number of turns. Losing external +5 V doesn't lose it: the encoder switches to battery mode and keeps counting. It starts within ±0.5 rotation only after a complete power loss (no +5 V and no battery), on a new encoder, or after a factory reset (see [Keeping the position](README.md#keeping-the-position)). | `getAbsolutePositionRotations()` | `getAbsolutePositionRadians()` | `getAbsolutePositionDegrees()` |
| **Single-turn angle:** the position within one turn, 0 up to (but not including) one full turn. Zero offset and direction applied, so it reads 0 at the saved zero. | `getSingleTurnRotations()` (0 to 1) | `getSingleTurnRadians()` (0 to 2π) | `getSingleTurnDegrees()` (0 to 360) |
| **Velocity** | `getVelocityRotationsPerSecond()` | `getVelocityRadiansPerSecond()` | `getVelocityDegreesPerSecond()` |

One rotation is 2π radians or 360 degrees; all three forms read the same value, so pick the unit your code uses.

## Connection and validity

| Method | Returns |
| --- | --- |
| `isConnected()` | `true` if telemetry arrived within the last 100 ms. |
| `isPositionValid()` | `true` if the newest telemetry is current and carries a valid position. |
| `isVelocityValid()` | `true` if the newest telemetry is current and carries a valid velocity. |
| `hasLostConnection()` | `true` if the encoder was connected and then went silent at some point. Stays set until `clearStickyFaults()`. |
| `getDropoutCount()` | How many times the connection was lost since the robot program started. |

## Timestamps

| Method | Returns |
| --- | --- |
| `getPositionTimestampMicros()` | When the current position was received, in microseconds on WPILib's clock. 0 before the first. |
| `getTimestampMicros()` | When the newest telemetry frame was received. 0 before the first. |

## Faults

| Method | Returns |
| --- | --- |
| `isBootFault()`, `isPositionLost()`, `isUndervoltage()`, `isMagnetFault()`, `isOverspeed()`, `isCanLinkFault()`, `isSensorFault()` | `true` while that fault is active now. |
| `isStickyBootFault()`, `isStickyPositionLost()`, `isStickyUndervoltage()`, `isStickyMagnetFault()`, `isStickyOverspeed()`, `isStickyCanLinkFault()`, `isStickyCanDegraded()`, `isStickySensorFault()` | `true` if that fault happened since the encoder booted or its faults were last cleared. |

## Raw frames, configuration and diagnostics

| Method | Returns |
| --- | --- |
| `getTelemetry()` | `Optional` with the newest telemetry frame exactly as sent: flags, fault words, and position and velocity in counts. |
| `getConfig()` | `Optional` with the encoder's CAN ID, zero offset, direction and firmware version (`firmwareVersion()`). Arrives after `requestConfig()` and after every settings change. |
| `getDeviceId()` | The CAN ID this object talks to. |
| `getSource()` | Which CAN bus or interface it uses, for example `CAN bus 0`. |
| `getCanErrorCount()` | CAN errors seen by the library: failed reads or writes, refused commands. |
| `getLastCanError()` | The most recent CAN error as text. Empty if there has been none. |

## Commands

Commands never block. Each one returns a `Request`, which completes when the encoder acknowledges it. Check `request.succeeded()` in a later loop, or ignore it. Settings are saved in the encoder, so change them with the shaft stopped, not every loop.

| Method | Does |
| --- | --- |
| `clearStickyFaults()` | Accepts the current position, then clears the sticky faults. This clears **Position lost** too, when the encoder allows it. |
| `acceptReference()` | Accepts the current position only (clears **Position lost**). |
| `zeroHere()` | Makes the current position 0 and saves it. Whole turns are dropped too. |
| `setZeroOffset(rotations)` | Saves a zero offset. Only the part within one turn matters. A new offset drops the whole turns: the position starts over within ±0.5 rotation of the new zero. Sending the offset already in use keeps them. |
| `setInverted(inverted)` | Saves the counting direction. |
| `setCanId(newId)` | Changes the encoder's CAN ID (0 to 63). The library follows it to the new ID. |
| `identify()` | Blinks the encoder's LED blue, to find it on the robot. |
| `requestConfig()` | Asks for the configuration and firmware version; `getConfig()` then has it. |

For what each fault means, see [Faults and LED Colors](faults.md).

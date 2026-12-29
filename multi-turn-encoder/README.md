# Java Quick Start

The Vertos Multi Turn Encoder is an absolute magnetic encoder on CAN FD. It reports the shaft position over any number of turns, at 2,097,152 counts (21 bits) per rotation. It also reports velocity, the raw single-turn angle, and a set of faults. With a battery fitted, it keeps counting turns while the robot is off.

This page covers:

1. [Installing the vendor dependency](#1-installing-the-vendor-dependency)
2. [Quick start: reading the position in Elastic](#2-quick-start-reading-the-position-in-elastic)

For the other getters and commands, see [Getter Reference](getters.md). For what each fault and LED color means, see [Faults and LED Colors](faults.md).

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

This example reads the encoder's multi-turn position with `getAbsolutePositionRotations()` and shows it in Elastic.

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
    Telemetry.log("Encoder/Position (rot)", encoder.getAbsolutePositionRotations());
  }
}
```

### Code breakdown

1. **Import the library.** `import com.vertos.encoder.VertosEncoder;`
2. **Create the encoder.** `new VertosEncoder(0)` opens the encoder with CAN ID 0 on CAN bus 0. Make one `VertosEncoder` per encoder, once, as a field. Don't create it inside a periodic method.
3. **Read the position.** `encoder.getAbsolutePositionRotations()` returns the position in rotations: within −0.5 to 0.5 at power-up, then continuous over any number of turns. No update call is needed, because the getters read new CAN frames themselves. The encoder sends a new position every 10 ms.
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
**Position lost** is set every time the encoder powers up. The position is still published and still follows the shaft. The fault means the encoder can't vouch for the whole-turn count, because it doesn't know whether the shaft turned while it was off. See [Faults and LED colors](faults.md).
{% endhint %}

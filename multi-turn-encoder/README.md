# Java Quick Start

The Vertos Multi Turn Encoder is an absolute magnetic encoder on CAN FD. It reports the shaft position over any number of turns, at 2,097,152 counts (21 bits) per rotation. It also reports velocity, the raw single-turn angle, and a set of faults.

This page covers:

1. [Installing the vendor dependency](#1-installing-the-vendor-dependency)
2. [Quick start: reading the position in Elastic](#2-quick-start-reading-the-position-in-elastic)

For the other getters and commands, see [Getter Reference](getters.md). For what each fault and LED color means, see [Faults and LED Colors](faults.md).

## 1. Installing the vendor dependency

The Java and C++ libraries are published on GitHub, in the [Vertos-Maven repository](https://github.com/Vertos-Robotics-Organization/Vertos-Maven).

{% hint style="warning" %}
The vendor dependency targets **WPILib 2027 beta 1**. Your robot project must use the same WPILib release, so its `build.gradle` needs `id "org.wpilib.GradleRIO" version "2027.1-1.0-beta"`.
{% endhint %}

**1. Open your robot project in WPILib VS Code.**

**2. Open the Vendor Libraries manager.** Press **Ctrl+Shift+P**, then search for and select **WPILib: Manage Vendor Libraries**.

<figure><img src="../.gitbook/assets/manage-vendor-libraries.png" alt="The VS Code command palette with WPILib: Manage Vendor Libraries highlighted"><figcaption><p>Select <strong>WPILib: Manage Vendor Libraries</strong>.</p></figcaption></figure>

**3. Install from the online link.** In the menu that opens, select **Install new libraries (online)**.

<figure><img src="../.gitbook/assets/install-new-libraries-online.png" alt="The Vendor Libraries menu with Install new libraries (online) at the bottom"><figcaption><p>Select <strong>Install new libraries (online)</strong>.</p></figcaption></figure>

Then paste this URL into the box and press **Enter**:

```
https://vertos-robotics-organization.github.io/Vertos-Maven/VertosEncoder.json
```

<figure><img src="../.gitbook/assets/paste-vendordep-url.png" alt="The vendor file URL box with the VertosEncoder.json URL pasted in"><figcaption><p>Paste the URL, then press <strong>Enter</strong>.</p></figcaption></figure>

**4. Check the installation.** Your project's `vendordeps` folder now has `VertosEncoder.json`. The next build downloads the library.

<figure><img src="../.gitbook/assets/vendordeps-folder.png" alt="The project's vendordeps folder in VS Code, containing VertosEncoder.json"><figcaption><p><code>VertosEncoder.json</code> in the <code>vendordeps</code> folder.</p></figcaption></figure>

**Updating later:** run **WPILib: Manage Vendor Libraries**, then **Check for updates (online)**.

<figure><img src="../.gitbook/assets/check-for-updates-online.png" alt="The Vendor Libraries menu with Check for updates (online) highlighted"><figcaption><p>To update later, select <strong>Check for updates (online)</strong>.</p></figcaption></figure>

## 2. Quick start: reading the position in Elastic

This example reads the encoder's multi-turn position with `getAbsolutePositionRotations()` and shows it in Elastic.

**Before you start**

* The encoder is wired to the robot's CAN bus (the SystemCore's CAN bus 0) and powered.
* You know its CAN ID. New encoders ship with ID **0**. Use the Vertos Encoder Tool to change it if two encoders share a bus.

### Set the CAN bus to CAN FD

The encoder uses CAN FD, but the SystemCore starts every CAN bus in classic CAN. Set the bus your encoder is on to `CANBusMode.FD_5M` in the `Robot` constructor. This example uses **CAN S0** (CAN bus 0):

```java
RobotController.setCANBusMode(CANPort.CAN_S0, CANBusMode.FD_5M);
```

{% hint style="info" %}
**Is your encoder on a different CAN bus?** `new VertosEncoder(0)` always uses CAN S0. For another bus, use the constructor that also takes the bus number (0 to 4, for CAN S0 to CAN S4), and set the mode of that same bus. For example, for an encoder with CAN ID 0 on **CAN S1**:

```java
// As a field: CAN ID 0, CAN bus 1
private final VertosEncoder encoder = new VertosEncoder(0, 1);

// In the Robot constructor: the same bus
RobotController.setCANBusMode(CANPort.CAN_S1, CANBusMode.FD_5M);
```
{% endhint %}

### Robot.java

```java
package first.robot;

import com.vertos.encoder.VertosEncoder;
import org.wpilib.framework.TimedRobot;
import org.wpilib.hardware.bus.CANBusMode;
import org.wpilib.hardware.bus.CANPort;
import org.wpilib.system.RobotController;
import org.wpilib.telemetry.Telemetry;

public class Robot extends TimedRobot {
  // CAN ID 0 is the factory default. Change it to match your encoder.
  private final VertosEncoder encoder = new VertosEncoder(0);

  public Robot() {
    // Required: the encoder uses CAN FD, and the SystemCore starts every bus in classic CAN.
    RobotController.setCANBusMode(CANPort.CAN_S0, CANBusMode.FD_5M);
  }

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
3. **Set the CAN bus to CAN FD.** `RobotController.setCANBusMode(CANPort.CAN_S0, CANBusMode.FD_5M);` switches CAN bus 0 to CAN FD with 5 Mbit/s data. Call it once, in the `Robot` constructor, before anything on that bus is used.
4. **Read the position.** `encoder.getAbsolutePositionRotations()` returns the position in rotations, continuous over any number of turns. **Losing the external power source doesn't lose it:** with the backup battery fitted, the encoder switches to battery mode and keeps counting turns. No update call is needed, because the getters read new CAN frames themselves. The encoder sends a new position every 10 ms.
5. **Publish it.** `Telemetry.log(...)` publishes the value to NetworkTables under `/Telemetry/Encoder/Position (rot)`.

{% hint style="warning" %}
**The robot code must set the CAN bus mode every time it starts.** The SystemCore goes back to classic CAN at every boot, and the encoder can't be heard in that mode. If the encoder is not found and the mode is wrong, the library puts a warning on the Driver Station.

The mode applies to the whole bus and interrupts every device on it while it changes, so set it only at startup.
{% endhint %}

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

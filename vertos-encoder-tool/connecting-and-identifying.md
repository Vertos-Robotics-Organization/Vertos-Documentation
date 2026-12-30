# Connecting and Identifying an Encoder

## 1. One-time setup for the SystemCore

Skip this step if you use a PEAK or Linux adapter.

The tool logs in to the SystemCore over SSH and relays CAN frames through it. Nothing is installed on the SystemCore, and a robot program can keep running on the same bus. The tool can't type a password, so set up key login once:

**1. Make a key.** In a Windows command prompt, run the command below and press **Enter** at each question:

```
ssh-keygen
```

**2. Copy the key to the SystemCore.** Replace `robot.local` with your SystemCore's address if it's different. The password for the user `systemcore` is `systemcore`.

```
type %USERPROFILE%\.ssh\id_ed25519.pub | ssh systemcore@robot.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

**3. Check it.** `ssh systemcore@robot.local` should now log in without asking for a password. Type `exit` to leave.

{% hint style="info" %}
A VPN can block the robot network. Disconnect it, or allow local network traffic, if the tool can't reach the SystemCore.
{% endhint %}

## 2. Connect

**1. Start the tool.** Double-click `Vertos-Encoder-Tool.exe`.

**2. Choose the adapter.** In the **CAN adapter** box, pick the **Adapter**:

| Adapter | Fill in |
| --- | --- |
| **Systemcore (robot controller)** | **Team number or address:** your team number (1234 connects to `10.12.34.2`), `robot.local`, or `172.26.0.1` over USB. **CAN bus:** the port your encoders are wired to, **CAN S0** to **CAN S4**. |
| **PEAK PCAN-USB FD** | **Channel:** `PCAN_USBBUS1` for the first adapter. |
| **SocketCAN (Linux)** | **Channel:** the interface name, for example `can0`. |

<figure><img src="../.gitbook/assets/tool-connect.png" alt="The CAN adapter bar with arrows to the Adapter list, the Team number or address box, the CAN bus list and the Connect button"><figcaption><p><strong>1</strong> Adapter, <strong>2</strong> Team number or address, <strong>3</strong> CAN bus, <strong>4</strong> Connect (it reads <strong>Disconnect</strong> once connected).</p></figcaption></figure>

**3. Click Connect.** The bottom right of the window shows the bus traffic. **No CAN traffic** means the encoders aren't powered, or the wiring or termination is wrong.

## 3. Find the encoders

After connecting, the tool searches the bus. Every encoder that answers appears in **Encoders on the bus**, with its **ID**, its **Serial (UID)** and a **Status**. Click **Find encoders** to search again, for example after plugging in another encoder.

<figure><img src="../.gitbook/assets/tool-find-encoders.png" alt="The Encoders on the bus list with arrows to the Find encoders button and to an encoder's row"><figcaption><p><strong>1</strong> Find encoders searches again. <strong>2</strong> Each encoder found gets a row: click it to open the encoder.</p></figcaption></figure>

* **Duplicate ID!** in red means two or more encoders share that ID. Fix it before you change anything: see [Setting the CAN ID](setting-the-can-id.md#several-encoders-with-the-same-id).
* **An encoder is missing:** click **Find encoders** again. If it still doesn't appear, it has no power, or its CAN wires are open or swapped.

## 4. Open and identify an encoder

**1. Click an encoder in the list.** The tool reads its settings and firmware version. **Handshake** turns green and shows the firmware version. The line under it shows the encoder's **ID**, its **zero offset** and the state of its saved settings. Its position, velocity and faults then update 10 times a second.

<figure><img src="../.gitbook/assets/tool-handshake.png" alt="The top of the encoder panel with arrows to the green Handshake line with the firmware version, and to the settings line"><figcaption><p><strong>1</strong> Handshake is green and shows the firmware version. <strong>2</strong> The settings line: ID, zero offset and whether the settings are saved.</p></figcaption></figure>

**2. Click Blink LED.** The encoder's LED blinks **blue**, in six groups of three flashes, for about 11 seconds. Look for the blinking LED to see which physical encoder has this ID. Blue is never a fault color.

<figure><img src="../.gitbook/assets/tool-blink-led.png" alt="The CAN ID box with an arrow to the Blink LED button"><figcaption><p><strong>1</strong> Blink LED, in the <strong>CAN ID</strong> box.</p></figcaption></figure>

{% hint style="success" %}
Label each encoder with its ID once you've found it. It saves blinking LEDs later.
{% endhint %}

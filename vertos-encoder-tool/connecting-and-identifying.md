# Connecting and Identifying an Encoder

## 1. Connect

**1. Start the tool.** Double-click `Vertos-Encoder-Tool.exe`.

**2. Choose the adapter.** In the **CAN adapter** box, pick the **Adapter**, then check the **Channel**:

| Adapter | Channel |
| --- | --- |
| **PEAK PCAN-USB FD** | `PCAN_USBBUS1` for the first adapter. |
| **Kvaser** or **Vector** | `0` for the first channel. |
| **SocketCAN (Linux)** | The interface name, for example `can0`. |
| **Raspberry Pi (SSH)** | `[user@]host[:interface]`, for example `pi@raspberrypi.local:can_s0`. The interface defaults to `can_s0`. See [Connecting through a Linux computer](#connecting-through-a-linux-computer). |

**3. Click Connect.** The bottom right of the window shows the bus traffic. **No CAN traffic** means the encoders aren't powered, or the wiring or termination is wrong.

## 2. Find the encoders

After connecting, the tool searches the bus. Every encoder that answers appears in **Encoders on the bus**, with its **ID**, its **Serial (UID)** and a **Status**. Click **Find encoders** to search again, for example after plugging in another encoder.

* **Duplicate ID!** in red means two or more encoders share that ID. Fix it before you change anything: see [Setting the CAN ID](setting-the-can-id.md#several-encoders-with-the-same-id).
* **An encoder is missing:** type its ID under **Open by ID** and click **Open**. **No encoder answered** means it has no power, its CAN wires are open or swapped, or the ID is wrong.

## 3. Open and identify an encoder

**1. Click an encoder in the list** (or open it by ID). The tool reads its settings and firmware version. The line under the encoder's name shows its **ID**, its direction (**inverted** or **not inverted**), its **zero offset** and the state of its saved settings. Its position, velocity and faults then update 10 times a second.

**2. Click Blink LED.** The encoder's LED blinks **blue**, in six groups of three flashes, for about 11 seconds. Look for the blinking LED to see which physical encoder has this ID. Blue is never a fault color.

{% hint style="success" %}
Label each encoder with its ID once you've found it. It saves blinking LEDs later.
{% endhint %}

## Connecting through a Linux computer

With **Raspberry Pi (SSH)**, the CAN adapter is on a Linux computer, such as a Raspberry Pi, and your computer reaches it over the network. The tool logs in over SSH and relays CAN frames through it. Nothing is installed on the Linux computer.

**1. Set up key login once.** The tool can't type a password. In a Windows command prompt, run `ssh-keygen` and press **Enter** at each question. Then add the new key to the Linux computer, replacing `pi@raspberrypi.local` with your own user and address:

```
type %USERPROFILE%\.ssh\id_ed25519.pub | ssh pi@raspberrypi.local "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

`ssh pi@raspberrypi.local` should now log in without asking for a password.

**2. Bring the CAN interface up as CAN FD** on the Linux computer:

```
sudo ip link set can_s0 type can bitrate 1000000 dbitrate 8000000 fd on restart-ms 100
sudo ip link set can_s0 up
```

{% hint style="info" %}
A VPN can block local addresses. Disconnect it, or allow local network traffic, if the tool can't reach the Linux computer.
{% endhint %}

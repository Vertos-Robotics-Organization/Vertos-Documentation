# Setting the CAN ID

Every encoder on a CAN bus needs its own ID, from **0 to 63**. New encoders ship with ID **0**. The ID is written to the encoder's flash memory, so it stays after the power is off.

## Change the ID

**1. Connect and open the encoder.** See [Connecting and Identifying an Encoder](connecting-and-identifying.md). Click **Blink LED** to make sure it's the right one.

**2. Enter the new ID.** In the **CAN ID** box, type the ID in **New ID**, or pick it with the arrows.

**3. Click Change ID, then Yes.** Keep the shaft still while the encoder saves.

<figure><img src="../.gitbook/assets/tool-change-id.png" alt="The CAN ID box with arrows to the New ID box and the Change ID button"><figcaption><p><strong>1</strong> Type the new ID here. <strong>2</strong> Then click <strong>Change ID</strong>.</p></figcaption></figure>

The tool then opens the encoder at its new ID, and the list shows the new ID.

{% hint style="warning" %}
**Update your robot code.** Robot code that used the old ID must use the new one: for example `new VertosEncoder(5)` for ID 5.
{% endhint %}

The tool won't change the ID when:

* **The ID is already used** by another encoder on the bus. Choose a free one.
* **The encoder already has that ID.**
* **Two encoders share the selected ID.** Both would change. See below.
* **The encoder's supply is low** (the Undervoltage fault is active). Check the +5 V supply, then try again.

If the encoder confirms the change but doesn't answer at the new ID yet, the tool says so. Click **Find encoders** to check.

## Several encoders with the same ID

New encoders all have ID 0, so plugging in several at once shows **Duplicate ID!** in red. A command for that ID would reach all of them, so the tool refuses to change them. Give them IDs one at a time:

1. Connect **only one** of the encoders to the bus.
2. Click **Find encoders**, open it, and give it a free ID.
3. Connect the next encoder, and repeat until every encoder has its own ID.

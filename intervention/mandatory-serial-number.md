---
description: "Scan the serial number of each item that your company marks as mandatory, before you finish the intervention."
---

# Scan the Mandatory Serial Numbers

## Overview

Your company can decide that the serial number of an item is **mandatory**. The app marks the field with a red asterisk (*). It does not let you finish the intervention until the serial number of each mandatory item is recorded. The rule can be different for each product: a product can require a serial number while another product does not.

## Before you begin

* You have started the intervention. See [Start an Intervention](start-an-intervention.md).
* Your administrator has set the serial numbers as mandatory. See [Mandatory Serial Number Setup](../configuration/mandatory-serial-number-setup.md).
* You have logged out and logged in again after your administrator changed the setting.
* The app is allowed to use the camera of your device.

## Recognize a mandatory serial number

1. On the **Intervention** page, tap **Items**, then tap an item.
2. On the **Details** page, look at the **Serial number** field.
   * A red asterisk (*) after the label means that the serial number is mandatory.
   * No asterisk means that you can finish the intervention without it.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-serial-required.png" alt="Mandatory serial number" width="300"><figcaption><p>Serial number with an asterisk: mandatory</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-serial-optional.png" alt="Optional serial number" width="300"><figcaption><p>Serial number without an asterisk: optional</p></figcaption></figure>

## Record the serial number

1. Tap the scan button at the right of the **Serial number** field.
2. Point the camera at the barcode or the QR code. The title of the camera shows the name of the item, for example **Scan : Hammer**.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-camera.png" alt="Scan the serial number" width="300"><figcaption><p>Scan the serial number</p></figcaption></figure>

3. When the code is read, the **Details** page shows it in the **Serial number** field, with a red delete button at its right.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-scanned.png" alt="Serial number recorded" width="300"><figcaption><p>Serial number recorded</p></figcaption></figure>

To type the number instead, or to scan a restricted code, see [Scan or Enter a Serial Number](scan-a-serial-number.md) and [Accept Only Valid Scan Codes](valid-scan-codes.md).

## If a serial number is missing

1. On the **Intervention** page, tap **Finish**.
2. If a serial number is missing, the message **Items – Please fill serial number for:** is displayed. It lists the items that still need one, for example **Copy of VOLVO**.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-one.png" alt="Please fill serial number for" width="300"><figcaption><p>Message that lists the items to scan</p></figcaption></figure>

3. Tap **Ok**.
4. Open each listed item and record its serial number. Then tap **Finish** again.

If several items are missing, the message lists them all.

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-renault.png" alt="Serial number missing for Renault" width="300"><figcaption><p>Message for another item</p></figcaption></figure>

## Items that you add yourself

An item that you add from the catalogue follows the rule of the setting for the serial number field. If its serial number field is mandatory, the app also asks for it.

The rule also follows the product. A product that your administrator marked as mandatory shows the red asterisk, even when you add it yourself. A product that is not marked shows no asterisk.

<figure><img src="../.gitbook/assets/nfs-mobile-unplannedscan-details.png" alt="Mandatory serial number on an item that you added" width="300"><figcaption><p>Serial number of an item that you added: mandatory</p></figcaption></figure>

If you try to finish without it, the message **Items – Please fill in all required fields for the items used** names the product, for example **VOLVO**.

<figure><img src="../.gitbook/assets/nfs-mobile-unplannedscan-alert.png" alt="Message that names the product" width="300"><figcaption><p>Message that names the product</p></figcaption></figure>

## Items that the planner ordered

For an item that was planned, your administrator can add a condition, for example a quantity of more than 3. The scan is mandatory only while the condition is true. When you change the quantity of an item, the scan can become mandatory or optional.

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-items.png" alt="Items of an intervention" width="300"><figcaption><p>Items of an intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-details.png" alt="Details of an item with its quantity" width="300"><figcaption><p>Quantity of an item</p></figcaption></figure>

If nothing is set for the condition, the app keeps its former behavior. See [Pre-ending Validation Condition Setup](../configuration/pre-ending-validation-setup.md).

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-added-item.png" alt="Item added from the catalogue" width="300"><figcaption><p>Item added from the catalogue</p></figcaption></figure>

If another mandatory field of an item that you used is empty, the message **Items – Please fill in all required fields for the items used** is displayed. See [Mandatory Fields and Drop-Down Lists on Items](mandatory-and-list-item-fields.md).

<figure><img src="../.gitbook/assets/nfs-mobile-mscan-alert-items.png" alt="Please fill in all required fields" width="300"><figcaption><p>Message when other mandatory fields are empty</p></figcaption></figure>

{% hint style="info" %}
The check is for the items that you used. An item with a quantity of **0** is not checked. See [Mandatory Fields and Drop-Down Lists on Items](mandatory-and-list-item-fields.md#only-the-items-that-you-used-are-checked).
{% endhint %}

<!-- REVIEW: the team agreed to improve the message "Please fill in all required fields for the items used" so that it names the product and the field that are missing, as the serial number message does. Update this page when it is done. Confirm also whether a product that you added from the catalogue follows the serial number rule or only the rule of the dedicated filler. -->

## Related topics

* [Scan or Enter a Serial Number](scan-a-serial-number.md)
* [Mandatory Fields and Drop-Down Lists on Items](mandatory-and-list-item-fields.md)
* [Accept Only Valid Scan Codes](valid-scan-codes.md)
* [Mandatory Serial Number Setup](../configuration/mandatory-serial-number-setup.md)
* [Pre-ending Validation Condition Setup](../configuration/pre-ending-validation-setup.md)
* [Finish an Intervention](finish-an-intervention.md)

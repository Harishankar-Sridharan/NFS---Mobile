---
description: "Allow field users to move an intervention, and show them the reasons when a move is refused."
---

# Move Intervention Setup

## Overview

Two settings of **otmobile.settings** control the move of an intervention.

| Setting | Description in the back office | Effect |
| ------- | ------------------------------ | ------ |
| **canMoveAppointment** | Is it possible to move an appointment? | **true**: the quick actions of an intervention offer **Move intervention**. |
| **canImposeEvent** | Is it possible to call the imposeEvent WS to force an appointment with violated constraints? | **true**: when a move is refused, the app lists the reasons and offers **Force** and **Ignore**. **false**: the app only says that no slot is available and offers to find available slots. |

{% hint style="info" %}
**canImposeEvent** only has an effect when **canMoveAppointment** is **true**. While **canImposeEvent** is off, the former move is used.
{% endhint %}

See [Move an Intervention](../main-actions/move-an-intervention.md).

## Before you begin

* You have access to the **Administration** module. See [Application Settings for NFS Mobile](application-settings.md).
* You know that the settings apply to every user of the app.

## Turn the move on

1. In the **Administration** module, open **Customization**, then **Application settings**.
2. Under **OTMobile**, select **otmobile.settings**.
3. Find **canMoveAppointment** and turn the switch on.
4. To show the reasons and the **Force** choice, find **canImposeEvent** and turn the switch on.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-settings.png" alt="canImposeEvent and canMoveAppointment settings" width="500"><figcaption><p><strong>canImposeEvent</strong> and <strong>canMoveAppointment</strong></p></figcaption></figure>

5. Click **Save**, then ask the users to log out and log in again.

## Check the result in the app

1. In NFS Mobile, open the **Calendar**.
2. Press an intervention for a long time.
3. Check that **Move intervention** is in the quick actions.
4. Choose a date and time that the planning does not allow. Check that **Movement not accepted** lists the reasons, with **Force** and **Ignore**.

<!-- REVIEW: confirm whether users must log out and log in again after the change, and which back-office service (imposeEvent) the app calls when the user taps Force. -->

## Related topics

* [Move an Intervention](../main-actions/move-an-intervention.md)
* [Swap Setup](swap-interventions-setup.md)
* [Application Settings for NFS Mobile](application-settings.md)
* [Planning and Unavailability Settings](planning-and-unavailability-settings.md)

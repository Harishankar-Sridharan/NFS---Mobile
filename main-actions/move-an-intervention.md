---
description: "Move an intervention of your agenda to another date and time, see why a move is not possible, and force it or ignore it."
---

# Move an Intervention

## Overview

You can move an intervention of your agenda to another date and time from the **Calendar**. The app asks the back office whether the move is possible.

The answer depends on a setting of your administrator:

| Setting | What happens when the move is not possible |
| ------- | ------------------------------------------ |
| Reasons **off** | A message tells you that no slot is available. You can search for another slot. |
| Reasons **on** | A page lists the reasons why the move is refused. You choose **Force** or **Ignore**. |

## Before you begin

* Your administrator has turned on the move. See [Move Intervention Setup](../configuration/move-intervention-setup.md). Without it, **Move intervention** is not offered.
* You have refreshed your agenda. See [Refresh Your Data](refresh-your-data.md).

## Choose the new date and time

1. In the **Calendar**, in the **Day** or the **Week** display, press an intervention for a long time. The quick actions open.
2. Tap **Move intervention**, at the bottom of the list.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-quick.png" alt="Quick actions with Move intervention" width="300"><figcaption><p>Quick actions with <strong>Move intervention</strong></p></figcaption></figure>

3. The panel **Move intervention** opens, with the date and the time of the intervention and a green check mark.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-bar.png" alt="Move intervention panel" width="300"><figcaption><p>Move intervention panel</p></figcaption></figure>

4. Tap the date field. Choose the new day, then tap **Ok**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-date.png" alt="Choose the new date" width="300"><figcaption><p>Choose the new date</p></figcaption></figure>

5. Tap the time field. Choose the hour, then the minutes, and tap **Ok**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-time.png" alt="Choose the new time" width="300"><figcaption><p>Choose the new time</p></figcaption></figure>

6. Tap the green check mark. The message **Intervention move in progress – Please wait** is displayed while the app sends the request to the back office.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-progress.png" alt="Intervention move in progress" width="300"><figcaption><p>Intervention move in progress</p></figcaption></figure>

If the move is possible, the intervention goes to the new date and time, and the app shows **Intervention moved successfully**.

## If the move is not possible

### When the reasons are off

The page **Impossible to move** says **No slot found for this intervention at the requested date and time**.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-impossible.png" alt="Impossible to move" width="300"><figcaption><p>Impossible to move</p></figcaption></figure>

* Tap **Find available slots**. The app searches, then **Choose an available slot** lists the slots that fit, with their date, time range and a rating in stars. Tap the slot that you want.
* Tap **Close** to keep the intervention where it is.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-slots.png" alt="Choose an available slot" width="300"><figcaption><p>Choose an available slot</p></figcaption></figure>

### When the reasons are on

The page **Movement not accepted** explains why the intervention cannot move to the date and time that you chose. It lists the reasons, for example:

* The journey that the forced solution creates, with its distance and duration.
* Another intervention that will be canceled in the planning.
* A part of an intervention that is shorter than the minimum duration.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-reasons.png" alt="Movement not accepted with Force and Ignore" width="300"><figcaption><p>Movement not accepted: <strong>Force</strong> or <strong>Ignore</strong></p></figcaption></figure>

* Tap **Force** to move the intervention anyway. The app synchronizes, then shows **Intervention moved successfully**, and your agenda shows the intervention at its new place.
* Tap **Ignore** to cancel the move. Nothing changes.

<figure><img src="../.gitbook/assets/nfs-mobile-moveappt-success.png" alt="Intervention moved successfully" width="300"><figcaption><p>Intervention moved successfully</p></figcaption></figure>

{% hint style="warning" %}
**Force** applies the move although the back office warns you. Read the reasons first. When a reason says that another intervention will be canceled, that intervention becomes unplanned in the back office, and the planner is not told. Use **Force** with care.
{% endhint %}

<!-- REVIEW: the team asked for an alert, or a message to the planner, when a forced move unplans another intervention, because many forced moves could leave unplanned interventions that the scheduler cannot explain. It is not done. Confirm whether this will be added, which intervention statuses can be moved, and whether a move is limited in days. The demo moves an intervention from one day to the next day only. -->

## Related topics

* [Calendar](calendar.md)
* [Quick Actions on an Intervention](long-press-an-intervention.md)
* [Swap Two Interventions](swap-interventions.md)
* [Move Intervention Setup](../configuration/move-intervention-setup.md)

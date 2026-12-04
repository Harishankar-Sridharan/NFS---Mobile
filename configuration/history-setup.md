---
description: "Turn on the history of interventions and set the maximum number of results and the number of past days."
---

# History Setup

## Overview

Settings of **otmobile.settings** control the history of interventions.

| Setting | Description in the back office | Effect |
| ------- | ------------------------------ | ------ |
| **canSearchMissionEvents** | Is it possible to call the searchMissionEvents WS to search the mission events (past interventions)? | **true**: **History**, **Intervention history** and **Customer history** are offered in the menus. **false**: the three entries are hidden. |
| Maximum results of the search | The maximum number of interventions that the back office sends to the app. | Limits the size of the list. |
| Date range of the search | The past days and the future days that the back office can search, separated by a semicolon. | Sets how far back a user can search. |

<!-- REVIEW: confirm the exact names of the maximum results setting and of the date range setting (the demo calls them the search mission events maximum results and date range). -->

The date range has two values separated by a semicolon: the number of past days, then the number of future days. For example, **15;0** lets the app search the last 15 days and no future days. A value such as **-8;8** means 8 past days and 8 future days.

{% hint style="info" %}
The history only uses the first value, the past days, and ignores the second one. This setting also controls other searches of the back office, not only the history.
{% endhint %}

| Value of the date range | What the user sees |
| ----------------------- | ------------------ |
| Past days of 15 or less (default **15;0**) | The user cannot choose a date before 15 days ago, and **Last 30 days** is not offered. |
| A larger number of past days | **Last 30 days** is offered once the range allows it. |
| Empty | The app uses 30 past days, and **Last 30 days** is offered. |

See [View the History of Interventions](../main-actions/view-history.md).

## Before you begin

* You have access to the **Administration** module. See [Application Settings for NFS Mobile](application-settings.md).
* You know that the settings apply to every user of the app.

## Turn the history on

1. In the **Administration** module, open **Customization**, then **Application settings**.
2. Under **OTMobile**, select **otmobile.settings**.
3. Find **canSearchMissionEvents** and turn the switch on.

<figure><img src="../.gitbook/assets/nfs-mobile-history-setting.png" alt="canSearchMissionEvents setting" width="500"><figcaption><p><strong>canSearchMissionEvents</strong></p></figcaption></figure>

4. Set the maximum number of results and the date range if the default values do not suit you.
5. Click **Save**.

## Check the result in the app

1. In NFS Mobile, open the menu and check that **History** is there.
2. Open a customer and check that **Intervention history** is in its menu.
3. Open **History**, tap the period, and check that you cannot choose a date before the limit that you set.

<!-- REVIEW: confirm whether users must log out and log in again after the change. -->

## Related topics

* [View the History of Interventions](../main-actions/view-history.md)
* [Application Settings for NFS Mobile](application-settings.md)
* [Planning and Unavailability Settings](planning-and-unavailability-settings.md)

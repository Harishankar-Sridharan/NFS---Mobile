---
description: "Look up past interventions, yours or those of your coworkers, and open their details, reports and read-only sheet."
---

# View the History of Interventions

## Overview

**History** lets you search the interventions that are finished, with filters on the period, the status and the person who did them. For each intervention, you see its dates, who did it and its reports, and you can open its sheet in read-only mode.

You can open the history from three places:

| Entry point | What the history shows |
| ----------- | ---------------------- |
| The menu, **History** | The past interventions of all customers |
| The menu of a customer, **Intervention history** | The past interventions of this customer only |
| The menu of an intervention, **Customer history** | The past interventions of the customer of this intervention, without the intervention that you opened |

## Before you begin

* You are logged in.
* Your administrator turned on the history. If the entry is missing from the menus, see [History Setup](../configuration/history-setup.md).

## Open the history

1. In the navigation bar, tap the menu icon.
2. Tap **History**.

<figure><img src="../.gitbook/assets/nfs-mobile-history-menu.png" alt="Menu with History" width="300"><figcaption><p>History in the menu</p></figcaption></figure>

The list shows the interventions that you did in the last 7 days. The app builds this first list from your planning, so it is displayed at once and it also works without a network.

<figure><img src="../.gitbook/assets/nfs-mobile-history-list.png" alt="History screen" width="300"><figcaption><p>History</p></figcaption></figure>

From a customer or an intervention, tap **Intervention history** or **Customer history** in its menu. The screen is the same, with the same filters. It is titled **Customer history** and shows the name of the customer.

<figure><img src="../.gitbook/assets/nfs-mobile-history-customer-menu.png" alt="Menu of an intervention with Customer history" width="300"><figcaption><p>Customer history in the menu of an intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-customer-list.png" alt="Customer history" width="300"><figcaption><p>Customer history</p></figcaption></figure>

## Search the history

Choose the filters, then tap **Search**. The app asks the back office only when you tap **Search**. Until then, the list shows what the app already knows.

1. Type a customer name, an address, an intervention number or the name of a technician in the search field.
2. Choose **My interventions** or **All**. **All** also shows the interventions of your coworkers, with the name of the person who did each one.

<figure><img src="../.gitbook/assets/nfs-mobile-history-alltab.png" alt="History of all the technicians" width="300"><figcaption><p>History of all the technicians</p></figcaption></figure>

3. Tap the period (for example **Last 7 days**). Tap **Today**, **Last 7 days** or **Last 30 days**, or choose the **From** and **To** dates. You cannot go beyond today.

<figure><img src="../.gitbook/assets/nfs-mobile-history-period.png" alt="Period" width="300"><figcaption><p>Period</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-datepicker.png" alt="Date picker" width="300"><figcaption><p>Date picker</p></figcaption></figure>

4. Tap **Status**, then tick **Completed**, **Partially completed** or **Arbitration**. With no status ticked, the search takes all three.

<figure><img src="../.gitbook/assets/nfs-mobile-history-status.png" alt="Status" width="300"><figcaption><p>Status</p></figcaption></figure>

5. Tap **Search**. A loader is displayed, then the list and the number of interventions.

Each line of the list shows the customer, the address, the time, the status and the intervention number. With **All**, it also shows who did the intervention.

{% hint style="info" %}
The back office manages only the **Completed** status for the moment. The search with **Partially completed** or **Arbitration** finds nothing unless your data has these statuses.
{% endhint %}

{% hint style="info" %}
The dates that you can choose depend on the setting of your administrator. If you cannot choose a date far in the past, or **Last 30 days** is missing, see [History Setup](../configuration/history-setup.md).
{% endhint %}

### If nothing is found

The message **No intervention found** is displayed. Change the search or the filters, or tap **Reset filters**. The filters go back to **My interventions** and **Last 7 days**, and the statuses are cleared.

<figure><img src="../.gitbook/assets/nfs-mobile-history-none.png" alt="No intervention found" width="300"><figcaption><p>No intervention found</p></figcaption></figure>

In the history of a customer, the message is **No other intervention found for this customer**.

<figure><img src="../.gitbook/assets/nfs-mobile-history-none-customer.png" alt="No other intervention found for this customer" width="300"><figcaption><p>No other intervention found for this customer</p></figcaption></figure>

## See the details of an intervention

Tap an intervention in the list. The details show only what concerns its realization:

* The planned and achieved start, the achieved end, the time spent on site, and the difference with the plan.
* The people who did it, one by one.
* The customer, the address, the summary and the remark.

<figure><img src="../.gitbook/assets/nfs-mobile-history-detail.png" alt="History details" width="300"><figcaption><p>History details</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-detail-times.png" alt="Planned and achieved times" width="300"><figcaption><p>Planned and achieved times</p></figcaption></figure>

At the bottom, two buttons are available: **Report** and **Open intervention**.

## Download or view a report

1. Tap **Report**.
2. If the intervention has several reports, choose one in the list.

<figure><img src="../.gitbook/assets/nfs-mobile-history-reports.png" alt="List of reports" width="300"><figcaption><p>Reports of the intervention</p></figcaption></figure>

3. For each file of the intervention (for example PDF, XHTML or DOCX), with its size, tap **View** to open it, or **Download** to save it on your device.

<figure><img src="../.gitbook/assets/nfs-mobile-history-reportfiles.png" alt="View or download a report" width="300"><figcaption><p>View or download a report</p></figcaption></figure>

A PDF opens in the app. For another type of file, the device offers the apps that can open it, for example a word processor. If no app can open the file, the browser opens and downloads it.

## Open the intervention in read-only mode

1. In the details, tap **Open intervention**.
2. The sheet of the intervention opens, with the same screens as an intervention of your agenda.

<figure><img src="../.gitbook/assets/nfs-mobile-history-readonly.png" alt="Intervention opened from the history" width="300"><figcaption><p>Intervention opened from the history</p></figcaption></figure>

You can look at the documents, the photos, the reports, the items that were consumed, the remarks and the report sections. You cannot change anything: no status, no document, no item and no report.

<figure><img src="../.gitbook/assets/nfs-mobile-history-documents.png" alt="Documents of the intervention" width="300"><figcaption><p>Documents</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-history-items.png" alt="Items of the intervention" width="300"><figcaption><p>Items</p></figcaption></figure>

<!-- REVIEW: confirm the exact labels of the menu entries (History, Intervention history, Customer history), whether Customer history from an intervention also hides the intervention that you opened, and the number of results kept. The team plans to add the upcoming interventions of a customer in a next version. -->

## Related topics

* [History Setup](../configuration/history-setup.md)
* [Calendar](calendar.md)
* [Quick Actions on an Intervention](long-press-an-intervention.md)
* [Customer Directory](../customer-directory/README.md)

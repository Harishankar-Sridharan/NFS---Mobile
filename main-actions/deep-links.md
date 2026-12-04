---
description: "Open a screen of NFS Mobile directly from a link, for example an intervention or a customer."
---

# Open NFS Mobile with a Link

## Overview

A **deep link** is a link that opens a given screen of NFS Mobile. When you tap it, in a browser, an email or a message on your device, the app opens at the screen that the link points to. You do not have to log in, open the dashboard or the agenda, and search for the intervention yourself.

A deep link starts with **nfsmobile://**, instead of **https://** for a web page. The app registers this link with your device when it is launched.

## Before you begin

* NFS Mobile is installed on your device and you have launched it at least once.
* Someone gave you the link, for example in an email, a message or a web page.

## The links that the app understands

| Link | Screen that opens |
| ---- | ----------------- |
| `nfsmobile://planning` | The planning |
| `nfsmobile://colleagues` | The coworkers |
| `nfsmobile://intervention/<number>` | The intervention with this number, for example `nfsmobile://intervention/APPT_1959` |
| `nfsmobile://client/<number>` | The customer sheet with this number, for example `nfsmobile://client/CUST_2048` |

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-links.png" alt="List of deep links in a browser" width="300"><figcaption><p>Deep links in a web page</p></figcaption></figure>

## Open a screen from a link

1. On your device, tap the link.
2. The app opens at once. If the app is already running, it uses the instance that is running.
3. The screen opens. For example, **nfsmobile://colleagues** opens the map of your coworkers.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-colleagues.png" alt="Coworkers screen opened from a link" width="300"><figcaption><p>Coworkers, opened from a link</p></figcaption></figure>

An intervention link opens the intervention, and a customer link opens the customer sheet.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-intervention.png" alt="Intervention opened from a link" width="300"><figcaption><p>Intervention, opened from a link</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-customer.png" alt="Customer sheet opened from a link" width="300"><figcaption><p>Customer sheet, opened from a link</p></figcaption></figure>

## If you are logged out

If you are not signed in, the link opens the login page. Log in as usual. When the login succeeds, the app goes to the screen of the link.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-login.png" alt="Login page after a link" width="300"><figcaption><p>Login page</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-afterlogin.png" alt="Intervention after the login" width="300"><figcaption><p>The intervention opens after the login</p></figcaption></figure>

## If the app is closed

The app starts, then opens the screen of the link. The start can take a few seconds.

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-coldsheet.png" alt="Intervention opened after the app started" width="300"><figcaption><p>Intervention opened after the app started</p></figcaption></figure>

## If the link does not work

| Case | What happens |
| ---- | ------------ |
| The number does not exist, or the intervention is not in the app | The message **The requested item could not be found** is displayed. Tap **Home** to go to the dashboard. |
| You are already on the dashboard | **Home** does nothing. |
| The start of the link is not **nfsmobile://**, or it is misspelled | Nothing happens. |
| The name of the screen is wrong | Nothing happens. |

<figure><img src="../.gitbook/assets/nfs-mobile-deeplink-notfound.png" alt="The requested item could not be found" width="300"><figcaption><p>The requested item could not be found</p></figcaption></figure>

{% hint style="info" %}
A link does not carry a password or any credential. It only tells the app which screen to open. You still need to be logged in to see the data.
{% endhint %}

<!-- REVIEW: confirm the final names of the screens in the links. In the demo, the web page shows nfsmobile://collegues (misspelled), nfsmobile://intervention and nfsmobile://client, while the presenter says colleagues, interventions and customer. The team asked to use English words, and to correct "colleagues". Confirm how a user gets these links (the first customer to use them is a partner team) and whether a planning link opens the calendar or the dashboard. -->

## Related topics

* [Dashboard](main-actions.md)
* [Calendar](calendar.md)
* [View Your Coworkers](../menu/coworkers/view-your-coworkers.md)
* [Login](../app-launch/app-launch.md)

---
description: "Offer or require the AI photo verification before an intervention is completed, and set the number of attempts."
---

# AI Photo Verification Setup

## Overview

Two settings of **otmobile.settings** control the AI photo verification. See [Verify Your Work with AI Photo Verification](../intervention/ai-photo-verification.md).

| Setting | Description in the back office | Effect |
| ------- | ------------------------------ | ------ |
| **canUseAIVerification** | Is it possible to use the missions AI verification? | **true**: the app offers the photo verification before an intervention is completed. **false**: the app does not offer it. |
| **needAIVerification** | Does the missions should be verified by AI? | **true**: the verification is mandatory. The **Photo verification** page opens by itself when the user taps **Complete**. **false**: the app asks the user whether to run it. |

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-settings.png" alt="canUseAIVerification and needAIVerification settings" width="500"><figcaption><p><strong>canUseAIVerification</strong> and <strong>needAIVerification</strong></p></figcaption></figure>

The number of attempts before the review is set by the back office configuration **aiVerificationRejectionThreshold**. When the app does not receive it, it uses **3**.

## Before you begin

* You have access to the **Administration** module. See [Application Settings for NFS Mobile](application-settings.md).
* The AI verification service is available for your environment.
* The interventions have a reporting photo.
* You know that the settings apply to every user of the app.

## Turn the verification on

1. In the **Administration** module, open **Customization**, then **Application settings**.
2. Under **OTMobile**, select **otmobile.settings**.
3. Find **canUseAIVerification** and turn the switch on.
4. To make the verification mandatory, turn **needAIVerification** on. To let the user choose, leave it off.
5. Click **Save**, then ask the users to log out and log in again.

## Check the result in the app

1. In NFS Mobile, open an intervention in progress and tap **Complete**.
2. With **needAIVerification** on, check that the **Photo verification** page opens.
3. With **needAIVerification** off, check that the message **Photo verification is available** is displayed, with **Confirm** and **Cancel**.

{% hint style="info" %}
**needAIVerification** only has an effect when **canUseAIVerification** is **true**.
{% endhint %}

<!-- REVIEW: confirm the name and the place of the settings of the AI service (its URL and its key) and of the rejection threshold, whether the feature is only for some customers and for which back office, and how the new status Arbitration is handled by NFS. In the demo, the back office rejects the request that sets Arbitration, because the status is not supported yet. -->

## Related topics

* [Verify Your Work with AI Photo Verification](../intervention/ai-photo-verification.md)
* [Application Settings for NFS Mobile](application-settings.md)
* [Intervention and Report Settings](intervention-and-report-settings.md)

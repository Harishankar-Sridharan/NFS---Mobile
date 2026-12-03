---
description: "Check your work with an AI photo verification before you finish an intervention, and know what to do when the photo is rejected."
---

# Verify Your Work with AI Photo Verification

## Overview

Before you finish an intervention, the app can check that the job is really done. You take a **closing photo**. An AI service compares it with the **reporting photo**, the photo that was taken when the problem was reported, before the intervention was created.

The result decides what happens next:

| Result | What happens |
| ------ | ------------ |
| **Approved** | The intervention is completed automatically. |
| **Rejected** | You can take another photo. The number of attempts is limited. |
| **Rejected on the last attempt** | The intervention is sent to the back office for review. Its status becomes **Arbitration**. |

## Before you begin

* Your administrator has turned on the photo verification. See [AI Photo Verification Setup](../configuration/ai-photo-verification-setup.md).
* The intervention is in progress. See [Start an Intervention](start-an-intervention.md).
* The intervention has a reporting photo. It is sent by the back office.
* Your device is online while the photo is checked.

## Start the verification

1. Open the intervention in progress, then tap **Complete**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-complete.png" alt="Intervention in progress with the Complete button" width="300"><figcaption><p>Intervention in progress</p></figcaption></figure>

2. Answer the usual checks first, for example the signature and the mandatory photos. See [Finish an Intervention](finish-an-intervention.md).
3. Then the app starts the photo verification:
   * When the verification is **mandatory**, the **Photo verification** page opens by itself.
   * When it is **optional**, a message asks **Photo verification is available. Would you like to run it before finishing this intervention?** Tap **Confirm** to run it. Tap **Cancel** to finish the intervention as usual, without the verification.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-optional.png" alt="Photo verification is available" width="300"><figcaption><p>Photo verification is optional</p></figcaption></figure>

## Take the closing photo

1. On the **Photo verification** page, tap **Tap to capture**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-empty.png" alt="Photo verification page" width="300"><figcaption><p>Photo verification page</p></figcaption></figure>

2. Take a photo of the job after you have done it, for example the air conditioner filter after it was cleaned. Confirm the photo.
3. In **Comment**, describe the job that you did, for example **AC filter cleaned**. The comment can have up to 500 characters.
4. To take the photo again, tap the pencil icon on the photo. To look closer, tap the photo and zoom in or out.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-comment.png" alt="Closing photo and comment" width="300"><figcaption><p>Closing photo and comment</p></figcaption></figure>

5. Tap **Send for validation**.

The app compresses the closing photo and sends it to the AI service with your comment and the reporting photo.

## Wait for the answer

The page shows **Analysis in progress...**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-analysis.png" alt="Analysis in progress" width="300"><figcaption><p>Analysis in progress</p></figcaption></figure>

* Tap **Cancel** to stop the analysis. You do not lose the attempt as long as no verdict has been received.
* You can leave the page and work in other pages of the app. A banner on the intervention shows the state, and **Resume verification** brings you back to the page.

## Read the answer

### The photo is approved

The page shows **Approved**, the comment of the AI service, and **Intervention status updates to Completed**. The intervention is completed. You do not tap **Complete** again.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-approved.png" alt="Photo approved" width="300"><figcaption><p>Photo approved</p></figcaption></figure>

### The photo is rejected

The banner **Photo rejected** tells you how many attempts are left. The page shows the reason that the AI service gives, with the reporting photo and your closing photo.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-rejected.png" alt="Photo rejected" width="300"><figcaption><p>Photo rejected</p></figcaption></figure>

1. Tap **Retake a photo**. Your previous comment is kept, and you can change it.
2. Take the photo again and tap **Send for validation**.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-rejected-banner.png" alt="Photo rejected, 2 attempts left" width="300"><figcaption><p>Banner on the intervention: 2 attempts left</p></figcaption></figure>

By default, you have **3** attempts. The number of attempts is set by your administrator.

### The last attempt

On the second attempt out of three, a yellow warning says **This is your last attempt. Another rejection will send this intervention to the back office for review.**

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-last-attempt.png" alt="Last attempt warning" width="300"><figcaption><p>Last attempt warning</p></figcaption></figure>

If the last attempt is rejected, the page shows **Sent for review** and **Intervention status updates to Arbitration**. You cannot complete the intervention yourself. The back office reviews it.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-review.png" alt="Sent for review" width="300"><figcaption><p>Sent for review</p></figcaption></figure>

On the intervention, the **Complete** button is replaced by **Send for review**, and a line **Sent for review · 3 attempts** is displayed.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-send-review.png" alt="Intervention with Send for review" width="300"><figcaption><p>Intervention with <strong>Send for review</strong></p></figcaption></figure>

## See the verification history

1. On the **Photo verification** page, tap the history icon next to the blue cross.
2. **Verification history** lists each attempt with its result, its number, for example **Attempt 1 of 3**, and its date and time.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-history.png" alt="Verification history" width="300"><figcaption><p>Verification history</p></figcaption></figure>

3. Tap an attempt. **Verification details** shows the result with its reliability percentage, the comment of the AI service, the reporting photo and the closing photo, your comment, and your name. Tap a photo to zoom.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-details.png" alt="Verification details" width="300"><figcaption><p>Verification details</p></figcaption></figure>

## If something goes wrong

### Connection lost

If the network is lost while the app sends the photo, the page shows **Connection lost – Last submission couldn't reach the verification service. Please retry to resend the same attempt.** The **Retry** button is disabled while your device is offline. When the device is back online, tap **Retry**. The app sends the same attempt, so you do not lose it.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-connection.png" alt="Connection lost, Retry disabled" width="300"><figcaption><p>Connection lost</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-retry.png" alt="Connection lost, Retry enabled" width="300"><figcaption><p>Retry is available when the device is online</p></figcaption></figure>

The same page appears for a timeout or for a service that cannot be reached.

### Validation interrupted

If you close the app while the analysis is in progress, a banner **Validation interrupted** is displayed on the intervention. Tap **Resume verification**, then **Retry** to send the same attempt again.

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-interrupted-banner.png" alt="Validation interrupted banner" width="300"><figcaption><p>Banner on the intervention</p></figcaption></figure>

<figure><img src="../.gitbook/assets/nfs-mobile-aiverif-interrupted.png" alt="Validation interrupted page" width="300"><figcaption><p>Validation interrupted</p></figcaption></figure>

{% hint style="info" %}
The verification and its attempts are kept in the app for now. They are not yet sent to the back office. If you clear the cache before the intervention is finished, the attempts are removed.
{% endhint %}

{% hint style="warning" %}
The AI service is still in pre-production and is not always right. The same photo can be rejected, then approved. Take a clear photo of the job, in the same place as the reporting photo.
{% endhint %}

<!-- REVIEW: confirm the status Arbitration, which is new and is not handled yet by the back offices (the request to send the intervention for review fails in the demo), and what the field user sees then. Confirm the message "Insufficient quality – The photo you submitted is blurry, of insufficient quality, or does not meet the required criteria" that appears in the video while a photo is taken, and when it appears. The team asked whether the technician should also take a photo before the work; for the first version, the reporting photo is the only before photo. The team also thought that the check will not suit every customer. -->

## Related topics

* [Finish an Intervention](finish-an-intervention.md)
* [Add Photos and Remarks](photos-and-remarks.md)
* [Take the Required Photos](required-photos.md)
* [AI Photo Verification Setup](../configuration/ai-photo-verification-setup.md)

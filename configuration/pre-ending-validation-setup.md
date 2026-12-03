---
description: "Write the condition that decides whether an intervention can be completed, for example when a scan is mandatory for the planned items."
---

# Pre-ending Validation Condition Setup

## Overview

The setting **preEndingValidationConditions** of **otmobile.settings** holds a JavaScript expression. The app evaluates it before an intervention can be completed. Its description is **Javascript expression evaluated by the mobile before a mission can be completed**. If the expression is false, the intervention cannot be ended.

You can use it to make the scan mandatory for the planned items under a condition, for example only when the quantity is more than 3. See [Scan the Mandatory Serial Numbers](../intervention/mandatory-serial-number.md).

<figure><img src="../.gitbook/assets/nfs-mobile-plannedscan-setting.png" alt="preEndingValidationConditions setting" width="500"><figcaption><p><strong>preEndingValidationConditions</strong> with its example</p></figcaption></figure>

## Before you begin

* You have access to the **Administration** module. See [Application Settings for NFS Mobile](application-settings.md).
* You have mapped the **mandatory scan** to a logical field of the product, and ticked it on the products concerned. See [Mandatory Serial Number Setup](mandatory-serial-number-setup.md).
* You know the names of the fields that you want to use.

## Write the condition

1. In the **Administration** module, open **Customization**, then **Application settings**.
2. Under **OTMobile**, select **otmobile.settings**.
3. Find **preEndingValidationConditions** and enter the expression.

The expression can use the fields of the item and of the product order. For example:

```
dataItem['EXTRAFILLER8'].value == 'OK' && productOrder.mandatoryScan && (productOrder.deliveredQuantity > 3)
```

| Part | Meaning |
| ---- | ------- |
| `productOrder.mandatoryScan` | The logical field of the product is ticked. |
| `productOrder.deliveredQuantity > 3` | The quantity is more than 3. |
| `dataItem['EXTRAFILLER8'].value == 'OK'` | A field of the intervention has the value **OK**. |

4. If you use a field of the data items, such as **EXTRAFILLER8**, add it in the **dataItems** with its value, **OK** in the example. Check the exact spelling, because the value is case sensitive.
5. Click **Save**, then ask the users to log out and log in again.

## Check the result in the app

1. Open an intervention in progress with a planned item that has the logical field ticked, then tap **Items** and the item.
2. With a quantity of 4 or more, check that the scan is mandatory.
3. Lower the quantity to 3 or less. Check that the scan is not mandatory.
4. For an item whose logical field is not ticked, check that the scan is never mandatory, whatever its quantity.

When the setting is empty, the app follows the former rule: a planned item needs a scan only when its logical field is ticked.

<!-- REVIEW: the demo shows the rule applied from the quantity of the item. Confirm the exact syntax and the fields that the expression can use, how the app reads the condition when it holds several items, and whether the rule is the same for every intervention. The team confirmed that the rules are global, and that a condition can use the items. -->

## Related topics

* [Mandatory Serial Number Setup](mandatory-serial-number-setup.md)
* [Scan the Mandatory Serial Numbers](../intervention/mandatory-serial-number.md)
* [Application Settings for NFS Mobile](application-settings.md)
* [Intervention and Report Settings](intervention-and-report-settings.md)

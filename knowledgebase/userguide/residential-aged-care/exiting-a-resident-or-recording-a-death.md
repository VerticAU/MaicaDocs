# Exiting a Resident or recording a death

## Overview

When a resident permanently leaves your service, whether they move to another home, return to family, transfer to hospital, or pass away, you record the departure through the **Manage Departure** action on their Service Agreement. This single action coordinates everything that needs to happen: it notifies Services Australia, runs the resident's final billing, deducts any remaining retention, prepares the refund of their lump sum deposit, and closes the Service Agreement.

Recording a death follows exactly the same process. The only difference is the departure reason you select and the way the refund due date is handled, both of which are covered below.

{% hint style="warning" %}
**Prerequisites:** The resident must have an active Service Agreement, and an accepted entry must already exist for them with Services Australia. You record the departure on the Service Agreement, not on the resident's accommodation record.
{% endhint %}

## Where do I find it?

The **Manage Departure** action sits at the top right of the resident's Service Agreement record.

1. Open the resident's **Service Agreement** record.
2. Select **Manage Departure** from the action buttons.
3. The departure modal opens at the first step.

{% hint style="info" %}
The same **Manage Departure** action is used twice in a resident's exit: first to process the departure (the steps below), and later to record the refund payment once you have paid the deposit back. When you reopen the action after a departure has been processed, it takes you straight to the refund step. See [Refunding Lump Sum Deposits](refunding-lump-sum-deposits.md).
{% endhint %}

{% hint style="warning" %}
Everyone who records departures, notice details or refunds needs the **Maica - RACS - Departure Processing** permission set, directly or through the RACS Manage Billing and Claiming or Manage Care Recipient permission set groups. This applies to administrators as well.
{% endhint %}

## Processing a departure

The departure runs across three steps. You move through them in order, and the financial closure only runs after Services Australia has confirmed the departure.

{% stepper %}
{% step %}
### Confirm the departure details

The first step shows the resident's current details for reference and asks you to enter the departure-specific information.

| Field                       | Required | What to enter                                                                                                                                                      |
| --------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Departure Date**          | Yes      | The date the resident permanently left. Defaults to today. It must be on or before today, and on or after the resident's entry date.                               |
| **Departure Reason**        | Yes      | The reason the resident left (see the reason codes below).                                                                                                         |
| **Departure Notice Status** | Yes      | The notice position you currently hold. The options offered depend on the departure reason, so a death offers only the probate statuses.                           |
| **Notice Given Date**       | No       | The date the resident or their representative gave notice they were leaving. Required when the status is **Notice Given**, because the refund due date follows it. |
| **Probate Sighted Date**    | No       | For a death only. The date you sighted the grant of probate or letters of administration. Required when the status is **Probate Sighted**.                         |

A balance summary on this step shows the current balance of any lump sum deposit the resident holds, so you can see the pre-departure position before you proceed.

#### Choosing the Departure Notice Status

| Status              | Choose it when                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Notice Pending**  | The resident has left but you do not yet know whether notice was given, or you are still confirming the date |
| **Notice Given**    | Notice was given and you have the date                                                                       |
| **No Notice Given** | The resident left without giving notice                                                                      |
| **Probate Pending** | The resident has died and probate or letters of administration have not yet been granted or sighted          |
| **Probate Sighted** | The resident has died and you have sighted the grant                                                         |

{% hint style="info" %}
The notice status drives the refund due date, so it is worth getting right. **Notice Given** makes the refund due 14 days after the notice date, or on the departure date, whichever is later. **No Notice Given** makes it due 14 days after departure. **Notice Pending** and **Probate Pending** leave the due date blank until you know more, and no overdue interest accrues while they stand.
{% endhint %}

{% hint style="info" %}
You do not have to have the full picture at departure. Record **Notice Pending** or **Probate Pending**, complete the departure, then come back to **Manage Departure** and update the status once you have the date. The due date and the interest follow from the status whenever you set it.
{% endhint %}
{% endstep %}

{% step %}
### Submit the departure to Services Australia

When you confirm the details, Maica creates the departure event and submits it to Services Australia. This step must succeed before any of the resident's financial closure runs.

{% hint style="danger" %}
The final billing, retention, and refund do not run unless Services Australia accepts the departure submission. This is deliberate: confirmation from Services Australia is the trigger for closing the resident's finances, so the figures can never run ahead of the official record.
{% endhint %}

{% hint style="info" %}
Once the departure has been submitted, the **Departure Date** and **Departure Reason** are read-only, because Services Australia already holds them. The notice details stay editable through **Manage Departure** until the refund is recorded.
{% endhint %}
{% endstep %}

{% step %}
### Run the departure processor

Once the submission succeeds, Maica runs the resident's financial closure automatically. This involves several actions in sequence:

1. **Final billing** is run up to and including the departure date, for the fees that still apply on that day (see the section on the departure day below). A fee that bills in arrears is billed up to the departure date only, so a part month is not billed in full.
2. **Departure credits** are issued where a fee that bills in advance had already been charged beyond the departure date, so the resident is not left paying for days after they left (see below).
3. **Final retention** is deducted from the lump sum deposit, calculated proportionally up to the departure date.
4. A **refund transaction** is recorded against the lump sum deposit for the balance that remains.
5. The **refund due date** is derived from the Departure Notice Status, and is left blank where the status is Notice Pending or Probate Pending.
6. The **base interest rate** that applies to the refund is captured against the deposit, so interest can be worked out later. Where a refund due date is established, the **penalty rate** for a late refund is captured at the same moment.
7. All **Agreement Items** are closed and the **Service Agreement** is marked as discharged with the departure date.

When the closure finishes, a summary panel shows the departure date and reason, the final billing period, the refund amount, the refund due date, and the closed status of the Service Agreement.

{% hint style="success" %}
If the resident holds a lump sum deposit, the summary panel reminds you to return to the **Manage Departure** action once you have paid the refund, so you can record the refund date and any interest owed.
{% endhint %}

{% hint style="info" %}
The base interest rate is read from your RACS settings. Where it has not been set, the departure still completes and the base interest rate on the deposit is left blank. Ask your administrator to set it on the RACS Configuration tab.
{% endhint %}
{% endstep %}
{% endstepper %}

## If the final billing does not complete

A departure always completes, even where part of the final billing could not be saved. The discharge is not rolled back and the resident is not left half-departed.

That is deliberate, and the reason is the order things happen in. The departure is lodged with Services Australia **before** the financial closure runs, and that submission cannot be withdrawn: once the Commonwealth has accepted it, a resubmission is rejected because a departure for that care period has already been received. Abandoning the local closure would leave Salesforce saying the resident is still in care while Services Australia says they have left, and would also destroy the record of what went wrong.

Instead, the shortfall is reported to you at the point of discharge. There are two forms it can take.

| What you are told                                                       | What it means                                                                                                                     | What to do                                                                                                                                  |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Final billing **did not save** for this Service Agreement               | Nothing from the final billing run was recorded, and the message names the underlying cause where the billing engine reported one | The departure stands. The whole of the resident's final billing needs raising, so treat it as outstanding work before you close the account |
| Final billing is **incomplete**, naming the fee items that did not bill | The rest of the final billing ran, but the named items failed and were marked as failed                                           | The named items are held out of the nightly billing run, so they will not correct themselves. Fix and bill each of them by hand             |

{% hint style="danger" %}
A failed fee item stays out of the nightly billing run until someone clears its billing status. It will not be picked up on a later run, and the resident has already left, so nothing else will prompt you. Act on the message at the time of discharge or record it as follow-up work.
{% endhint %}

In both cases the evidence survives: the fee item carries its failed status and the billing run writes a log entry for the attempt. Departure credits still run correctly, because they are worked out from what was actually saved to the database, so an item whose charge never committed simply has nothing to credit back.

## Departure reason codes

Select the reason that best matches why the resident left. The reasons available in the action are listed below.

| Reason                                      | Use when                                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| **Deceased**                                | The resident passed away.                                                    |
| **Return to Family or Home**                | The resident returned to family care or to their own home.                   |
| **To Another Service (Provider Initiated)** | The resident moved to another residential service, arranged by the provider. |
| **To Another Service (Resident Initiated)** | The resident moved to another residential service, at their own request.     |
| **To Hospital**                             | The resident transferred to hospital on a permanent basis.                   |
| **Other**                                   | The departure does not fit any of the reasons above.                         |

{% hint style="info" %}
Two further reason codes, **Auto Departure** and a combined-departure code, can appear on a resident's record when Services Australia assigns them automatically. You cannot select these yourself; they are recorded by Services Australia and shown for reference only.
{% endhint %}

## How the departure day affects billing

Services Australia does not pay subsidy or supplements for the day a resident departs. In practice this means the resident's last subsidised day is the day before they leave.

Because of this, only certain fees can be charged on the departure day, and only if the services they cover were actually provided that day:

* **Can be charged on the departure day:** the Basic Daily Fee, and the Daily Accommodation Payment for residents who pay for their own accommodation.
* **Cannot be charged on the departure day:** the Means Tested Care Fee, the Hotelling Contribution, the Non-Clinical Care Contribution, the Income Tested Fee, and the Daily Accommodation Contribution.

Maica applies these rules automatically during the final billing run, so the contributions that depend on subsidy are excluded from the departure day while the chargeable fees are still billed.

### Departure credits for fees billed in advance

Some fees bill **in advance**, meaning a charge for a period may already have been raised before the resident departed. When a resident leaves part way through a period that was billed ahead, they would otherwise be left paying for days after their departure.

To prevent this, the departure processor issues a **Departure Credit** for the days beyond the departure date on any in-advance fee item that was billed past that date. Each credit is calculated pro-rata for the unused days, is derived only from the original advance charge raised by the billing engine (not from later adjustments), and is attached to the resident's final invoice so it offsets the amount already charged.

* An in-advance fee that has already been billed through the departure date is not billed again at departure. Only the days after the departure are credited.
* Where a rate changed part way through a billed period, the days after the departure are credited at the rate each part of the period was billed at.
* A fee that was indexed or changed during the stay is treated as billed through the same date as the fee it replaced, so days already billed are not billed again.
* A fee that starts after the departure date is closed on its own start date and is not billed.

{% hint style="info" %}
Departure credits are produced automatically as part of the closure run; there is no separate action to trigger them. They appear as credit lines on the final invoice, distinguishable from other charges by their source. You do not need to calculate or raise them by hand.
{% endhint %}

{% hint style="warning" %}
For residents on hospital leave, the day-29 reduction in the Means Tested Care Fee is monitored by your team rather than applied automatically. Check the resident's leave position before processing a departure that follows a long hospital stay.
{% endhint %}

## Recording a death and handling probate

A death is recorded the same way as any other departure: open **Manage Departure**, enter the departure date, and select **Deceased** as the reason. Maica then offers only the two probate statuses, since notice does not apply to a death.

Under the aged care rules, the refund of a deceased resident's deposit is not due until probate or letters of administration have been granted. Maica reflects that directly:

1. At departure, set **Departure Notice Status** to **Probate Pending**. The refund due date is left blank and no overdue interest accrues, while base interest continues to accrue from the day after departure.
2. When you have sighted the grant, reopen **Manage Departure**, enter the **Probate Sighted Date** and set the status to **Probate Sighted**. The refund becomes due 14 days after that date, and the penalty rate for a late refund is captured at that moment.

{% hint style="info" %}
Until probate is sighted, leave the refund as outstanding. The base interest that accrues on the refund still applies from the day after departure, and is calculated when you finally record the refund payment. See [Refunding Lump Sum Deposits](refunding-lump-sum-deposits.md).
{% endhint %}

{% hint style="warning" %}
Where your organisation posts refund interest monthly rather than at refund time, interest for a probate-pending estate is posted month by month while you wait. Updating the notice details after interest has been posted does not adjust what has already gone to the ledger, so review the Interest transactions on the Lump Sum Account if the probate date arrives later than expected.
{% endhint %}

## What happens after a departure

Processing the departure closes the resident's care and accommodation finances, but it does not, on its own, mark the lump sum deposit as fully refunded. The deposit stays open with a refund amount recorded against it, and a refund due date once the notice position allows one to be set.

The deposit is only finalised when you record the actual refund payment, which is a separate step you complete once the money has been paid back. That step also works out any interest owed to the resident or their estate.

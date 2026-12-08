# Refunding Lump Sum Deposits

## Overview

When a resident leaves your service or passes away, any lump sum accommodation deposit they paid (a refundable accommodation deposit or contribution) must be returned. Processing the departure prepares the refund: it works out the balance remaining after the final retention and records when the refund is due. Recording the refund is a separate step you complete once the money has actually been paid back.

This article covers when a refund is due, how interest is calculated, and how to record the payment in Maica.

{% hint style="warning" %}
**Prerequisites:** The resident's departure must already be processed through the **Manage Departure** action, so that the refund amount and the departure notice position are recorded against the deposit. See [Exiting a Resident or Recording a Death](exiting-a-resident-or-recording-a-death.md).
{% endhint %}

## When is a refund due?

The refund due date is derived from the **Departure Notice Status** recorded on the Service Agreement, and Maica maintains it for you. You set the notice position through the **Manage Departure** action, and the due date follows from it.

| Departure Notice Status | Refund is due                                                               |
| ----------------------- | --------------------------------------------------------------------------- |
| **Notice Pending**      | Not yet determined. The due date stays blank until you record the notice    |
| **Notice Given**        | 14 days after the notice date, or on the departure date, whichever is later |
| **No Notice Given**     | 14 days after the departure date                                            |
| **Probate Pending**     | Not yet determined. The due date stays blank until probate is sighted       |
| **Probate Sighted**     | 14 days after the **Probate Sighted Date**                                  |

{% hint style="info" %}
While the status is **Notice Pending** or **Probate Pending** the refund due date is deliberately left blank, because the refund is not yet legally due. No overdue interest accrues in that period. Base interest still accrues from the day after departure, so the resident or their estate is not left worse off by the wait.
{% endhint %}

{% hint style="warning" %}
The refund due date is maintained by Maica and is not edited directly. To change it, update the notice details through the **Manage Departure** action. The due date is recalculated from the status you record.
{% endhint %}

## How interest is calculated

Two different interest rates can apply to a refund, depending on whether it is paid on time. Maica calculates both for you when you record the payment.

### Base interest

Base interest is the standard interest that accrues on the deposit from the day after the resident departs up until the refund is paid (or up to the refund due date, whichever comes first). The base interest rate that applies is captured against the deposit at the time of departure, so the rate cannot drift while the refund is outstanding.

### Penalty interest for late refunds

If you pay the refund after the date it was due, a higher penalty rate applies to the overdue period. This penalty interest accrues from the day after the refund due date up to the date you actually pay. It is calculated on top of the base interest, not instead of it.

The penalty rate is captured against the deposit at the moment the refund due date is established, which is when you record a notice status that sets a due date. If the notice details change and the due date moves, the rate is captured again for the new date.

The table below shows how the two combine.

| When you pay              | Base interest                                    | Penalty interest                                    |
| ------------------------- | ------------------------------------------------ | --------------------------------------------------- |
| On or before the due date | From the day after departure to the payment date | None                                                |
| After the due date        | From the day after departure to the due date     | From the day after the due date to the payment date |
| While no due date is set  | From the day after departure to the payment date | None                                                |

{% hint style="success" %}
If the refund is paid on the same day the resident departs, with the refund due that day, no interest is owed. Maica shows the interest as zero in that case and records no interest transaction.
{% endhint %}

## When interest is posted

Your organisation chooses when refund interest reaches the ledger, using the **Refund Interest Reconciliation** setting on the RACS Configuration tab.

| Option        | When interest is posted                                                                                                                                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **At Refund** | A single Interest transaction is created when you record the refund payment. This is the default, and the behaviour your organisation had before this option existed                                                      |
| **Monthly**   | The first billing run of each month posts an Interest transaction covering the previous calendar month, for every departed resident whose refund is still outstanding. The remainder is posted when you record the refund |

**Monthly** suits providers who need interest recognised in the period it accrues rather than in a single amount at refund time, which matters most where a refund is outstanding for several months while probate is settled.

{% hint style="info" %}
On the Monthly option, the **Interest Reconciled To** field on the Lump Sum Account shows the last day interest has been posted up to. Running billing a second time in the same month posts nothing further, so a repeated run cannot double up the interest.
{% endhint %}

{% hint style="warning" %}
An actual refund date earlier than **Interest Reconciled To** is refused, because interest has already been posted for a period after that date. Where a refund genuinely needs backdating past that point, ask your billing team to review the Interest transactions on the Lump Sum Account first.
{% endhint %}

## Recording the refund payment

Once you have paid the deposit back to the resident or their estate, return to the **Manage Departure** action to record it. Because the departure has already been processed, the action opens directly at the refund step.

{% stepper %}
{% step %}
## Reopen the Manage Departure action

Open the resident's **Service Agreement** record and select **Manage Departure**. Maica detects that the departure is already processed and the refund has not yet been recorded, and takes you straight to the refund step.

The step shows the resident's name, the refund amount, and the refund due date for reference. Where the notice is still pending, the due date is shown as blank.
{% endstep %}

{% step %}
## Confirm the notice details

Check that the **Departure Notice Status** reflects the position you now hold. For a death, record the **Probate Sighted Date** once you have sighted the grant and set the status to **Probate Sighted**. For any other departure, confirm whether notice was given and record the **Notice Given Date**.

The refund due date, and the penalty rate held against it, are both derived from this, so recording it before you enter the refund date keeps the interest calculation correct.

{% hint style="warning" %}
Changing the notice after interest has already been posted does not adjust the interest already posted. Maica shows a warning before the save and permits it. Where this happens, review the Interest transactions on the Lump Sum Account and correct them by hand.
{% endhint %}
{% endstep %}

{% step %}
## Enter the actual refund date

Enter the **Actual Refund Date**, which is the date you paid the refund.

{% hint style="warning" %}
The actual refund date must be on or after the departure date, and it cannot be a future date.
{% endhint %}
{% endstep %}

{% step %}
## Review the calculated interest

As soon as you enter the refund date, Maica calculates and displays the interest before you commit anything:

* **Base interest**, with the number of days and the rate used.
* **Penalty interest**, shown only if the refund was paid late.
* **Total interest**, which is the sum of the two.

Review these amounts carefully. They represent the interest owed to the resident or their estate on top of the deposit itself.

{% hint style="info" %}
Your RACS settings hold the current rates only. Where the refund due date falls in an earlier quarter, for example a probate date recorded retrospectively, a warning asks you to confirm the rate that was current at the time and to correct the figures where it differs.
{% endhint %}
{% endstep %}

{% step %}
## Confirm the refund

When you confirm, Maica:

1. Records the actual refund date against the deposit.
2. Creates an interest transaction on the deposit for the interest still owed (only if interest is greater than zero). On the Monthly option, this covers the period since interest was last posted.
3. Records the total interest paid.

Once the deposit balance has been fully cleared, the deposit is marked as **Refunded** and the resident's exit is complete.

{% hint style="info" %}
If interest works out to zero, for example a refund paid on time with no base interest period, no interest transaction is created. The refund date is still recorded and the action closes.
{% endhint %}
{% endstep %}
{% endstepper %}

## When a balance remains

In normal processing the deposit balance reaches zero when the refund payment is recorded, and the deposit is marked as **Refunded**. If a balance still remains after the refund, for example because of a partial refund or an adjustment that is still in progress, the deposit is left open rather than closed, and Maica records a note so your billing team can reconcile the remaining amount.

{% hint style="warning" %}
You cannot record a refund payment twice. Once a refund date has been recorded against a deposit, the refund step cannot be re-confirmed. If something needs to change after the refund has been recorded, raise it with your billing team rather than reopening the action.
{% endhint %}

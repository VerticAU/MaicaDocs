---
description: >-
  Learn how to off board a Resource in Maica and what happens to their
  assignments
---

# Offboarding a Resource

When a staff member leaves your organisation, whether they resign, retire, are terminated, or move into another role, you may need to remove them from all future Appointments or Shifts in **Maica**.

The **Resource Offboarding** feature provides a safe, guided process to do this. It ensures the Resource is removed from all future Appointments and marked inactive in your system.

{% hint style="warning" %}
Offboarding deactivates the Resource and withdraws their upcoming assignments. Please review all details carefully before confirming.
{% endhint %}

{% hint style="info" %}
The **Offboard Resource** quick action is gated by the **Maica - Resource Offboarding** permission set, which is not assigned automatically. An administrator without it sees the button but is taken to a **No Permission Set** screen when they select it.
{% endhint %}

{% hint style="info" %}
The action also requires the **Run Flows** user permission, which comes from the profile or another permission set rather than from **Maica - Resource Offboarding**. A user without it does not see the **Offboard Resource** button at all, because Salesforce hides flow actions from users who cannot run flows.
{% endhint %}

***

### **What happens when you offboard a Resource?**

When you offboard a Resource, Maica:

1. **Sets an End Date** for when the Resource stops working with Participants.
2. **Stores the Offboarding Reason** so your organisation has a clear record.
3. **Marks the Resource as inactive**, either straight away or on the End Date, depending on the date you choose.
4. **Withdraws the Resource's Appointment assignments** at the moment they become inactive, recording a **Withdrawal Reason** of **Offboarded** and the date and time of the withdrawal.
5. **Prevents accidental reassignment** of that Resource by automatically withdrawing any new future assignments added after offboarding.

{% hint style="success" %}
Withdrawn assignments are kept, not deleted. Each one stays on the Appointment with a **Status** of **Withdrawn**, a **Withdrawal Reason** and a **Withdrawn On** timestamp, so you keep a reportable record of who was rostered and when they were removed.
{% endhint %}

#### **When the Resource becomes inactive**

The End Date you choose decides when the Resource is deactivated, and this is the single most important thing to get right.

<table><thead><tr><th width="280">End Date you enter</th><th>When the Resource becomes inactive</th></tr></thead><tbody><tr><td><strong>In the past</strong></td><td>Immediately, as part of confirming the offboarding</td></tr><tr><td><strong>Today or in the future</strong></td><td>The day after the End Date, through a scheduled job</td></tr></tbody></table>

{% hint style="warning" %}
Choose an End Date **in the past** when you need the Resource deactivated straight away, for example to free up the linked User. With an End Date of today or later, the Resource stays active until the day after the End Date, and anything that depends on it being inactive stays blocked in the meantime.
{% endhint %}

#### **Which assignments are withdrawn**

The Appointment assignments are withdrawn at the point the Resource becomes inactive, not at the point you confirm.

Maica withdraws every Appointment assignment for that Resource whose Appointment **has not yet finished** at that moment, including an Appointment later the same day.

Some assignments are deliberately left exactly as they are, because work has already been done against them:

* An Appointment that has already finished.
* An assignment that is checked in or checked out.
* An assignment that has actual times recorded.
* An assignment whose Appointment is Completed, Quick Completed or cancelled.
* An assignment whose Shift is Completed or Quick Completed.

{% hint style="info" %}
Only the Resource's _assignment_ is withdrawn. The Appointment itself remains scheduled for its other Resources and Participants. Past Appointment assignments are never touched.
{% endhint %}

{% hint style="warning" %}
Where the withdrawn worker was the only Confirmed Resource, the Appointment's Assigned Resources count reduces and the Appointment shows as **Unfilled** in the Planner, so it can be refilled.
{% endhint %}

***

### **How to Offboard a Resource**

#### **Step 1 — Open the Resource Record**

Navigate to the Resource record for the staff member you want to offboard.

#### **Step 2 — Click “Offboard Resource”**

On the Resource record page, click the **Offboard Resource** action to open the modal shown below.

<figure><img src="https://2670482622-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FhehRshYIRk6XUlay9L3b%2Fuploads%2Fh0hIcWB19EpMZPY4vV02%2FScreenshot%202026-02-04%20at%209.56.24%E2%80%AFam.png?alt=media&#x26;token=c847868b-caa8-4702-bfa0-2a2d40fa011c" alt=""><figcaption></figcaption></figure>

#### **Step 3 — Enter the Offboarding Details**

You will be prompted to enter:

* **End Date** (required)
* **Offboarding Reason** (required)
* **Comments** (optional)

{% hint style="info" %}
The End Date is **inclusive**, meaning the Resource remains active until the end of that day.
{% endhint %}

***

### **What happens next?**

#### **If the Resource has future Appointments after the End Date**

Maica will display a message telling you how many Appointment assignments will be affected, so you can review the impact before confirming.

***

### **Step 4 — Confirm the Offboarding**

The confirmation screen summarises your choices:

* End Date
* Offboarding Reason
* Number of Appointment assignments to be withdrawn

When you click **Confirm & Offboard**, the End Date and Offboarding Reason are saved, and the Resource is deactivated either immediately or on the End Date as described above. The Appointment assignments are withdrawn at the moment of deactivation.

***

### **Step 5 — Review the Completion Message**

Once complete, you’ll see a success message that confirms:

* The Resource has been offboarded
* The End Date
* The Offboarding Reason
* The number of Appointment assignments withdrawn

***

### **Offboarding to free up a linked User**

A Salesforce User can be linked to only **one active Resource** at a time. Maica enforces this at save, so creating a second active Resource for a User who already has one, or reactivating an old Resource for that User, is rejected with an error naming the Resource that already holds the link.

This matters when a staff member returns in a new role, or when a Resource record was created twice for the same person. Until the redundant Resource is retired, Maica resolves that User to whichever Resource holds the link, which can leave the worker's Planner showing no Appointments.

You have two options:

* **Repoint the User.** Change the **User** on one of the Resources to a different User, or clear it. This is the non-destructive option and changes no assignments.
* **Off-board the redundant Resource**, using an End Date in the past so the User is freed straight away.

{% hint style="warning" %}
Before off-boarding either Resource, confirm which one holds the worker's upcoming Appointments. Off-boarding withdraws that Resource's unfinished assignments, so retiring the wrong one of the pair takes the worker off their upcoming work. The assignments are kept as history, so you can see exactly what was withdrawn and re-add the Resource where you need to.
{% endhint %}

{% hint style="info" %}
Where a User is already linked to two active Resources from before your organisation upgraded, both records continue to save normally for any edit that does not change **User** or **Active**. The error appears only when one of those two fields is changed.
{% endhint %}

***

### **FAQs**

<details>

<summary>What if I accidentally offboard the wrong Resource?</summary>

The assignments are withdrawn rather than deleted, so the record of who was rostered is kept. Reactivate the Resource, then add them back to the Appointments they should still cover. Re-adding a withdrawn Resource reuses their existing assignment rather than creating a second one, so the assignment keeps its history.

Contact your system administrator if you need support.

</details>

<details>

<summary>What happens if someone books this Resource into future Appointments after offboarding?</summary>

If those Appointments occur after the Resource has been deactivated, the assignments are automatically withdrawn.

</details>

<details>

<summary>Will the Appointment itself be deleted?</summary>

No. Only the _Resource’s assignment_ is withdrawn. The Appointment remains scheduled for other Resources and Participants, and shows as Unfilled if the withdrawal leaves it short.

</details>

<details>

<summary>Does this affect past Appointments?</summary>

No. Only assignments whose Appointment has not yet finished are withdrawn. An Appointment that has already finished, or one that is checked in, checked out, Completed, Quick Completed or cancelled, is left exactly as it is.

</details>

<details>

<summary>Where can I see why an assignment was withdrawn?</summary>

Open the Appointment Resource record. **Withdrawal Reason** shows why the assignment was withdrawn, for example **Offboarded**, **Participant Leave** or **Manually Removed**, and **Withdrawn On** shows when. Both fields are tracked in field history, along with **Status**.

</details>

<details>

<summary>I entered an End Date of today and the Resource is still active. Is that correct?</summary>

Yes. The End Date is inclusive, so the Resource remains active until the end of that day and is deactivated the following day. Enter an End Date in the past if you need the Resource deactivated immediately.

</details>

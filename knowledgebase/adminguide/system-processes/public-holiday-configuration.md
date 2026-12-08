# Public Holiday Configuration

## How does Maica identify Public Holidays?

Maica uses Salesforce **Business Hours** and **Holidays** to decide whether a date is a Public Holiday. This affects three things in Maica:

* **Pricing and funding:** a service that falls on a Public Holiday uses Support Items with a **Service Day** of `Public Holiday`.
* **Recurring schedules:** when **Exclude Public Holidays** is switched on, Maica skips any occurrence that falls on a Public Holiday.
* **Alerts:** Maica alerts you when a Public Holiday falls within a recurring schedule.

Maica looks at two kinds of Business Hours calendar:

| Calendar     | Business Hours Name                                                               | Applies to                                  |
| ------------ | --------------------------------------------------------------------------------- | ------------------------------------------- |
| **National** | `Maica Holidays`                                                                  | Every Appointment and Shift, in every state |
| **State**    | The calendar you map to that state, or `Maica Holidays (VIC)`, `(NSW)`, and so on | Only Appointments and Shifts in that state  |

A date is treated as a Public Holiday when it is a Holiday on the national calendar **or** on the calendar for the Appointment's state.

{% hint style="warning" %}
Maica does not read the name of a **Holiday** record. A Holiday becomes national or state based **only** through the Business Hours calendar it is linked to. Adding a state suffix such as `(VIC)` to a Holiday's name has no effect.
{% endhint %}

### How Maica finds a state's calendar

Maica finds the calendar for a state in one of two ways, in this order:

1. **The Public Holiday Calendars setting**, which maps each state to the Business Hours calendar that holds its holidays. This is the recommended approach, because the calendar can be named anything you like.
2. **The naming convention**, used for any state the setting does not map. Maica looks for an active calendar whose name begins with `Maica Holidays` and contains that state's code, for example `Maica Holidays (WA)`.

See [Mapping your state calendars](public-holiday-configuration.md#mapping-your-state-calendars) below.

### How Maica determines the Appointment's state

Maica takes the state from the first of the following fields that has a value:

1. The **State** (`Address_State__c`) of the Appointment's **Location**
2. The **Participant State** on the Appointment
3. The **State** on the Appointment

If none of these fields has a value, only the national `Maica Holidays` calendar applies.

{% hint style="danger" %}
These are free text fields. For state based holidays to apply, they must contain the short state code exactly as shown in the table below (for example `VIC`, not `Victoria` or `Vic.`). A full state name will not match any state calendar, and that state's holidays will be silently ignored.
{% endhint %}

| State                        | State code | Default state calendar name |
| ---------------------------- | ---------- | --------------------------- |
| Victoria                     | `VIC`      | `Maica Holidays (VIC)`      |
| New South Wales              | `NSW`      | `Maica Holidays (NSW)`      |
| Queensland                   | `QLD`      | `Maica Holidays (QLD)`      |
| Western Australia            | `WA`       | `Maica Holidays (WA)`       |
| South Australia              | `SA`       | `Maica Holidays (SA)`       |
| Tasmania                     | `TAS`      | `Maica Holidays (TAS)`      |
| Australian Capital Territory | `ACT`      | `Maica Holidays (ACT)`      |
| Northern Territory           | `NT`       | `Maica Holidays (NT)`       |

## Mapping your state calendars

If your state holiday calendars are not named using the `Maica Holidays` convention, map them instead. This is the better option where your organisation already maintains holiday calendars under its own names, or shares them with another system.

{% hint style="info" %}
To set the mapping, navigate to **Maica Settings > Billing** and complete the **Public Holiday Calendars** field.
{% endhint %}

Enter one line per state, in the form `state code`, a colon, then the exact Business Hours Name of the calendar that holds that state's holidays:

```
NSW: Australia Sydney
VIC: Australia Melbourne
WA: Perth Public Holidays
```

* A state with no line continues to use the naming convention, so you only need lines for the states whose calendars sit outside it.
* The calendar name must match the **Business Hours Name** exactly.
* The national `Maica Holidays` calendar is not mapped here. It is always found by name.

{% hint style="danger" %}
A calendar you map here must be set to **24 hours on every day of the week**, exactly like a `Maica Holidays` calendar. A calendar with standard office hours makes every date read as a Public Holiday for that state.
{% endhint %}

{% hint style="warning" %}
A typo in a mapping line is not reported. Maica silently falls back to the naming convention for that state, which usually means the state's holidays stop applying. Check the calendar name character for character after you save.
{% endhint %}

## Setting up your Business Hours calendars

You need one national calendar, plus one calendar for each state in which you deliver services and observe state based holidays. You only need state calendars for the states you operate in.

{% stepper %}
{% step %}
#### Head to `Setup` and search for `Business Hours`

In Salesforce `Setup`, search for `Business Hours` and open it.

<figure><img src="../.gitbook/assets/image (26).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Create the national calendar

Click `New Business Hours` and complete the fields below.

| Field                   | Value                                                                                                                                   |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Business Hours Name** | `Maica Holidays` (exactly as shown)                                                                                                     |
| **Active**              | Ticked                                                                                                                                  |
| **Time Zone**           | Your organisation's main time zone. See [How time zones are handled](public-holiday-configuration.md#how-time-zones-are-handled) below. |
| **Business Hours**      | Leave the default of **24 Hours** ticked for **every day**, Sunday to Saturday                                                          |

Click `Save`.
{% endstep %}

{% step %}
#### Create a calendar for each state

Repeat the previous step for each state you need. Either use the naming convention below, or give the calendar a name of your own and map it in the **Public Holiday Calendars** setting.

| Field                   | Value                                                                                |
| ----------------------- | ------------------------------------------------------------------------------------ |
| **Business Hours Name** | `Maica Holidays (` + state code + `)`, for example `Maica Holidays (WA)`             |
| **Active**              | Ticked                                                                               |
| **Time Zone**           | The time zone of that state, for example `Australia/Perth` for `Maica Holidays (WA)` |
| **Business Hours**      | Leave the default of **24 Hours** ticked for **every day**, Sunday to Saturday       |

{% hint style="danger" %}
If you use the naming convention, use the short state code in brackets only. Do not use full state names such as `Maica Holidays New South Wales`. Maica matches the state code anywhere in the calendar name, so a `WA` Appointment would also match "New South **Wa**les" and pick up NSW holidays. Mapping the calendar in the **Public Holiday Calendars** setting avoids this entirely.
{% endhint %}

{% hint style="warning" %}
Do not create any other active Business Hours whose name begins with `Maica Holidays`, and create only one calendar per state. Deactivate or rename any old calendars, such as those created under earlier instructions.
{% endhint %}
{% endstep %}
{% endstepper %}

### Why every calendar must be 24 hours, every day

Maica checks each date at the very start of the day (00:00). If a holiday calendar is not open at 00:00 on a given day, Maica treats that day as a Public Holiday.

This means a calendar with standard office hours (for example 9:00 AM to 5:00 PM, Monday to Friday) makes **every date** a Public Holiday. The most common symptom is that Appointments cannot be saved because no Agreement or Support Item exists for a Public Holiday service.

This applies to every calendar Maica reads, whether it is found by the naming convention or mapped in the **Public Holiday Calendars** setting.

### How time zones are handled

Maica reads each holiday calendar at the start of the date **in that calendar's own time zone**. A calendar set to `Australia/Perth` is read on the Perth date, and a calendar set to `Australia/Sydney` on the Sydney date, so each one reports its own holidays correctly whatever the time zone of the Appointment or of the user.

In practice this means:

* A calendar's time zone no longer has to match, or sit east of, the Appointments it applies to.
* Set each state calendar to the time zone of the state it covers, which is the most natural reading of the calendar.
* Set the national calendar to your organisation's main time zone.

The Appointment's own time zone still determines **which date** is evaluated. To learn how an Appointment's time zone is set, see [Maica Timezone Management](/broken/pages/f19aff7ac15d4585702ad511d2b1a4e039bac3f0).

{% hint style="info" %}
Costs that were already calculated before your organisation upgraded are not recalculated. They pick up the corrected Support Item the next time they are costed, so a holiday period that needs correcting should be re-costed.
{% endhint %}

## Adding Holidays

{% stepper %}
{% step %}
#### Head to `Setup` and search for `Holidays`

In Salesforce `Setup`, search for `Holidays` and open it.

<figure><img src="../.gitbook/assets/image (24).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Create a new Holiday

Click `New` and enter the Holiday details.

| Field            | Value                                                                                                      |
| ---------------- | ---------------------------------------------------------------------------------------------------------- |
| **Holiday Name** | Any descriptive name, for example `Melbourne Cup` or `Christmas Day`. The name is for your reference only. |
| **Date**         | The date of the holiday                                                                                    |
| **Time**         | Select **All Day**                                                                                         |

Click `Save`.

<figure><img src="../.gitbook/assets/image (25).png" alt=""><figcaption></figcaption></figure>
{% endstep %}

{% step %}
#### Link the Holiday to the right calendar

Open the Holiday, click `Add/Remove` under **Business Hours**, and move the correct calendar into **Selected Business Hours**.

<figure><img src="../.gitbook/assets/image (27).png" alt=""><figcaption></figcaption></figure>

| Holiday type                                     | Link it to                                                                     | Example                                             |
| ------------------------------------------------ | ------------------------------------------------------------------------------ | --------------------------------------------------- |
| **National** (observed in every state)           | `Maica Holidays` only                                                          | Christmas Day                                       |
| **State based** (observed in one or more states) | The calendar for **each** state that observes it, and **not** `Maica Holidays` | Melbourne Cup linked to the Victorian calendar only |

Click `Save`.

<figure><img src="../.gitbook/assets/image (28).png" alt=""><figcaption></figcaption></figure>

{% hint style="danger" %}
Never link a state based holiday to the national `Maica Holidays` calendar. Every Holiday on that calendar applies to all Appointments in every state.
{% endhint %}

{% hint style="success" %}
A holiday observed in several states, but not nationally, can be linked to several state calendars. For example, link a holiday to both the NSW and the ACT calendars if it applies in both.
{% endhint %}
{% endstep %}
{% endstepper %}

## Updating an existing Public Holiday setup

Earlier versions of this article told you to add a state suffix to the Holiday name, such as `Melbourne Cup (VIC) (Victoria)`, and to link every Holiday to `Maica Holidays`. With that setup, every state based holiday applies nationally.

If your organisation followed those instructions, update it as follows:

{% stepper %}
{% step %}
#### Create or map the state calendars you need

Create the state calendars you need, as described in [Create a calendar for each state](public-holiday-configuration.md#3.-create-a-calendar-for-each-state), or map your existing calendars in [Public Holiday Calendars](public-holiday-configuration.md#mapping-your-state-calendars).
{% endstep %}

{% step %}
#### Update state based Holidays

For each state based Holiday, click `Add/Remove`, remove `Maica Holidays`, and add the matching state calendar.
{% endstep %}

{% step %}
#### Confirm national Holidays

Leave national Holidays linked to `Maica Holidays` only.
{% endstep %}

{% step %}
#### Remove old or incorrectly named calendars

Deactivate any other active Business Hours whose name begins with `Maica Holidays`, and rename any state calendars that use full state names, unless you are mapping them by name instead.
{% endstep %}

{% step %}
#### Check calendar hours

Check that every calendar Maica reads, whether named by convention or mapped, is set to 24 hours on every day of the week.
{% endstep %}

{% step %}
#### Check state field values

Check that the **State** on your Locations, and the state fields on your Appointments, use the short state codes.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
You do not need to rename existing Holidays. The state suffix in a Holiday's name is ignored, so it does no harm, but you may remove it for clarity.
{% endhint %}

## Troubleshooting

| Symptom                                                       | Likely cause                                                                                                                 | Fix                                                                                                                            |
| ------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| A state holiday is treated as a Public Holiday in every state | The Holiday is linked to `Maica Holidays`                                                                                    | Remove `Maica Holidays` from the Holiday and link it to the state calendar instead                                             |
| Appointments in one state pick up another state's holidays    | A state calendar uses a full state name, or more than one calendar matches the state                                         | Map the calendar in **Public Holiday Calendars**, or rename state calendars to the bracketed short codes and remove duplicates |
| A state holiday is never treated as a Public Holiday          | The Location or Appointment state is blank or uses a full name, the state calendar is inactive, or a mapping line has a typo | Use the short state code, make sure the state calendar is active, and check the mapping line character for character           |
| Every date is treated as a Public Holiday                     | A holiday calendar is not set to 24 hours on every day                                                                       | Tick **24 Hours** for all seven days on every calendar Maica reads                                                             |
| A holiday period was costed incorrectly before the upgrade    | Costs calculated before the upgrade are not recalculated automatically                                                       | Re-cost the affected period                                                                                                    |
| Only part of a holiday is recognised                          | The Holiday was not created as **All Day**                                                                                   | Edit the Holiday and select **All Day**                                                                                        |

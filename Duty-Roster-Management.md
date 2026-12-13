# Duty Roster Management

The duty roster is the foundation of a soaring club's operations. Without a properly staffed duty crew, the club cannot reliably conduct flying operations. **Manage2Soar** provides an automated duty roster generator that takes into consideration member qualifications, availability, scheduling preferences, historical duty participation, and the staffing requirements of the club.

The person responsible for managing the duty roster is referred to as the *Rostermeister* throughout this documentation. This article is intended for the Rostermeister. Members looking for instructions on managing their own availability or exchanging duty assignments should refer to:
* [[Setting Your Duty Availability and Preferences]]
* [[Duty Swaps and Coverage]]

---

## 1. Preparing to Generate a Duty Roster

### How Far in Advance Should You Schedule?
Don't wait until the end of the month to generate the following month's duty roster! Members have commitments outside of the soaring club, and publishing early gives them time to plan around assignments and arrange coverage if needed.

* **General rule:** Publish the duty roster at least **one month** before the scheduling period begins.
* **Example:** If today is April 1, the May duty roster should already be published. By April 15, focus on June's operations rather than finishing May's roster.

### Generate Two Months at a Time
Generating **two consecutive months** at a time is strongly recommended. Although Manage2Soar supports generating up to 12 months, a two-month window balances scheduling flexibility with how reliable members' availability information is.

| Publication Deadline | Months Being Published |
| :--- | :--- |
| February 1 | March and April |
| April 1 | May and June |
| June 1 | July and August |
| August 1 | September and October |
| October 1 | November and December |

*(Adjust this schedule to match your club's operating season.)*

> [!TIP]
> **Why Two Months Are Better Than One:** Some members set their maximum monthly assignments to `0.5` (roughly once every other month). The scheduler calculates maximum assignments across the entire scheduling period and rounds fractional results up to the next whole number:
>
> | Max Monthly Assignments | One-Month Schedule | Two-Month Schedule |
> | :--- | :--- | :--- |
> | `0.5` | 1 | 1 |
> | `1.0` | 1 | 2 |
> | `1.5` | 2 | 3 |
> | `2.0` | 2 | 4 |
>
> Generating May and June separately can let a `0.5` member get assigned in both months; generating two months together caps them at 1 assignment across the span and gives the scheduler more dates to work with. Remember that limits are **maximums (ceilings)**, not guarantees.

### Remind Members to Update Their Availability
Before generating a roster, ask members to review their duty availability and preferences, and encourage them to keep blackout dates up to date year-round rather than waiting for reminders:
* Blackout dates (vacations, business travel, family commitments, conflicts)
* Preferred days of the week
* Maximum monthly duty assignments
* Preferred distribution of duty roles
* Willingness to work both days of a weekend
* Preferred and avoided duty partners
* Whether automatic duty assignments are temporarily suspended

For member-facing steps, point them to [[Setting Your Duty Availability and Preferences]].

### Verify Member Qualifications
The automatic scheduler relies on accurate membership records. For example, if a newly qualified tow pilot is not designated as a tow pilot in the membership system, the scheduler will not assign them to tow pilot slots; if someone is no longer qualified or authorized for a role, their record should be updated accordingly. Coordinate with club officers and the Membership Manager before generating a roster.

---

## 2. Establishing the Operating Calendar

Before generating assignments, confirm which days the club plans to operate using the club's configured operating calendar and operating season—such as regular Saturdays or Sundays, holidays, special training events, multi-day training weeks, or no-fly dates.

Review both dates and staffing requirements before generating assignments so you don't assign a full crew on a non-operating day. A typical aerotow operation may include:
* Duty Officer
* Assistant Duty Officer
* Duty Instructor
* Tow Pilot

*(Not every club uses the same duty positions.)*

---

## 3. Generating & Publishing a Proposed Duty Roster

```mermaid
flowchart TD
    A[Prep Calendar, Qualifications & Member Availability] --> B[Open Roster Proposal & Select Range]
    B --> C[Click Generate For Range]
    C --> D[Review Dates, Unfilled Slots & Fairness]
    D --> E{Satisfactory Proposal?}
    E -- No --> F[Use Roll Again or Adjust Manually]
    F --> D
    E -- Yes --> G[Verify Non-Overlapping Period & Click Accept & Publish]
    G --> H[Notifications & Calendar Invites Sent]
```

### Generating a Proposed Roster
Navigate to the duty roster management functions in the Duty Roster section of the website:
1. Open the **roster proposal** page.
2. Select the start and end months for the scheduling period.
3. Click **Generate For Range**.
4. Let the scheduler calculate the proposed assignments.
5. Review the resulting draft proposal.

Generating a proposal creates a working draft—it does **not** immediately publish assignments to members.

### How the Automatic Scheduler Works
Manage2Soar uses an optimization engine rather than random selection to fill required positions, share the workload fairly, and honor as many member preferences as possible:
* **Mandatory rules:** Role eligibility, blackout dates, suspended automatic assignments, maximum assignments per period, weekend two-day limits, and duty partner avoidance restrictions. If no eligible member satisfies all mandatory rules, a position may stay unfilled.
* **Preferences:** Preferred Saturdays/Sundays, preferred role mix, preferred duty partners, and spacing between assignments. Preferences guide optimization without acting like hard blackouts (for example, a Saturday-preferring member may still get a Sunday slot if it yields a stronger overall roster).
* **Fair distribution:** Considers both historical participation and the current period while accounting for role scarcity (for example, 3 tow pilots vs. 30 Duty Officers means tow pilots naturally fly duty more often). Multi-role members—such as an instructor who is also a tow pilot preferring 75% instructing and 25% towing—add scheduling flexibility.

### Reviewing the Proposed Roster
Never treat an automatically generated roster as ready to publish without reviewing it:
* **Operational dates:** Confirm operating days match the plan and remove dates that shouldn't have duty assignments (excluded dates stay excluded on regeneration).
* **Unfilled positions:** Click an unfilled slot to inspect diagnostics (unavailable members, assignment caps reached, suspensions, weekend/partner limits, or too few qualified members). Resolve by checking for stale availability, asking for volunteers, checking assignment limits, or reviewing whether the operation is viable—don't routinely push members past limits just to fill every slot, and escalate chronic shortages to club leadership.
* **Assignment distribution:** Watch for repeat assignments, tight spacing, or multi-role members stuck in one role before publishing.
* **Regenerating (*Roll Again*):** Use **Roll Again** to try another arrangement or after availability/qualification updates—keep in mind regenerating can overwrite manual edits made to that draft, so lock in a good base proposal before heavy manual tweaking.

### Manually Adjusting the Proposed Roster
Click a duty slot to pick a replacement when needed (for example, a volunteer, special training event, pairing a newly qualified member with an experienced one, or an unmodeled operational need). The proposal editor still enforces certain rules (such as blocking blackout dates), while other conflicts may show warnings—read warnings carefully, and have members update their own availability when practical rather than working around bad data.

### Publishing the Duty Roster
Once satisfied with the draft, click **Accept & Publish** after checking the scheduling period, operating dates, required roles, unfilled slots, manual edits, and potential overlaps with existing published assignments. Publishing saves assignments and sends member notifications and calendar invites.

> [!CAUTION]
> **Publishing Over an Existing Roster:** Publishing a proposed roster **replaces existing duty assignments within the selected scheduling period**—it does not merely fill blanks. For example, if May and June were published on April 1 and members arranged swaps or manual edits in April, publishing a June–July proposal on May 1 could overwrite already-published June assignments (including swaps). Keep new scheduling periods non-overlapping (such as July and August), and edit published assignments individually when fixing an already-published month.

---

## 4. Managing the Published Duty Roster

Publishing is just the start—plans shift, weather cancels days, and staffing changes. Check the published roster periodically so upcoming flying days stay covered.

* **Duty swaps and coverage:** Members should use the duty swap system to request coverage or trades (directed or broadcast) and accept offers. A member remains responsible for their assignment until coverage or a swap is confirmed. See [[Duty Swaps and Coverage]].
* **Post-publication availability changes:** Adding a new blackout date does **not** automatically cancel an existing assignment. Members must update blackout dates, request coverage/a swap, and confirm the transfer.
* **Manual changes to published assignments:** Use individual assignment management when a member gets sick, leaves the club, loses role qualification, an operational need shifts, or a slot is vacant—and communicate clearly with affected members, especially close to flight day.
* **Special operations:** Handle holidays, training weeks, visiting club events, competitions, or special intro flight days separately rather than regenerating an entire published period just to add them.
* **Surge staffing:** Watch upcoming demand against regular crew capacity and coordinate **surge instructor** and **surge tow pilot** positions based on your club's equipment, crew, and operational limits.

---

## 5. Duty Reminders & Delinquency Reporting

### Automatic Duty Reminders
Manage2Soar sends automatic reminders ahead of assignments—including at **14 days**, **7 days**, **3 days**, and **1 day** out—helping members spot conflicts early and arrange coverage, though they don't replace checking upcoming operations and open slots.

### Duty Delinquency Reporting
The duty delinquency report helps leadership spot active flying members who aren't contributing to duty operations, but treat it as an **investigative starting point**, not automatic proof of non-compliance:
* **Check context first:** New qualification, new/returning member, approved duty exemption, temporary suspension of automatic assignments, weather/cancelled operations, unrecorded duty, other club duties, or simply not being selected often by the scheduler.
* **Scheduled vs. actual duty:** A published roster shows *planned* duty, while a completed logsheet shows *actual* duty after swaps, substitutions, or cancellations—use both when evaluating participation.

---

## 6. Recommended Rostermeister Routine

| Phase | Checklist |
| :--- | :--- |
| **Before Each Cycle** | Remind members to update availability; verify qualifications; check operating calendar and exclusions; pick two consecutive unpublished months. |
| **During Generation** | Generate proposal; inspect unfilled slots and diagnostics; review fairness/distribution; use **Roll Again** or manual edits if needed; check for overlaps; publish at least **one month** ahead. |
| **During the Season** | Watch upcoming days for gaps; encourage duty swaps; coordinate surge staffing; make targeted assignment edits; investigate delinquency carefully; start the next cycle early. |

---

## 7. Common Mistakes to Avoid

| Mistake | Better Practice |
| :--- | :--- |
| Waiting until the last minute to generate | Publish at least one month before the scheduling period starts. |
| Generating only one month at a time | Generate two consecutive months together to support fractional limits (`0.5`, `1.5`) and flexibility. |
| Regenerating an already published month | Make individual assignment edits instead of overwriting published months. |
| Treating preferences like blackouts | Keep preferences separate from mandatory blackout dates and rules. |
| Assuming max assignments are guaranteed | Treat assignment limits as caps, not quotas. |
| Ignoring unfilled positions | Check diagnostics and address root causes or staffing limits. |
| Manually brokering every swap | Have members use the duty swap system and confirm transfers. |
| Assuming new blackouts cancel assignments | Require members to arrange coverage for existing assignments. |
| Treating delinquency reports as final judgment | Review individual circumstances and logsheet history first. |

---

## Related Documentation

* [[Setting Your Duty Availability and Preferences]]
* [[Duty Swaps and Coverage]]
* [[Club Operations]]
* [[Member Guide]]
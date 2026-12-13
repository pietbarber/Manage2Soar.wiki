# Duty Roster Management

The duty roster is the foundation of a soaring club's operations. Without a properly staffed duty crew, the club cannot reliably conduct flying operations.

Manage2Soar provides an automated duty roster generator that takes into consideration member qualifications, availability, scheduling preferences, historical duty participation, and the staffing requirements of the club.

The person responsible for managing the duty roster is referred to as the **Rostermeister** throughout this documentation.

This article is intended for the Rostermeister. Members looking for instructions on managing their own availability or exchanging duty assignments should refer to:

- [[Setting Your Duty Availability and Preferences]]
- [[Duty Swaps and Coverage]]

## 1. Preparing to Generate a Duty Roster

### How Far in Advance Should You Schedule?

Don't wait until the end of the month to generate the following month's duty roster!

Members have commitments outside of the soaring club. Publishing the duty roster well in advance gives members an opportunity to plan around their assignments and arrange coverage if necessary.

As a general rule, the duty roster should be published at least one month before the beginning of the scheduling period.

If today is April 1, the May duty roster should already be published. By April 15, your attention should be on June's operations, not on trying to finish May's duty roster.

### Generate Two Months at a Time

It is strongly recommended that the Rostermeister generate two consecutive months of duty assignments at a time.

Although Manage2Soar supports generating a roster for up to 12 months, generating two months at a time provides a good balance between scheduling flexibility and the reliability of members' availability information.

Consider the following example publication schedule:

| Publication Deadline | Months Being Published |
| --- | --- |
| February 1 | March and April |
| April 1 | May and June |
| June 1 | July and August |
| August 1 | September and October |
| October 1 | November and December |

Adjust this schedule to accommodate your club's operating season.

### Why Two Months Are Better Than One

Some members have indicated that they can only perform duty once every other month. They express this preference by setting their maximum monthly assignments to 0.5.

The scheduler calculates the maximum number of assignments across the entire scheduling period, rounding fractional results up to the next whole number.

For example:

| Maximum Monthly Assignments | One-Month Schedule | Two-Month Schedule |
| --- | ---: | ---: |
| 0.5 | 1 | 1 |
| 1.0 | 1 | 2 |
| 1.5 | 2 | 3 |
| 2.0 | 2 | 4 |

If the Rostermeister generates May and June independently, a member with a maximum monthly assignment setting of 0.5 could potentially receive an assignment in both months.

By generating May and June together, the automatic scheduler limits that member to one assignment across the two-month period. It also has more available dates from which to choose.

Remember that these settings represent maximum assignments, not guaranteed assignments. A member who specifies 0.5 assignments per month is not guaranteed to receive an assignment every two months.

Generating two months together gives the scheduler more flexibility to distribute assignments fairly while respecting members' limitations.

### Remind Members to Update Their Availability

Before generating the duty roster, send a reminder to the membership asking them to review their duty availability and preferences.

Members should review:

- Blackout dates for vacations, business travel, family commitments, and other conflicts.
- Preferred days of the week.
- Maximum monthly duty assignments.
- Preferred distribution of duty roles.
- Whether they are willing to perform duty on both days of a weekend.
- Preferred and avoided duty partners.
- Whether automatic duty assignments should be temporarily suspended.

Encourage members to maintain their blackout dates throughout the year, rather than waiting for the Rostermeister to request updates.

For instructions on these settings, refer members to [[Setting Your Duty Availability and Preferences]].

### Verify Member Qualifications

The automatic scheduler depends on the accuracy of the membership records.

For example, if a newly qualified tow pilot has not been designated as a tow pilot in the membership system, the scheduler will not consider that member for tow pilot assignments.

Similarly, if somebody is no longer qualified or authorized to perform a particular duty, their membership record should be updated accordingly.

Coordinate with the appropriate club officers and Membership Manager to ensure that duty qualifications are accurate before generating the roster.

## 2. Establishing the Operating Calendar

Before generating assignments, determine which days the club intends to conduct operations.

The roster generator takes into consideration the club's configured operating calendar and operating season.

Depending on your club, this may include:

- Regular Saturday operations.
- Regular Sunday operations.
- Holiday operations.
- Special training events.
- Extended periods of operation, such as a week of training.
- Dates when the club does not intend to operate.

The staffing requirements of each operation depend on the club's configuration. A typical aerotow operation might require:

- Duty Officer
- Assistant Duty Officer
- Duty Instructor
- Tow Pilot

Not every club uses the same duty positions.

Review the dates and staffing requirements before generating assignments. There is little benefit in assigning an entire duty crew to a day when the club has no intention of flying.

## 3. Generating a Proposed Duty Roster

Navigate to the duty roster management functions from the Duty Roster section of the website.

The roster generation functions are intended for authorized roster managers.

To generate a proposed duty roster:

1. Open the roster proposal page.
2. Select the beginning and ending months of the desired scheduling period.
3. Click **Generate For Range**.
4. Allow the scheduler to calculate the proposed assignments.
5. Review the resulting proposed duty roster.

Generating a proposed roster does not immediately publish the assignments to the membership.

The proposal is a working draft that the Rostermeister can review and modify before accepting it.

### How the Automatic Scheduler Works

Manage2Soar uses an optimization engine to evaluate possible duty assignments across the selected scheduling period.

The scheduler is not simply selecting random members from a list of available people.

It attempts to produce a roster that fills the required duty positions, distributes the workload fairly, and accommodates as many member preferences as possible.

Some scheduling rules are mandatory. Others are preferences that the scheduler attempts to satisfy.

### Mandatory Scheduling Rules

The automatic scheduler must respect restrictions such as:

- Eligibility for the assigned duty role.
- Member blackout dates.
- Suspension of automatic duty assignments.
- Maximum assignments for the scheduling period.
- Restrictions against working both days of a weekend.
- Duty partner avoidance restrictions.

These restrictions limit the assignments that the scheduler is permitted to make.

If no suitable member can be found without violating a mandatory restriction, a duty position may remain unfilled.

### Scheduling Preferences

Other member preferences influence the scheduler's decisions without necessarily preventing an assignment.

These include:

- Preferred Saturdays or Sundays.
- Preferred distribution of duty roles.
- Preferred duty partners.
- Spacing between duty assignments.

For example, a member who prefers Saturday operations may still receive a Sunday assignment if that produces a better overall roster.

A preference is not the same thing as a blackout date.

### Distributing Duty Assignments Fairly

The scheduler considers historical duty participation as well as assignments within the proposed scheduling period.

The objective is to avoid repeatedly assigning the same small group of members while other eligible members rarely perform duty.

However, fairness does not necessarily mean that every member receives exactly the same number of assignments.

Consider a club with 30 qualified Duty Officers but only three Tow Pilots. The Tow Pilots may need to perform duty more frequently simply because fewer members are qualified to fill those positions.

Members who are qualified for multiple roles introduce additional scheduling flexibility.

For example, an instructor who is also a tow pilot may prefer to spend 75% of their duty assignments instructing and 25% towing. The scheduler attempts to accommodate that preference while ensuring that both positions are adequately staffed.

The scheduler balances the needs of the club against the availability and preferences of the membership.

## 4. Reviewing the Proposed Duty Roster

Do not assume that an automatically generated roster is ready for publication without reviewing it.

The Rostermeister remains responsible for evaluating the proposed assignments.

### Review Operational Dates

Verify that the proposed roster includes the dates on which the club intends to operate.

Remove any dates that should not have duty assignments.

Dates excluded from the proposal remain excluded when the proposal is regenerated.

### Review Unfilled Duty Positions

An unfilled duty position does not necessarily indicate a problem with the software.

It may indicate that the scheduler cannot find an eligible member without violating one or more mandatory scheduling restrictions.

Click on an unfilled duty position to review the available diagnostic information.

Possible explanations include:

- All qualified members are unavailable on that date.
- Available members have reached their maximum assignment limits.
- Members have suspended automatic assignments.
- Weekend assignment restrictions prevent additional assignments.
- Duty partner restrictions prevent otherwise possible assignments.
- There are insufficient qualified members to meet the club's staffing requirements.

The diagnostic information can help the Rostermeister understand why a position remains vacant.

### Resolving Unfilled Positions

If the scheduler cannot fill a duty position, consider the following approaches:

- Ask qualified members whether they are available to volunteer.
- Determine whether a member's availability information is out of date.
- Ask members whether they are willing to adjust their assignment limits.
- Review whether the club has sufficient qualified members for the planned operation.
- Consider whether the operation should be conducted at all.

Do not routinely ask members to increase their assignment limits simply to make the roster generator produce a completely filled schedule.

Persistent staffing shortages may indicate a broader organizational problem that should be addressed by the club's leadership.

### Review the Distribution of Assignments

Look for situations where:

- A small number of members appear repeatedly.
- Members receive assignments unusually close together.
- Members qualified for multiple roles are consistently assigned to only one role.
- The same members appear to be carrying a disproportionate share of the workload.

Some of these situations may be unavoidable, particularly in smaller clubs.

The Rostermeister should understand why they occur before publishing the roster.

### Generating Another Proposal

If the proposed roster is not satisfactory, you can use **Roll Again** to generate another proposal.

This provides an opportunity to explore an alternative arrangement of assignments.

You may also regenerate the proposal after members have updated their availability or after membership qualifications have been corrected.

Be aware that regenerating the proposal may replace manual adjustments made to the previous proposal. It is generally better to settle on a satisfactory automatically generated roster before making extensive manual changes.

## 5. Manually Adjusting the Proposed Roster

The Rostermeister can modify individual assignments before publishing the roster.

Click on the duty position that needs to be changed and select an appropriate replacement.

Manual adjustments may be useful when:

- A member has volunteered for a particular date.
- A special training event requires particular personnel.
- A newly qualified member should work alongside an experienced member.
- The Rostermeister knows about an operational requirement that is not represented in the scheduling preferences.
- An otherwise satisfactory proposal needs a small number of corrections.

The system continues to enforce certain restrictions when making manual assignments. For example, assigning a member to a date on which they have recorded a blackout is not permitted in the proposal editor.

Other scheduling conflicts may produce warnings.

Read these warnings carefully before proceeding. Do not assume that every restriction enforced by the automatic scheduler is also enforced in exactly the same way during manual editing.

Whenever practical, have members correct their own availability information rather than working around inaccurate preferences.

## 6. Publishing the Duty Roster

Once you are satisfied with the proposed roster, click **Accept & Publish**.

Before publishing, verify that:

- The selected scheduling period is correct.
- The proposed dates match the club's operating calendar.
- Required duty positions have been reviewed.
- Unfilled positions have been investigated.
- Manual adjustments are complete.
- Existing published assignments will not be unintentionally replaced.

Publishing saves the duty assignments and sends notifications to assigned members, including calendar invitations.

Members can then review their assignments on the duty roster.

### WARNING: Publishing Over an Existing Roster

**Publishing a proposed duty roster replaces existing duty assignments within the selected scheduling period.**

The roster generator is not simply filling empty positions in an existing roster.

Consider the following scenario:

The Rostermeister published the May and June duty roster on April 1.

During April, several members arranged duty swaps, and the Rostermeister made additional manual adjustments to the published roster.

On May 1, the Rostermeister decides to generate the June and July duty roster.

Publishing this new proposal could replace the existing June assignments, including assignments that members had already arranged through the duty swap system.

Avoid overlapping previously published scheduling periods.

In this example, the next scheduling period should be July and August, leaving the published May and June assignments intact.

If an already published roster requires corrections, use the individual assignment management functions rather than regenerating the entire scheduling period.

## 7. Managing the Published Duty Roster

Publishing the duty roster is not the end of the Rostermeister's responsibilities.

Members' circumstances change. Operations may be added or cancelled. Additional staffing may become necessary.

The Rostermeister should periodically review the published roster to ensure that upcoming operations remain adequately staffed.

### Duty Swaps and Coverage

Members who cannot perform an assigned duty should normally arrange their own coverage using the duty swap system.

Manage2Soar allows members to:

- Request coverage for an existing assignment.
- Request a trade with another member.
- Direct a request to a particular member.
- Broadcast a request to eligible members.
- Accept offers to exchange assignments.

The system manages the resulting changes to the published duty roster.

This reduces the administrative burden on the Rostermeister and gives members responsibility for managing their own commitments.

A member remains responsible for their original assignment until coverage or a trade has been confirmed.

For detailed instructions, see [[Duty Swaps and Coverage]].

### Changes to Member Availability After Publication

Members may update their blackout dates after the roster has been published.

However, entering a new blackout date does not automatically remove an existing duty assignment.

For example, a member who discovers that they must travel on an assigned duty day should:

1. Update their blackout dates.
2. Request coverage or a duty swap for the existing assignment.
3. Confirm that the assignment has been transferred.

The Rostermeister should encourage members to follow this process rather than assuming that a newly entered blackout date cancels their duty obligation.

### Manual Changes to Published Assignments

Occasionally, the Rostermeister may need to intervene directly.

Examples include:

- A member has become ill.
- A member has left the club.
- A member is no longer qualified for an assigned role.
- An operational requirement has changed.
- A vacant position needs to be filled.

Use the duty roster's individual assignment management functions to make these corrections.

Ensure that affected members understand any changes to their assignments, particularly when changes occur shortly before an operation.

### Adding Special Operations

Special operations may require staffing outside the regular operating schedule.

Examples include:

- Holiday operations.
- A week of training.
- Visiting club events.
- Competitions.
- Special introductory flight events.

Review the staffing requirements for these operations separately.

Avoid regenerating an entire published scheduling period merely to accommodate an additional operation.

### Surge Staffing

The number of members intending to fly on a particular day may exceed the capacity of the regularly scheduled duty crew.

Manage2Soar supports additional staffing through surge instructor and surge tow pilot positions.

Monitor upcoming operations and the number of members intending to fly.

When additional staffing is necessary, coordinate with qualified members to ensure that the club can accommodate the anticipated demand.

The club's configured surge staffing thresholds should reflect its equipment, personnel, and operational capacity.

## 8. Duty Reminders

Manage2Soar automatically sends reminders to members about upcoming duty assignments.

Reminders are sent at intervals leading up to the operation, including:

- 14 days before the assignment.
- 7 days before the assignment.
- 3 days before the assignment.
- 1 day before the assignment.

These reminders give members an opportunity to identify conflicts and arrange coverage before the day of operations.

Automatic reminders reduce the amount of manual communication required from the Rostermeister.

However, they are not a substitute for monitoring upcoming operations, especially when duty positions remain vacant.

## 9. Duty Delinquency Reporting

The duty delinquency report helps club leadership identify active flying members who may not be contributing to the club's duty operations.

This report can be useful for identifying situations where members regularly take advantage of club operations without participating in the work required to make those operations possible.

However, the report should be treated as an investigative tool, not as an automatic determination that a member has failed to meet their obligations.

### Investigating Apparent Delinquency

Before contacting a member about their duty participation, consider whether:

- The member is newly qualified for a duty position.
- The member recently joined or returned to the club.
- The member has an approved exemption from duty.
- The member has temporarily suspended automatic assignments for legitimate reasons.
- The member's scheduled operations were cancelled.
- The member performed duty that was not accurately recorded.
- The member has other club responsibilities that satisfy the club's duty requirements.
- The automatic scheduler has not assigned the member sufficient opportunities to perform duty.

A member who has made themselves available but has not been selected by the automatic scheduler should not automatically be considered delinquent.

Club leadership should evaluate individual circumstances and apply the club's established policies.

### Scheduled Duty Versus Actual Duty

Being assigned to a duty position and actually performing that duty are different things.

Weather cancellations, duty swaps, last-minute substitutions, and changes in operational staffing can all affect who actually performs duty.

Accurate recording of the duty crew in the daily logsheet is therefore important.

The published duty roster represents the planned operation. The completed logsheet represents the actual operation.

Both are useful when evaluating a member's duty participation.

## 10. Recommended Rostermeister Routine

### Before Each Scheduling Cycle

- Remind members to update their availability.
- Verify that membership qualifications are current.
- Review the club's operating calendar.
- Identify special events and dates that should be excluded.
- Select two consecutive, previously unpublished months.

### During Roster Generation

- Generate the proposed roster.
- Review unfilled positions and diagnostic information.
- Review the distribution of assignments.
- Regenerate the proposal if necessary.
- Make final manual adjustments.
- Verify that no previously published assignments will be unintentionally replaced.
- Publish the roster at least one month before the scheduling period begins.

### Throughout the Operating Season

- Monitor upcoming operations for vacant duty positions.
- Encourage members to use the duty swap system.
- Coordinate additional staffing when necessary.
- Make individual corrections to published assignments.
- Review duty participation and investigate apparent delinquency.
- Prepare for the next scheduling cycle well before it is due.

## 11. Common Mistakes to Avoid

| Mistake | Recommended Practice |
| --- | --- |
| Generating the roster at the last minute | Publish at least one month in advance. |
| Generating only one month at a time | Generate two consecutive months together to better accommodate fractional assignment limits. |
| Regenerating an already published month | Make individual corrections to existing assignments. |
| Treating member preferences as mandatory restrictions | Understand the difference between preferences and blackout dates. |
| Assuming maximum assignments are guaranteed assignments | Remember that assignment limits are ceilings, not quotas. |
| Ignoring unfilled duty positions | Review the diagnostic information and investigate staffing shortages. |
| Personally arranging every duty swap | Encourage members to use the duty swap system. |
| Assuming new blackout dates cancel existing assignments | Require members to arrange coverage for existing assignments. |
| Treating the delinquency report as definitive | Investigate individual circumstances before taking action. |

## Related Documentation

- [[Setting Your Duty Availability and Preferences]]
- [[Duty Swaps and Coverage]]
- [[Club Operations]]
- [[Member Guide]]
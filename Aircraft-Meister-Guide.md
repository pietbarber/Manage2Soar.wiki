# Aircraft Meister Guide

Aircraft meisters play an important role in keeping the club's aircraft safe, airworthy, and available for flying operations. [Manage2Soar](https://github.com/pietbarber/Manage2Soar) provides tools to manage reported maintenance issues, track inspection deadlines, monitor towplane oil-change requirements, and maintain a history of reported discrepancies and their resolutions.

This guide is intended for members designated as aircraft meisters. For instructions on submitting discrepancies, see [Reporting Maintenance Issues](https://github.com/pietbarber/Manage2Soar/wiki/Reporting-Maintenance-Issues).

> [!IMPORTANT]
> **Authority & Airworthiness Limits:** Being designated as an aircraft meister in Manage2Soar does not confer additional privileges under aviation regulations, nor does Manage2Soar replace official aircraft maintenance records, airworthiness directives, manufacturer instructions, or required return-to-service approvals.

---

## Responding to Discrepancies & Groundings

When a member submits a maintenance report, Manage2Soar notifies assigned aircraft meisters immediately via email and website notifications (and notifies tow pilots for towplane issues)—without waiting for daily logsheet closeout.

```mermaid
flowchart TD
    A[Maintenance Notification Received] --> B[Review Report, Photos & Urgency]
    B --> C{Is Aircraft Grounded?}
    C -- Yes --> D[Verify Grounding & Alert Duty Officer if Active]
    C -- No --> E[Evaluate Urgency & Re-check Grounding Risk]
    D --> F[Coordinate Inspection or Repair]
    E --> F
    F --> G{All Grounding Issues Cleared & Approved?}
    G -- No --> H[Keep Grounded & Leave Open]
    G -- Yes --> I[Record Detailed Resolution Notes & Verify Status]
```

### Handling Grounded Aircraft & Return to Service

* **Automatic logsheet protection:** Grounded aircraft are removed from normal flight selection in the logsheet until resolved.
* **Multiple groundings:** An aircraft can have more than one active grounding issue. Review *all* open issues before clearing the final grounding item—resolving one discrepancy does not clear others.
* **No defect found:** If an inspection cannot reproduce the issue or finds normal operation, document the investigation and findings rather than dismissing it or writing `"Fixed"`. Leave the issue open if safety implications remain uncertain.

> [!WARNING]
> Never resolve a grounding issue or return an aircraft to service simply because of operational demand or upcoming flying events. Resolving an issue in Manage2Soar is **not** a legal authorization to return an aircraft to service.

> [!TIP]
> **Write Useful Resolution Notes:** Include what you found, corrective actions taken, completion date, who performed or approved the work, references to official maintenance records, and any follow-up—for example: `2026-06-17: Intermittent front-seat PTT traced to damaged stick wiring, repaired by authorized maintenance, functional radio check passed; see official maintenance log.`

---

## Core Duties & Permissions

Permissions are scoped to **individual aircraft** assigned to you (unless you hold superuser administrator access). If your assignments or permissions look wrong, contact your club's website administrator.

| Area | Key Actions & Expectations |
| :--- | :--- |
| **Maintenance Issues** | Review new reports promptly (even on non-flying days), contact reporters for details, coordinate repairs, and record mandatory resolution notes. |
| **Maintenance Deadlines** | Track annuals, transponders, and recurring/calendar items; update deadlines only **after** inspections are completed and official records are updated—never merely when scheduled. |
| **Towplane Oil Changes** | Monitor operating time from daily logsheet closeout and update oil-change thresholds after maintenance using aircraft/engine-specific intervals (watch for busy training weeks). |
| **Maintenance History** | Use past reports and resolution notes to spot recurring issues (such as intermittent wiring/radio faults), plan parts, or prepare for annuals. |
| **Club Coordination** | Flag expected downtime early ahead of training weeks, competitions, intro flight days, or busy weekends so the [Duty Roster Management] and [Club Operations] crews aren't surprised. |
| **Handing Off an Aircraft** | Review open issues, groundings, deadlines, oil thresholds, recurring faults, parts orders, and official logs with the incoming meister, and update assignments via the site administrator. |

---

## Recommended Routine at a Glance

| Cadence | Focus |
| :--- | :--- |
| **On New Report** | Check urgency, verify grounding/logsheet status, contact reporter if needed, and alert the Duty Officer directly for urgent/active-ops issues. |
| **Before Flying Days** | Review open issues, groundings, upcoming deadlines, towplane oil margins, and expected aircraft availability. |
| **After Maintenance** | Confirm official maintenance records are complete, enter thorough resolution notes, update deadlines/oil thresholds, and verify availability status. |
| **Periodically / Seasonal** | Audit long-open or recurring issues, plan upcoming inspections, and coordinate long-range downtime with club leadership. |

---

## Common Mistakes to Avoid

| Mistake | Better Practice |
| :--- | :--- |
| Waiting until the next flying day to check alerts | Review notifications promptly and notify the Duty Officer directly for urgent items. |
| Entering `"Fixed"` as a resolution | Document findings, corrective action, date, sign-off/authority, and log references. |
| Advancing a deadline when an inspection is merely booked | Update deadlines only after work is completed and official records reflect it. |
| Treating Manage2Soar as the official maintenance logbook | Keep official aircraft maintenance logs and regulatory approvals separately. |

---

## Related Documentation

* [Aircraft and Equipment Maintenance]
* [Reporting Maintenance Issues]
* [Aircraft Status and Maintenance History]
* [Club Operations]
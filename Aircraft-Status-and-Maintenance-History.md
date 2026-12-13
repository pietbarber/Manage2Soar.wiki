# Aircraft Status and Maintenance History

Before using club aircraft, members should familiarize themselves with the aircraft's current operational status and any outstanding maintenance discrepancies. **Manage2Soar** provides tools for reviewing aircraft availability, outstanding maintenance issues, previously resolved discrepancies, and upcoming maintenance requirements.

> [!IMPORTANT]
> **Operational & Airworthiness Disclaimer:** An aircraft shown as available in Manage2Soar is not necessarily airworthy. Manage2Soar supplements—and does not replace—official aircraft maintenance logs, FAA regulations, airworthiness directives, manufacturer instructions, required maintenance approvals, or the pilot's legal responsibility to verify airworthiness and complete preflight checks before flight.

---

## Start Here: Before Using a Club Aircraft

Follow this decision flow and checklist before flying or planning around a club aircraft:

```mermaid
flowchart TD
    A[Check Aircraft Status in Manage2Soar] --> B{Grounded or Expired Deadline?}
    B -- Yes --> C[Do Not Fly / Verify Official Records & Meister]
    B -- No --> D{Open Non-Grounding Issues?}
    D -- Yes --> E[Review Details, Photos & Safety Impact]
    D -- No --> F[Proceed to Preflight Inspection]
    E --> G{Any Concern or Ambiguity?}
    G -- Yes --> H[Consult Maintenance / Meister Before Flight]
    G -- No --> F
    F --> I{Discrepancy Found?}
    I -- Yes --> J["Log Report via [[Reporting Maintenance Issues]]"]
    I -- No --> K[Cleared for Planned Flight]
```

1. **Review operational status:** Check the aircraft's current status and availability in Manage2Soar.
2. **Inspect maintenance items:** Look for open discrepancies, accompanying photos, and approaching or expired deadlines.
3. **Verify grounding status:** Confirm the aircraft is not grounded and never work around a grounding restriction.
4. **Check official records when needed:** If a deadline is expired or status looks questionable, verify official maintenance records and consult the aircraft meister.
5. **Perform preflight checks:** Complete required preflight inspections and consult maintenance personnel if anything is unclear.

> [!TIP]
> **Spot a New Problem?** If you discover a discrepancy before, during, or after a flight, file a report under [[Reporting Maintenance Issues]].

---

## Understanding Availability, Issues & History

### Availability & Grounding
* **Available:** Not excluded from normal logsheet selection by system availability rules—but may still have non-grounding open issues that pilots should review before flight.
* **Grounded:** Removed from normal logsheet selection until addressed and cleared with proper maintenance approvals. Never bypass or work around grounded status; contact the aircraft meister if you believe a grounding is wrong.
* **Multiple issues:** An aircraft can carry several open discrepancies at once (a mix of grounding and non-grounding). Resolving one item does not automatically clear others or return the aircraft to service.

### Reviewing Open & Resolved Issues
* **Open discrepancies:** Check the affected aircraft/equipment, description, report date, grounding flag, photos, and current status. Lack of a grounding flag does not automatically prove an issue is safe—ask maintenance if unsure.
* **Resolved discrepancies & history:** Read the required **resolution notes** rather than relying only on the resolved status. Historical notes help trace recurring symptoms (such as intermittent radio/wiring faults) and give meisters context when a problem returns.

> [!NOTE]
> **Example — Non-Grounding vs. Grounding vs. History:**
> * **Non-grounding:** A glider storage cover with a damaged zipper can be coordinated for repair while the glider remains flyable, assuming all other airworthiness requirements are met.
> * **Grounding:** A damaged canopy latch grounds the aircraft in the logsheet while the Duty Officer adjusts dispatch and the aircraft meister coordinates repairs.
> * **Recurring history:** Seeing past resolution notes on intermittent radio wiring helps a pilot document prior repairs in a new report instead of treating a repeat symptom as brand-new.

---

## Deadlines, Towplane Oil & Operational Planning

| Area | What to Watch & Plan For |
| :--- | :--- |
| **Maintenance Deadlines** | Track annuals, transponders, recurring inspections, and towplane oil changes. Watch upcoming deadlines ahead of training weeks, competitions, intro flight days, or busy weekends; verify expired deadlines against official logs and the aircraft meister. |
| **Towplane Oil Changes** | Compare recent operating hours and oil-change thresholds against expected utilization—12 hours remaining can go quickly during an intensive training week. |
| **Operational Planning** | Duty Officers should review available gliders, towplanes, groundings, open items, deadlines, and expected downtime *before* flight operations start so training or dispatch limits aren't discovered at the field. |
| **Inspection Prep** | Before an annual or scheduled inspection, aircraft meisters can review open issues, recurring faults, pilot notes, and utilization trends alongside official inspection requirements. |

---

## How Different Records Fit Together

| Record / Concept | Purpose |
| :--- | :--- |
| **Aircraft maintenance history** | Tracks reported discrepancies and their recorded resolutions. |
| **Aircraft flight history** | Records flying activity (helpful context, but not automatically authoritative for every maintenance time requirement). |
| **Maintenance deadlines** | Flags upcoming inspection and recurring maintenance milestones. |
| **Aircraft operational status** | Shows current availability for club flight operations. |
| **Official aircraft maintenance records** | Serve as the authoritative legal record of maintenance, inspections, and approvals. |

---

## Keeping Data Accurate & Avoiding Pitfalls

Accurate records depend on timely input from everyone:
* **All Members:** Report discrepancies promptly with clear descriptions and photos, note recurring issues, and flag inaccurate status data.
* **Duty Officers:** Check status before ops, communicate new issues, adjust dispatch when aircraft are unavailable, and record accurate operating times at logsheet closeout.
* **Aircraft Meisters:** Review open items regularly, write thorough resolution notes, maintain deadlines and towplane oil thresholds, investigate recurring faults, and flag expected downtime early.

| Common Mistake | Better Practice |
| :--- | :--- |
| Treating "Available" as guaranteed airworthy | Check open discrepancies, deadlines, and complete preflight inspections. |
| Assuming every open item grounds the aircraft | Check grounding status and evaluate safety impact carefully. |
| Ignoring non-grounding items or recurring faults | Review safety implications, reference prior history, and consult maintenance when needed. |
| Waiting until arrival at the airport to check status | Review availability, deadlines, and oil margins in advance. |
| Treating Manage2Soar as the official logbook | Keep and verify official aircraft maintenance records separately. |

---

## Related Documentation

* [[Aircraft and Equipment Maintenance]]
* [[Reporting Maintenance Issues]]
* [[Aircraft Meister Guide]]
* [[Club Operations]]
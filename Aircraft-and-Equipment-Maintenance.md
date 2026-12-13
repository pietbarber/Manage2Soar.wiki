# Aircraft and Equipment Maintenance

Use **Manage2Soar** to report aircraft, glider, towplane, winch, or ground-equipment discrepancies promptly so issues are triaged, tracked, and resolved safely.

> [!IMPORTANT]
> **Airworthiness & Operational Disclaimer:** Manage2Soar supports maintenance tracking and club coordination, but does not replace official aircraft maintenance logs, FAA regulations, or a pilot's legal responsibility to verify airworthiness before flight.

---

## Start Here: What to Do When You Discover a Problem

Follow the decision flow below whenever you spot a defect, abnormal wear, instrument issue, or equipment problem:

```mermaid
flowchart TD
    A[Discover Maintenance Issue] --> B{Is safe operation in doubt?}
    B -- Yes --> C[Stop using equipment immediately]
    B -- No --> D[Note discrepancy for reporting]
    C --> E{Are flying operations underway?}
    D --> E
    E -- Yes --> F[Inform Duty Officer immediately]
    E -- No --> G[Submit Maintenance Report in Manage2Soar]
    F --> G
    G --> H{Should aircraft be removed from service?}
    H -- Yes --> I[Select Grounding Option and alert leadership]
    H -- No --> J[Aircraft Meister notified for triage]
```

1. **Prioritize safety:** If safe operation is in doubt, stop using the aircraft or equipment right away.
2. **Alert active operations:** If flying operations are underway, notify the **Duty Officer** immediately so dispatch and flight assignments can be adjusted.
3. **Log a Maintenance Report:** Submit a report in **Manage2Soar** with clear, factual details (what happened, when, under what conditions, and any warning signs or error readings).
4. **Apply grounding when needed:** If the equipment should not fly or operate until addressed, select the appropriate **Grounding Option** in the report and notify club/maintenance leadership directly.
5. **Follow triage:** Once submitted, the **Aircraft Meister** and maintenance team review and prioritize the issue.

> [!TIP]
> **Writing Helpful Reports:** Stick to observable facts and exact symptoms (for example, stick position, instrument indications, leaks, or unusual noises) rather than guessing the root cause.

---

## Grounding & Availability

* **Grounding a report** flags an item as unavailable for use until the condition is resolved or cleared through proper maintenance channels.
* **During active flight days**, always pair a grounding report with a direct verbal heads-up to the **Duty Officer** so ground crews and dispatchers aren't caught off guard.
* **Do not clear or unground** equipment yourself unless you hold the proper authority and sign-off role for that item.

> [!WARNING]
> Never fly or operate an aircraft or piece of club equipment that has an active grounding condition or an unresolved safety-of-flight discrepancy.

---

## Who Is Responsible for What?

| Role | Responsibility |
| :--- | :--- |
| **Members & Pilots** | Spot discrepancies, stop using unsafe gear, notify the Duty Officer during ops, and file accurate Maintenance Reports in Manage2Soar. |
| **Duty Officer** | Manages day-of flight operations, adjusts aircraft/tow/launch availability during active flying, and coordinates urgent safety notifications. |
| **Aircraft Meister** | Oversees maintenance triage, prioritizes work across the fleet, and coordinates repairs and follow-up. |
| **Qualified Mechanics / Inspectors** | Perform inspections, repairs, and formal airworthiness / return-to-service sign-offs in accordance with applicable rules. |

---

## Notes for Wiki Editors

* Keep instructions aligned with current **Manage2Soar** workflows and club operating procedures rather than planned or unimplemented features.
* Update role names and links whenever club maintenance procedures or wiki page titles change.
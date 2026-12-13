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
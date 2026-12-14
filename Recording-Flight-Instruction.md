# Recording Flight Instruction

← [[Flight Training and Instruction]]

An instruction report records what you covered with a student, how the student performed, and what should come next. It helps the student review the session and gives other instructors useful context for future training.

> [!IMPORTANT]
> **Reports vs. Official Authorizations:** Lesson scores and recorded feedback in Manage2Soar do **not** by themselves grant solo authorization, establish practical-test readiness, or replace official endorsements and regulatory records. A flight appearing in the flight log also does not automatically mean its instruction report has been filed.

---

## Session Grouping & Workflow

### One Report per Student, Instructor, and Day
Manage2Soar groups flights with the same student and instructor on the same date into one instruction session. Complete **one report** for that session—even if you flew together several times (for example, eight flights with the same student on one day belong in one report). Use the narrative and lesson assessments to describe the session as a whole, including meaningful differences between flights. Flights with a different instructor are covered by that instructor's separate report.

```mermaid
flowchart TD
    A[Session Completed] --> B{How to Open Report?}
    B -- Pending List --> C[Instructor Tools -> Instructor Home -> Fill Report]
    B -- Notification --> D[Click Report Link in Top Notification]
    C --> E[Confirm Student & Date]
    D --> E
    E --> F[Write Session Summary & Lesson Scores]
    F --> G[Add Qualifications & Priority Flags if Needed]
    G --> H[Review & Click Save Complete Session]
```

### Opening a Pending Report
1. Open **Instructor Tools** in the top menu.
2. Select **Instructor Home** to open the **Student Progress Reports** page.
3. Find the pending instruction reports at the top of the page, which show how many reports remain to be filed for flights within the last **30 days**.
4. In the table showing **Pilot**, **Date**, **Flights**, and **Action**, locate the relevant student and date and select **Fill Report**.
5. On the **Log Flight Instruction** page, confirm the student and date shown below the heading.

> [!NOTE]
> **30-Day Pending Window:** The 30-day window applies to the pending-report list—it does not mean older instruction sessions cannot be documented.

### Opening a Report from a Notification
Manage2Soar also sends an instructor notification when a new batch of reports is due for a flying day—delivering **one notification per flying day** rather than one per flight. Clicking the report link inside the notification takes you directly to the report form for that student's session. Notifications appear at the top of the site and can be dismissed with their dismiss button.

---

## 1. Describe the Instruction

Under **Session Summary**, the **Report text** field provides a rich-text editor (TinyMCE, supporting formatted text, hyperlinks, pictures, and tables) for your narrative report. Write for both the student and the next instructor—specific observations are much more useful than a generic statement like `"good progress"`.

A thorough narrative might cover:
* Exercises and subjects covered
* What the student did well
* Where assistance or further practice was needed
* How performance changed across multiple flights
* Recommended study and priorities for the next lesson


> **Attached Reference Screenshot:** Example Instruction Report (Essay section)
>
> <img width="80%" alt="Screenshot 2026-12-13 232718" src="https://github.com/user-attachments/assets/62054b7f-b520-48bc-bbf4-2a18bf744bc2" />

---

## 2. Assess the Syllabus Items

Below the narrative, the **Lesson Scores** table lists **Code**, **Lesson Title**, **Score**, and **MAX**. Use the **Score** controls to rate the items covered during the session based on demonstrated performance:

| Score | Meaning | When to Use It |
| :--- | :--- | :--- |
| **1 — Introduced** | The task or subject was introduced. | The student has received an initial introduction to the item. |
| **2 — Performed** | The student performed the task. | The student has practiced the task without yet demonstrating solo-level proficiency. |
| **3 — Solo level** | Performed without instructor intervention at a level suitable for solo flight. | You judge the student could perform the task at that level without an instructor in the aircraft. |
| **4 — Pilot-rating level** | Performance is at the level expected for the pilot rating. | Demonstrates practical-test readiness (also expected for an already-rated pilot, regardless of rating alone). |

Use the narrative to explain meaningful differences across flights or any assistance required. A score reflects proficiency on an individual syllabus item rather than solo authorization or full practical-test readiness.

### Using `MAX` as a Historical Reference
**MAX** displays the highest score the student has earned for that syllabus item across the training program so you can spot earlier milestones without digging through older reports. If a student previously earned a `3` and scores a `2` later, **MAX** stays `3`—it does not necessarily reflect current proficiency. Record the performance demonstrated in the current session even if it is lower than **MAX**, and explain significant regression in the narrative.

### Speeding Up Scoring with "Set first click to"
Use **Set first click to** as a data-entry shortcut when you expect to use a score repeatedly (such as `1` when introducing several items to a new student or `4` when scoring several rating-level items). Clicking a lesson's scoring control sets that individual item to the chosen value rather than filling every lesson at once. Always review each item and choose a different score whenever performance warrants it.

### Flagging an Item for Immediate Attention
Select the **red exclamation mark** on an item that needs immediate attention during the next instruction session, and explain the concern in the narrative so the student and next instructor know why it is prioritized alongside the lesson score.

> [!TIP]
> **Shortcuts Are for Speed, Not Judgment:** Let **Set first click to** save clicks on repetitive entries and use the red exclamation mark to highlight urgent follow-ups, while keeping every score and comment grounded in what you actually observed.

---

## 3. Record Achievements and Qualifications

The **Student Qualifications** section shows **Current Qualifications**, including status and any displayed award or expiration dates. Under **Assign New Qualification**, choose the **Qualification**, check **Is qualified**, and fill in optional **Date Awarded**, **Expiration Date**, and **Notes** fields as appropriate (for example, authorizing solo flight in a specific aircraft).

> **Attached Reference Screenshot:** Enter new qualifications, if applicable, or just submit the report
>
> <img width="80%" alt="Enter Qualifications" src="https://github.com/user-attachments/assets/1d8f03b5-3d7a-4a32-a6f4-6794d6806c19" />


> [!WARNING]
> **Only Record Awarded Qualifications:** Record qualifications that were actually awarded during the session—do not infer them solely from lesson scores, and use **Save Complete Session** (rather than **Add Qualification Only**) when saving the completed instruction report.

---

## Review & Save Checklist

Before clicking **Save Complete Session**, verify:
* Student and session date match the intended session
* Narrative captures key instruction, performance, and next steps
* Lesson scores reflect actual performance during the session
* Immediate-attention flags are explained in the narrative
* Any newly added qualifications accurately reflect what was awarded

---

## Related Guides

* [[Training Syllabus and Lesson Plans]]
* [[Recording Ground Instruction]]
* [[Training Progress and History]]
* [[Solo and Checkride Readiness]]

> [!NOTE]
> **Draft Editorial Note:** Workflow and scoring behavior reflect the application owner's walkthrough, with headings, section labels, qualification fields, and save-button labels checked against reference screenshots. Before publishing, verify score-menu option labels, notification link layout, Simulator checkbox behavior, the separate **Add Qualification Only** workflow, and how sessions older than the 30-day pending list are accessed; publication screenshots will be added separately and links to planned companion pages are placeholders until created.
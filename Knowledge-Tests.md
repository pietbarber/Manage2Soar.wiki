← [[Flight Training and Instruction]]

Manage2Soar includes written (knowledge) tests. An instructor builds a multiple-choice test from the club's question bank and assigns it to a member; the member takes it online, and the application grades it immediately. This page covers taking a test, creating and reviewing tests, and maintaining the question bank.

> [!IMPORTANT]
> **Club Tests, Not FAA Tests:** These are your club's own written tests (for example a pre-solo written or an aircraft-specific quiz). Passing one in Manage2Soar records the result; what that result qualifies you for is decided by your instructor and your club.

---

## Taking a Test

### Finding Your Assigned Tests

When an instructor assigns you a test, Manage2Soar creates a notification reading "You have been assigned a new written test", and the home page shows a notice that you have written tests waiting, with a **take them now** link.

You can also open your assigned tests at any time:

1. Sign in and open the menu showing your photo and name in the upper-right corner.
2. Select **My Pending Tests**.

The **Pending Written Tests** page shows one card per assigned test, with the test name, the instructor's description (labelled **Test Title**) if one was entered, and who assigned it and when. If nothing is assigned, the page says "No tests pending."

Each card has a **Start Test** button; when the instructor entered a description, the button shows it as well.

### Starting and Submitting

1. Select **Start Test** on the card. An introduction page shows the test name, its description, and who assigned it.
2. Select **Start Test** again when you are ready. At that moment Manage2Soar records the set of questions for your attempt.
3. Choose one answer for each question. A counter at the top shows how many you have answered, for example "12 of 20 answered".
4. Select **Submit Test**.

Things to know before you start:

- **There is no time limit.** The start page says you can take as long as you need.
- **Unanswered questions count against you.** The score is the number of correct answers divided by the total number of questions in the test.
- **Your selections are not saved until you submit.** If you close the page and come back, the same questions are waiting, but you will need to choose your answers again.
- If you see "Your test session is no longer active. Please start the test again.", select **Start Test** once more and re-enter your answers.

### Your Result

After you submit, the **Results** page shows:

- Your **Score** as a percentage, a **Passed** or **Failed** badge, and the percentage required to pass. The passing percentage is set by the instructor for each test; the default is 100%.
- Every question in the test, marked **Correct**, **Incorrect**, or **Not answered**. The correct option is marked with a check, your choice is labelled **Your answer**, and an explanation is shown where the question has one.

Review missed questions with your instructor.

Completing an assigned test also:

- Adds an entry to your instruction record stating the test name, your score, pass or fail, and a breakdown of the subjects covered, with a **View written test result** link. See [[Training Progress and History]].
- Notifies the instructor who assigned the test.

### Your Test History

Open the user menu and select **My Test History** (or select **My Written Tests** on your own instruction record). The **My Written Test History** page shows totals for **Total Tests**, **Passed**, and **Failed**, followed by a table of your completed tests with the date, test name, score, result, and instructor. Select **View Results** to reopen the full result for any test.

A completed test leaves your pending list. If you need to take a test again, ask your instructor to assign a new one.

---

## Creating and Assigning a Test (Instructors)

Creating a test requires permission to record training, which instructors have.

1. In the navigation bar, open **Instructor Tools** and select **Create Written Test**.
2. Optionally select one of the buttons beside **Sample Test Question Selections**. These are presets your club has defined; selecting one may fill in suggested question counts, which you can adjust.
3. Complete the form:

| Field | What it does |
| :--- | :--- |
| **Assign test to** | The active member who will take the test. |
| **Pass Percentage** | The minimum score needed to pass. Defaults to 100. |
| **Test Description** | A short description or title, such as "Pre-solo written". The student sees it on the pending-test card. |
| **Weight** (one per question category) | How many questions to draw from that category. The **Available** column shows how many active questions the category has. |
| **Must include Q-numbers** | Optional. Question numbers that must appear in the test, separated by commas or spaces. |

4. Check the running question count below the table. **Create Test** stays disabled while the count is zero.
5. Select **Create Test**.

How the test is built:

- Must-include questions are placed first. The remaining questions are chosen at random from each category, up to the weight you set.
- Retired questions are never used, and must-include numbers that are retired or do not exist are ignored.
- A test holds at most 50 questions. If you request more, the selection is reduced to 50.
- The test is named automatically, in the form "Test by [your name] on [date]". Use **Test Description** to tell tests apart.

After creation you see a **Test Review** page listing the questions that were selected, and the student is notified.

> [!TIP]
> **Practice Tests:** If you choose yourself under **Assign test to**, Manage2Soar creates a practice test instead of an assignment. It does not appear on **My Pending Tests** and is not added to your instruction record; the confirmation message gives you the link to take it.

---

## Following Up and Reviewing Results (Instructors)

Open **Instructor Tools** and select **Recent Written Tests**. The **Recent Written Test Results** page covers the last 30 days, for all students:

- **Summary tiles** — total tests completed, **Passed**, **Failed**, and **Assigned, Not Yet Taken**.
- **Assigned Tests Not Yet Taken** — a follow-up list of tests assigned in the last 30 days, showing the student, test, who assigned it, and **Days Pending**. A test assigned longer ago than that no longer appears here, so the list is not a complete backlog. Tests pending 8–14 days are flagged "Follow up soon"; 15 days or more, "Needs attention now". **Record** opens the student's instruction record.
- **Recent Test Completions** — the most recent results first, with failed attempts highlighted. **Results** opens the full question-by-question result; **Record** opens the student's instruction record.

You are also notified when a student completes a test you assigned, and the completed test appears in the student's instruction record under your name.

**Removing a pending assignment:** the instructor who assigned a test can delete it from the follow-up list, using the trash icon, while it has not been attempted. An assignment cannot be deleted once the student has completed it or while an attempt is in progress.

---

## Maintaining the Question Bank

Managing questions requires the question-bank permission. In a standard setup this belongs to the club's instructor role; membership must be active. If you do not see the menu item, ask your webmaster.

Open **Instructor Tools** and select **Knowledge Test Management** to reach the **Question Bank**.

### Finding Questions

- **Search** accepts a question number or words from the question text.
- **Category** narrows the list to one category.
- **Status** chooses **Active** (the default), **Retired**, or **All**.

Select **Filter** to apply. Each row shows the question number, category, the start of the question text, the correct answer, an **Active** or **Retired** badge, and who last edited it and when. Select the question text to preview the question.

### Adding and Editing

- Select **New Question** to add one, or **Edit** on a row to change one. Both open the same editor.
- Choose a category, enter the question text, fill in the answer options, and choose the correct answer. Options B, C, and D may be left empty, but the option marked correct must be filled in. An explanation and an attachment such as a diagram are optional; the explanation is shown to students on their result page.
- Select **Save question**. Question numbers are assigned automatically.

If someone else saved the same question while you were editing, your save is refused with the message "This question was modified by another instructor since you opened the editor." Reload and re-apply your changes.

When an existing question is edited, the club's instructors receive a notification that links to it in the question bank.

### Retiring Instead of Deleting

The question bank has no delete button. To take a question out of use, retire it with the retire button on its row, or with **Retire question** in the editor. A retired question is left out of new tests and hidden from the default **Active** view, but remains in existing tests and results. Use **Reactivate question** to bring it back.

### Edits Do Not Change Past Results

Each attempt keeps its own copy of the questions as they were when the student started. Editing or retiring a question affects future tests only; completed results keep the wording, the answers, the score, and the pass or fail outcome.

When a question has changed since an attempt, the result page shows the notice "Question content has changed since this attempt" and marks the affected questions **Changed in bank since this attempt**.

If you manage the question bank, each question on a result page also has an **Edit Question** button, so you can correct a poorly worded question at the moment a student's result brings it to your attention.

### Categories and Presets

Question categories and the preset selections offered on **Create Written Test** are not edited in the question bank. They are maintained in the **Admin Interface**. See [[Managing the Training Program]].

---

## Related Guides

* [[Student Training Guide]]
* [[Training Progress and History]]
* [[Solo and Checkride Readiness]]
* [[Managing the Training Program]]

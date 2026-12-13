# Using the Duty Officer Logsheet

This guide explains how to use Manage2Soar to record and close out a day of soaring operations. Local operating procedures, fees, equipment and payment policies are established by each club.

## Preparation (Before the First Launch)

### Preparation Email to Duty Crew

The automated preparation email can provide the duty crew with:

- Students and pilots who have signed up to fly.
- Equipment maintenance issues and grounded aircraft.
- Approaching maintenance deadlines, such as annual and transponder inspections.

### Using a Duty Laptop

Manage2Soar can be used in a regular web browser or installed as a progressive web app (PWA). Clubs may configure a shared duty laptop with a restricted kiosk account for logsheet operations. Contact your administrator for kiosk setup and token renewal.

Connect to the Internet before starting operations so the application can synchronize its data. Temporary connectivity interruptions can be handled as described under [Offline Mode](#offline-mode).

### Internet Connectivity

Use your club's approved Wi-Fi or mobile hotspot. Consult local instructions for equipment setup, coverage and data limits.

### Using Your Mobile Phone

Authorized users can access the logsheet from a phone or tablet. Multiple connected devices can update the same logsheet. Coordinate data entry to avoid conflicting changes, particularly during connectivity interruptions.

### Starting an Operations Day Logsheet

Internet access is required to create a logsheet.

1. Open **Log Sheets > Manage Log Sheets**.
2. Select **Create New Logsheet**.
3. Review the duty crew populated from the duty roster. Correct assignments as necessary using the qualified members available in the selection lists.
4. Select the default towplane. When operating with one towplane, the default towplane and tow pilot reduce repetitive data entry.
5. Select **Create Logsheet**.

## Overseeing Operations

The logsheet is designed to minimize heads-down data entry during flight-line operations. Prepare flight records in advance whenever practical.

### Entering Flight Information

1. Select **Add First Flight** or **Add Flight**.
2. Select the glider, pilot and instructor or passenger, as appropriate.
3. Review the default towplane and tow pilot.
4. Enter the planned release altitude if known. It can be left blank while the flight is pending.
5. Select **Add Flight**.

Club trainers are grouped near the top of the aircraft selection list, with private and inactive aircraft in separate groups. Active members appear ahead of inactive members. Passenger fields are disabled when an instructor is selected or the aircraft is a single-seater.

For example, fictional instructor Bob Anderson and student William Cooper may be preparing for a training flight in a two-seat glider. Their flight can be entered before the actual launch time or release altitude is known.

### Flight Queue

Repeat **Add Flight** for each glider preparing to launch. Pending flights can be recorded in the order they actually launch, rather than the order in which they were entered.

### Recording Launches

Select the flight's **Launch** button when the aircraft launches. This records the current time.

To enter or correct a launch time manually, select **Edit** on the flight row. Enter the time using the 24-hour clock, use the time picker, or select **NOW**.

Record the actual release altitude using the available altitude shortcuts or selection list.

### Who Is in the Air?

Flights with a launch time but no landing time have a **Flying** status. The logsheet displays their elapsed flight time and provides a **Record Landing** button.

The logsheet is an operational record, not a substitute for direct observation or your club's flight-line safety procedures.

### Recording Landings

Select **Record Landing** when the glider lands. Alternatively, select **Edit** and enter the actual landing time using the time picker, 24-hour time entry or **NOW**.

### Cloning Flights

For repeated flights with the same crew and aircraft, select **Copy** on an existing flight. The flight entry form is prefilled with the pilot, instructor, glider and release altitude, while launch and landing times remain blank. Passenger information is not copied.

Review the copied details before saving.

### Offline Mode

After a logsheet has been initialized online, limited flight data entry can continue during an Internet outage. A yellow banner indicates loss of connectivity. Finance, closeout and finalization functions are unavailable while offline, and some other pages may not be cached.

- Continue recording flights on the device with the initialized logsheet.
- Keep the application open until connectivity returns and pending changes have synchronized.
- Avoid clearing browser data or entering competing changes from another device.
- Once connectivity returns, verify all flight records against the day's actual activity, checking for missing or duplicated entries.

Offline changes are queued in browser storage for synchronization. Do not assume that all pending changes have reached the server merely because connectivity has returned.

## Finance Page

Select **Edit Finances** to review charges during or after operations. Use **Save**, **Cancel**, or the **Management** breadcrumb to return to the logsheet as appropriate. Save changes before navigating away.

### Splitting Flight Costs

The split types described here are from the perspective of the recorded pilot:

- 50/50 split
- Tow Only
- Rental Only
- Full Cost

Under **Summary by Flight**, locate the flight and select **Edit Split**. Choose the member under **Split With**, select the split type and save. Verify the resulting member charges and payment method entries.

### Selecting Payment Methods

Use the **Payment Method Tracker** to record each charged member's payment method. The original workflow includes On Account, Check, Zelle and Cash; follow your club's accepted payment policies.

Use the notes field for unusual payment arrangements. Required payment methods must be selected before finalization.

### Charging for Aerotow Retrieval

For a glider retrieved from another airport:

1. Record the landing time of the original flight.
2. Create a separate return flight with its actual launch and landing times and applicable altitude.
3. Select **Ferry Flight Retrieval** and, if appropriate under the club's billing policy, **Free Tow** to avoid an additional altitude-based tow charge.
4. Under **Edit Closeout > Towplane Rental**, enter the towplane's applicable rental time. For a round-trip retrieval this may be the full round-trip time.
5. Select the responsible payer.
6. Verify the charges and add an explanatory payment note.

For example, a retrieval may involve 0.7 hours of towplane time and a 25-minute return glider flight. These are separate measurements.

### Charging Miscellaneous Expenses

1. Open **Finances** and save any pending payment changes.
2. Select **Add Charge** under **Miscellaneous Charges**.
3. Select the member, charge item and quantity.
4. Enter a reason where applicable and save.

### Registering a Visiting Pilot

When a visiting pilot or their glider is not in the database:

1. Select **Register Visiting Pilot** on the logsheet management page.
2. Ask the visitor to scan the displayed QR code and complete the registration form, including aircraft information where applicable.
3. Once registration is complete, select the visitor and aircraft in the flight entry form.
4. Apply any visiting pilot charges required by your club.

The original workflow provides a temporary registration link that does not require login and expires after 24 hours. If a visitor cannot scan the QR code, use the provided link in a private browser window.

This feature requires Internet access.

### Glider Not Listed in the Selection List

If your club has configured an unknown/private aircraft placeholder, use it temporarily when the correct aircraft is unavailable. Record the actual registration and flight details and report the issue to the administrator so the aircraft and flight record can be corrected.

### Guest Towplane

If a guest towplane or tow pilot is missing from the database, contact the administrator to arrange accurate records. Where configured and authorized, an **OTHER** placeholder may be used temporarily. Record the actual aircraft registration and pilot identity for correction.

Do not assign the flight to an unrelated real tow pilot as a substitute.

### Self-Launching Gliders

Select the glider and pilot, choose **Self-Launch** as the towplane and leave the tow pilot blank. The original workflow does not require a conventional tow pilot or conventional towplane closeout for this launch method; see finalization requirements for club-owned aircraft.

### Towplane Rental

If your club permits towplane rental, open **Edit Closeout** and locate **Add Towplane for Rental Usage**. Select the aircraft and choose **Add Towplane**. Complete the applicable rental details and verify the resulting charges.

## Wrapping Up (After the Last Landing)

Confirm that all aircraft have landed and that the logsheet accurately reflects the day's operations. Review finances and complete the closeout.

### Managing Finances

Verify member charges, cost splits, miscellaneous charges and required payment methods.

### Safety Issues

Record relevant safety observations in the closeout safety field. Leave it blank if there are no issues to report. These reports are available for review by the club's safety team. Follow local reporting procedures for incidents requiring immediate action.

### Maintenance Issues

Select **Add Maintenance Issue** to record equipment discrepancies. Describe the issue clearly. The original workflow notifies the responsible equipment manager.

Use **Ground Aircraft** when appropriate under club procedures. Grounded aircraft are excluded from available aircraft selections until the issue is resolved. Attach photographs in the maintenance section where supported.

### Operations Summary

Write a summary of the day's operations. Include noteworthy activity and relevant observations.

### Including a YouTube Video

Upload the video to YouTube and copy its URL. In the operations summary editor, locate the YouTube insertion control (expand the toolbar if necessary), paste the URL into the **Source** field and save the report. Verify that the video displays correctly.

### Towplane Closeout

For each applicable towplane, record the required starting and ending meter readings, fuel added and relevant notes. Report maintenance discrepancies separately through the maintenance workflow.

## Finalizing the Logsheet

Finalization validates the operational and financial records. It can be completed away from the airfield when permitted by your club's procedures.

### Pre-Finalization Checks

Review the following requirements described in the original guide:

- Closeout information, including weather and notes, is complete.
- Each flight has launch and landing times and a release altitude (zero is a valid value).
- Towplane launches have an assigned towplane and tow pilot.
- A duty officer and duty instructor are assigned; a duty tow pilot is required when towplane launches occurred.
- Required payment methods are recorded for pilots and applicable split partners.
- Required towplane closeout records and meter readings are complete. Virtual launch aircraft such as WINCH and OTHER are exempt in the original workflow; SELF has a special rule for club-owned gliders.

Select **Finalize Logsheet**. Correct any validation errors and try again. Financial errors may redirect you to the finance page; flight errors appear on the logsheet management page.

Successful finalization locks in calculated tow and rental costs, marks the logsheet finalized, records a revision and retires the visiting pilot registration token when applicable.

### Corrections After Finalization

The assigned duty officer may have a limited period to unfinalize a logsheet and correct it. The original guide describes a seven-day window. If **Unfinalize Logsheet** is unavailable, contact an authorized administrator. Recheck and finalize the corrected logsheet.


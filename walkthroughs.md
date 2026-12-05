# Two GoHighLevel handoff walkthroughs

Prepared by ScaleGHL on December 6, 2026. The walkthroughs use fictional people and account settings. All outcomes below are expected results for a controlled test. Record observed results, failure details, and the date in the [test sheet](demo-tests.csv).

## Roofing intake and appointment handoff

**Scenario.** An agency has sold an estimate-intake setup for a roof repair company. The destination account has one estimate-request form, one pipeline, an estimator queue, a calendar in America/Chicago, and a prospecting follow-up sequence. Use a fictional name such as Riley Example. Route messages to inboxes or numbers your team controls. Agree on the holiday and after-hours fallback with the agency before the test.

1. Submit the estimate form from the intended source. Open the resulting contact and opportunity. Compare their timestamps and source with the form entry, then confirm the estimator or queue. Submit the same controlled details again if duplicate handling is in scope. The second submission should follow the agency's agreed duplicate rule.
2. Reply while a prospecting message is pending. The reply should reach the agreed owner. Open the workflow's enrollment or execution history and check that the remaining prospecting messages stop according to the agreed rule.
3. Book an appointment, note its timestamp, then reschedule it. Confirm the calendar shows the new time, the old reminder is suppressed, and any new reminder uses the new appointment time. If no reminder remains inside the new timing window, record that expected exception.
4. Run the after-hours case. Record which queue receives it or capture the unresolved fallback as a decision for the account manager.

**Sample handoff.** Attach the contact record, opportunity owner, booking event, and relevant execution-log entries. Identify the person who can repeat the test and the person who approves any open exception. See the [ScaleGHL roofing example](https://www.scaleghl.com/case-studies/roofing-estimates/).

## A lead receives a prospecting reminder after booking

**Scenario.** A prospect starts a follow-up sequence and books before the next scheduled prospecting message. The agency still wants ordinary appointment confirmations.

1. In a controlled test location, create contact A and contact B and give them independent controlled destinations. Enroll both by the same lead source. Leave B unbooked.
2. Book contact A through the actual scheduling source for the account, such as a public calendar or staff entry. Record the booking time and original message due time.
3. Compare contact A's appointment, workflow enrollment, and execution history. If the prospecting send remains queued, determine whether this booking source triggered the stop branch. Check whether the branch removes the contact from the intended prospecting workflow and whether the confirmation uses a separate path.
4. Change the relevant condition or workflow in the test location. Repeat with fresh controlled contacts. The booked contact should stop prospecting outreach and the unbooked control should continue. Check reply, cancellation, and reschedule paths only where the agency defined their behavior.
5. Put the trigger, workflow name, failed run, rerun, and approved cancellation policy in the handoff. See the [troubleshooting guide](https://www.scaleghl.com/why-gohighlevel-keeps-sending-follow-ups-after-booking/) and [HighLevel's execution log guide](https://help.gohighlevel.com/support/solutions/articles/155000003992-workflows-improved-execution-logs-enrollment-history).

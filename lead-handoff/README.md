# Lead handoff playbook

In this example, a print shop receives an inquiry at 16:50 on Friday. The person who usually handles it is away. Before you connect any automation, see whether two teammates using your rules independently assign the same owner and reply deadline.

## Set the rules

1. Copy the [worksheet](worksheet.csv). Choose your team’s time zone, working hours, holidays, primary owner, backup and the queue owner who handles exceptions.
2. For this shop, coverage is Monday through Friday, 09:00 to 17:00 local time. Acknowledge ownership within 30 working minutes. Send a first reply within two working hours of receipt. Pause both clocks outside coverage.
3. Assign the available primary or backup. If neither is available, alert the queue owner. At the acknowledgment deadline, an unclaimed item goes to the backup or queue owner. Carry the original reply deadline through reassignment.
4. Record one item per source event ID. On exact replay, log receipt against the existing item. If different event IDs look like the same person, send them to a human for review before merging anything.

## Rehearse the handoff

Use sample records with outbound messages off. Assume an ordinary week with no closures. Each teammate takes a blank copy and records who owns the next action, both deadlines and what changes when the event repeats.

| Event | What happens |
| --- | --- |
| P41 | Friday at 16:50. The primary is away and the backup is on duty. |
| P41 again | The same event arrives at 16:52. |
| P42 | A similar name arrives with a different request at 16:55. |
| P43 | Monday at 10:00. The primary receives it but has yet to acknowledge it at 10:30. |

<details>
<summary>Compare the two worksheets with the example</summary>

**P41** belongs to the backup. Ten working minutes elapse on Friday. Acknowledgment is due Monday at 09:20 and the first reply at 10:50. The second receipt adds a note to P41 and leaves both deadlines intact.

**P42** stays separate while a person checks whether the requests belong together. With the primary still away, the backup has five working minutes on Friday. Acknowledgment is due Monday at 09:25 and the first reply at 10:55.

**P43** goes to the backup or queue owner at 10:30. The original first reply remains due at noon. Check that the new owner has accepted it.

</details>

The queue should show three inquiries from four receipts. If the two teammates disagree, find the rule that allowed both readings, revise it and run that example again. Keep the receipt history when you change owners.

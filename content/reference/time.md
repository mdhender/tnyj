---
title: Time
weight: 50
---

Each [turn]({{< relref "/reference/glossary" >}}) advances game time by the same fixed duration.
Order durations are measured in [ticks]({{< relref "/reference/glossary" >}}).
Each tick represents one day of game time.
Each turn covers 28 ticks, advancing game time by 28 days.

## Order queues

You can queue orders for a character in an [order queue]({{< relref "/reference/glossary" >}}).
On submission, reject invalid orders and immediately append accepted orders to the character's existing queue in submission order, except for a leading `stop` as specified below.
New orders do not replace the running order or previously queued orders.
The engine schedules and executes queued orders.

The character consumes the required number of ticks to complete its current order, then checks its queue for the next order to begin.
The next order uses the ticks remaining in the turn.
If no ticks remain, the next order cannot consume ticks until the next turn.

Orders can take more than one turn to complete.
Unless abandoned by a leading `stop` order, an unfinished order carries over to the next turn with its progress preserved and continues before the character begins the next queued order.

### Orders that cannot begin

If an order cannot begin, report the reason, discard the order without consuming a tick, and proceed immediately to the next queued order.

### Stop order

The special `stop` order abandons an unfinished order and clears the existing order queue if and only if it is the first order submitted for that character for the turn.
A `stop` order submitted in any later position is rejected and is not queued.
Position is determined from the original submitted list, before invalid orders are rejected.
Rejecting an earlier order does not make a later `stop` eligible to clear orders.
Process a leading `stop` before the character resumes an unfinished order or begins a queued order:

| Sequence | Effect |
| --- | --- |
| 1 | Abandon and consume the character's running order, if any. |
| 2 | Consume all orders in the character's existing queue. |
| 3 | Consume the `stop` order. |
| 4 | Process the remaining submitted orders under the submission rules above. |

### Submission examples

These examples specify queue handling only, not order syntax, durations, or effects.

| Turn | Submitted list | Assumed state and submission result |
| --- | --- | --- |
| 1 | `move`, `study` | Both orders are queued in order. Assume `move` completes and `study` is still running at the end of the turn. |
| 2 | `move`, `fight` | Both orders append to the queue behind the running `study`. Assume `study` is still running at the end of the turn. |
| 3 | `flee`, `stop`, `negotiate` | `flee` appends after `move` and `fight`, `stop` is rejected, and `negotiate` appends after `flee`. |
| 4 | `stop`, `study` | Whatever order is running is abandoned and consumed. The existing queue is flushed, the leading `stop` is consumed, and `study` is queued. |

For a submitted list of `flibobi`, `stop`, where `flibobi` is invalid, both orders are rejected.
The `stop` remains in the second submitted position even though the first order was rejected.

## Open rules

{{< callout type="warning" >}}
Whether a leading `stop` consumes any ticks and how abandoning an order affects changes already made to the world are not yet specified.
{{< /callout >}}

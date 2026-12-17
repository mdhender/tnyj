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
The character consumes the required number of ticks to complete its current order, then checks its queue for the next order to begin.
The next order uses the ticks remaining in the turn.
If no ticks remain, the next order cannot consume ticks until the next turn.

Orders can take more than one turn to complete.
Unless abandoned by a leading `stop` order, an unfinished order carries over to the next turn with its progress preserved and continues before the character begins the next queued order.

### Orders that cannot begin

If an order cannot begin, report the reason, discard the order without consuming a tick, and proceed immediately to the next queued order.

### Stop order

The special `stop` order abandons an unfinished order and clears the existing order queue if and only if it is the first order submitted for that character for the turn.
Process a leading `stop` before the character resumes an unfinished order or begins a queued order:

| Sequence | Effect |
| --- | --- |
| 1 | Abandon and consume the character's running order, if any. |
| 2 | Consume all orders in the character's existing queue. |
| 3 | Consume the `stop` order. |
| 4 | Add the newly submitted orders following `stop` to the character's queue. |

## Open rules

{{< callout type="warning" >}}
The handling of a `stop` order submitted after the first position, beyond its lack of cancellation effect, is not yet specified.
Whether a leading `stop` consumes any ticks and how abandoning an order affects changes already made to the world are not yet specified.
{{< /callout >}}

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
An unfinished order carries over to the next turn with its progress preserved and continues before the character begins the next queued order.

---
title: Movement
weight: 40
---

You can order a character to move between [locations through exits]({{< relref "/reference/locations" >}}), specifying a movement mode.
The initial movement modes are walk, ride, sail, and fly.
Riding a horse is an example of ride.

## Order components

A move order includes:

| Component | Meaning |
| --- | --- |
| Executor | The executor to move. |
| Target | The target identifying the exit to use. |
| Mode | The movement mode. |

See [exit records]({{< relref "/reference/locations#exit-records" >}}) for exit fields and target examples.

## Feasibility and duration

The rules determine whether the executor can traverse the target exit using the specified mode.
The exit's [transit time]({{< relref "/reference/locations#exit-records" >}}) specifies how much game time the move takes to complete.
Most executors can't cross a lake by foot.
Some might be able to sail a ship across it.

## Example order intent

Given an exit from a location in `(0,0)` to a location in `(0,-1)`, you can order a character to walk through that exit.
This describes the intent of an order, not order syntax or a resolved result.

You can target an exit by direction to move north-east, or target an exit to enter a castle.
These examples describe order intent, not exact order syntax.

## Open rules

{{< callout type="warning" >}}
The complete direction vocabulary and the format and scope of unique identifiers are not yet specified.
{{< /callout >}}

{{< callout type="warning" >}}
Exact order syntax, movement requirements, costs, terrain effects, and resolution rules are not yet specified.
The executors that can walk across a lake and the conditions allowing this are not yet specified.
Travel in a caravan has been identified as a possible means of travel, but its relationship to the four initial movement modes is not yet specified.
{{< /callout >}}

{{< callout type="warning" >}}
Transit time assignment and calculation remain open in the [locations and exits reference]({{< relref "/reference/locations#open-rules" >}}).
See the [time reference]({{< relref "/reference/time" >}}) for game time and its open rules.
{{< /callout >}}

See the [glossary]({{< relref "/reference/glossary" >}}) for terminology.

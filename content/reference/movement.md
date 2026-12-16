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
| Target | The exit to use. |
| Mode | The movement mode. |

## Feasibility and duration

The rules determine whether the executor can traverse the target exit using the specified mode and how long the order takes to complete.
Most executors cannot walk across a lake.

## Example order intent

Given an exit from a location at `(0,0)` to a location at `(0,-1)`, you can order a character to walk through that exit.
This describes the intent of an order, not order syntax or a resolved result.

## Open rules

{{< callout type="warning" >}}
How an exit is identified in an order is not yet specified.
{{< /callout >}}

{{< callout type="warning" >}}
Exact order syntax, movement requirements, costs, terrain effects, and resolution rules are not yet specified.
The executors that can walk across a lake and the conditions allowing this are not yet specified.
Travel in a caravan has been identified as a possible means of travel, but its relationship to the four initial movement modes is not yet specified.
{{< /callout >}}

{{< callout type="warning" >}}
Movement duration calculations are not yet specified.
See the [time reference]({{< relref "/reference/time" >}}) for game time and its open rules.
{{< /callout >}}

See the [glossary]({{< relref "/reference/glossary" >}}) for terminology.

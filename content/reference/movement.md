---
title: Movement
weight: 40
---

You can order a character to move between [hexes]({{< relref "/reference/hexes" >}}), specifying a movement mode.
The initial movement modes are walk, ride, sail, and fly.
Riding a horse is an example of ride.

## Order components

A move order includes:

| Component | Meaning |
| --- | --- |
| Executor | The executor to move. |
| Target | The destination hex. |
| Mode | The movement mode. |

## Feasibility and duration

The rules determine whether the executor can move to the target using the specified mode and how long the order takes to complete.
Most executors cannot walk across a lake.

## Example order intent

You can order a character to walk from `(0,0)` to `(0,-1)`.
This describes the intent of an order, not order syntax or a resolved result.

## Open rules

{{< callout type="warning" >}}
The move order target is currently defined as a hex.
Characters also move between [locations through exits]({{< relref "/reference/locations" >}}).
How a move order identifies a destination location, and how a hex target maps to a location, are not yet specified.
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

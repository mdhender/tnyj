---
title: Locations and exits
weight: 60
---

See the [glossary]({{< relref "/reference/glossary" >}}) for the definitions of location, root location, and exit.

## Hierarchy

Locations form a hierarchy.
Each location can contain zero or more child locations.

Locations can include a province encompassing a hex, a castle or town in that province, an inn in the town, or a basement in that inn.
These examples are not an exhaustive list of locations.

## Coordinates

A root location is usually bound to a specific [hex]({{< relref "/reference/hexes" >}}).
A location with a parent uses its parent's coordinates.

## Movement

Characters move between locations through exits.
See the [movement reference]({{< relref "/reference/movement" >}}) for move orders.

## Exit records

The game master maintains a list of all locations and, for each location, a list of its exits.
An exit is defined by `(fromLocation, movementMode, target, toLocation)`.
Each exit also has a transit time.

| Field | Meaning |
| --- | --- |
| `fromLocation` | The source location. |
| `movementMode` | The movement mode used to traverse the exit. |
| `target` | The identifier used to select the exit. |
| `toLocation` | The destination location. |
| `transitTime` | The exit's transit time, as defined in the [glossary]({{< relref "/reference/glossary" >}}). |

A target can be a direction such as north or north-east, the name of a city, inn, or castle, or the name of a portal to another dimension.
These examples are not exhaustive.

## Open rules

{{< callout type="warning" >}}
The circumstances in which a root location is not bound to a hex, and its coordinates in those circumstances, are not yet specified.
Whether an exit has a corresponding return exit, exit availability, and the relationship between exits and the location hierarchy are not yet specified.
Uniqueness requirements for exit targets within a source location and movement mode, and the handling of ambiguous targets, are not yet specified.
Transit time values and how they are assigned or calculated are not yet specified.
{{< /callout >}}

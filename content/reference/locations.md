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

## Open rules

{{< callout type="warning" >}}
The circumstances in which a root location is not bound to a hex, and its coordinates in those circumstances, are not yet specified.
Exit directionality, exit availability, and the relationship between exits and the location hierarchy are not yet specified.
{{< /callout >}}

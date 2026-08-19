# Map Zone

## Overview
A **Map Zone** is used to define bounded areas within a scene, such as out-of-bounds regions.

## Setup

1. Create an **Empty GameObject** in your Unity scene.
2. Set its **Layer** to `CollideWithCharacterHullOnly`.
3. Add a **Box Collider** component.
4. Add a **Map Zone** component.

### Map Zone Component Settings

| Property     | Value           |
|--------------|-----------------|
| Trigger Type | `Trigger Exit`  |
| Zone Type    | `Out of Bounds` |

## Example

```
MapZone (Empty)
├── Layer: CollideWithCharacterHullOnly
├── Box Collider
└── Map Zone
    ├── Trigger Type: Trigger Exit
    └── Zone Type: Out of Bounds
```
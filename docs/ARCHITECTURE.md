# Architecture

Role-specific screens share Firebase services and map components.

![System overview](../assets/diagrams/system-overview.svg)

```mermaid
flowchart TD
    subgraph L0["Flutter app"]
        N0_0["Rider"]
        N0_1["Parent"]
        N0_2["Driver"]
        N0_3["Admin"]
    end
    subgraph L1["State"]
        N1_0["Riverpod"]
        N1_1["go_router"]
    end
    subgraph L2["Firebase"]
        N2_0["Auth"]
        N2_1["Firestore"]
        N2_2["Realtime DB"]
        N2_3["Functions"]
    end
    subgraph L3["Maps"]
        N3_0["Google Maps"]
        N3_1["OpenStreetMap"]
    end
    L0 --> L1
    L1 --> L2
    L2 --> L3
```

## Layers

| Layer | Parts |
|---|---|
| Flutter app | Rider, Parent, Driver, Admin |
| State | Riverpod, go_router |
| Firebase | Auth, Firestore, Realtime DB, Functions |
| Maps | Google Maps, OpenStreetMap |

## Main flow

1. A driver registers and uploads documents.
2. An admin reviews and approves.
3. A rider or parent books a seat and agrees a fare.
4. The trip is followed live on the map.

The labels here are conceptual. They do not reproduce production identifiers.

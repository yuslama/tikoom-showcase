# Tikoom architecture

![System architecture](../assets/diagrams/architecture.svg)

This is a high-level redraw of the development architecture, not a protocol specification. Later release work is identified separately.

## Runtime layers

1. SwiftUI feature screens and view models collect group actions and render reachability, chat, receipts, location and meeting points. A shared composition root connects live or fake dependencies.
2. Domain services manage group joining, chat, alerts, presence, location, meeting points and notifications. SwiftData holds local group/member/message state, including pending messages.
3. The mesh service wraps group payloads in envelopes, applies group encryption where configured and dispatches readable inbound packets. A relay need not read protected group content.
4. The combined transport sends via CoreBluetooth advertising/scanning (fragmentation and reassembly, bounded flood routing) and optional paired Wi-Fi Aware links. Deduplication also suppresses copies arriving through different transports. It is not simply Wi-Fi-first fallback.
5. A separate mapping subsystem renders Mapbox maps and pre-downloaded venue packs. MapKit handles online search; saved places/history can be used locally. CoreLocation and Nearby Interaction provide position and supported-device precision finding.

## Message lifecycle

~~~mermaid
sequenceDiagram
    participant U as Sender UI
    participant C as Chat and local store
    participant M as Mesh service
    participant L as Available peer links
    participant R as Recipient
    U->>C: Compose message
    C->>C: Persist pending message
    C->>M: Send group payload
    M->>L: Envelope via BLE / paired Wi-Fi Aware
    L-->>R: Forward if a path exists
    alt Recipient confirms
        R-->>L: Delivery receipt
        L-->>M: Receipt
        M-->>C: Update delivery state
        C-->>U: Partial or confirmed delivery
    else No receipt
        C-->>U: Pending
        C->>M: Retry when eligible
    end
~~~

Sender-side retry has a finite lifetime. Lost receipts can be recovered by resending to reachable recipients; duplicate handling and true delivery confirmations matter. No reachable peer path means no immediate delivery. No third-party durable store-and-forward service is asserted.

## Trade-offs

| Design | Benefit | Constraint |
| --- | --- | --- |
| Shared transport abstraction and fake network | Testable common feature path | Physical radio behavior still requires devices |
| Bounded TTL and envelope IDs | Suppress looping/duplicate relays | Cannot guarantee reach with sparse peers |
| Local outbox + receipts | Explicit status across disconnect/reconnect | Expiry and partial group confirmation complicate UI |
| CryptoKit group encryption and Keychain | Protect content for keyed groups | Enrollment, legacy groups and unavailable key storage matter; metadata not universally hidden |
| Mapbox offline tile and style packs + separate MapKit search | Local venue context; no extra search integration | Pre-download, tile/storage limits, provider cost/privacy obligations and search availability |

The reviewed dev includes default-on group encryption and Mapbox migration. Later merged beta/staging work added key failure-path hardening, accessibility, localization and CI stabilization. These changes are distinguished from the earlier dev snapshot; neither establishes the exact distributed binary.

## Quality approach

Tests in the development branch cover routing, payloads, fake transport, outbox, encryption/key storage and mapping fixtures. Later beta PRs added accessibility UI audits and injected timing/playback seams to reduce CI flakes. Test reports are historical, not a fresh run. Real-device scenarios should cover paired and unpaired phones, permissions, foreground/background, lost links, venue download/reopen and receipt state. No range, latency, battery or security certification is claimed.

[← Back to project overview](../README.md)

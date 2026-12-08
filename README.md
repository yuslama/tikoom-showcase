# Tikoom

**Stay connected to your festival group when mobile internet is unreliable.**

Tikoom is a native iPhone app for festival-goers to chat, share locations, set meeting points and find friends over nearby peer-to-peer connections. I was the team's product manager and an iOS contributor during the Apple Developer Academy final challenge.

**Team-built iOS app · Product management + networking, messaging and release work · App Store release**

[Try Tikoom on the App Store](https://apps.apple.com/id/app/tikoom/id6827463685) (Indonesia storefront; listing verified December 8, 2026. Device and regional availability may vary).

<table>
  <tr>
    <td align="center" valign="top"><a href="assets/screenshots/chat-redacted.png"><img src="assets/screenshots/chat-redacted.png" width="205" alt="Actual group chat with delivery ticks and Quick Chat; names and location redacted"></a><br><sub>Group chat and delivery states</sub></td>
    <td align="center" valign="top"><a href="assets/screenshots/extend-reach-redacted.png"><img src="assets/screenshots/extend-reach-redacted.png" width="205" alt="Actual Wi-Fi Aware pairing screen, cropped to conceal paired devices"></a><br><sub>Optional Wi-Fi Aware pairing</sub></td>
    <td align="center" valign="top"><a href="assets/screenshots/precision-finding-redacted.png"><img src="assets/screenshots/precision-finding-redacted.png" width="205" alt="Actual precision-finding direction indicator; name redacted"></a><br><sub>Supported-device precise finding</sub></td>
  </tr>
</table>

*Select a capture to view the full image. Actual app captures, with identities and map details concealed. They illustrate the experience, not measured range or accuracy.*

## The problem

At music festivals, friends can lose each other just as cellular service becomes unreliable. In early concept research, five participants reported poor signal and four described separation. This small, recruited sample helped us focus on reconnecting with friends rather than building an all-purpose festival app. The team prioritized in-person group joining, messaging, location and meeting coordination; lineup discovery and organizer integration were deprioritized.

## What the app does

- Join a nearby group in person; exchange text, quick messages, photos and voice notes.
- See connection and delivery states; retain unconfirmed messages and retry as eligible links become available.
- Send group alerts, share locations and set meeting points; use pre-downloaded maps where available.
- Extend connectivity with Wi-Fi Aware pairing and use precise finding on supported devices.

Offline-first communication does not mean unlimited range, continuous background connectivity or emergency-grade reliability.

## My contribution

| Area | My work | Team boundary |
| --- | --- | --- |
| Product delivery | Structured backlog, acceptance criteria, priorities and testing/release coordination. | Discovery, design, testing and delivery were collaborative. Teammates conducted and synthesized sessions. |
| Mesh and messaging | Authored initial BLE service, offline chat, media and group alert PRs; addressed transport-dependent chat access and pending/resend behavior. | Wi-Fi Aware pairing, map and other group/navigation features involved teammates. |
| Privacy and reliability | Authored group-encryption and default-on changes; later beta key-handling hardening and tests. | No independent security audit or sole ownership of networking. |
| Release readiness | Contributed UI polish, accessibility, localization, CI stabilization and staging promotions. | Team prepared and shipped the product together. |

In the December 7 backlog audit, my account authored **248 of 249 listed team issues**. This demonstrates requirement-writing and coordination, not 248 features built by me. The December 8 GitHub search returned 58 PRs authored by my account, 54 marked merged across development and release branches, including promotions and polish. Authorship includes AI-assisted work.

## Architecture

![Tikoom high-level system architecture](assets/diagrams/architecture.svg)

**Swift / SwiftUI · SwiftData · CoreBluetooth · Wi-Fi Aware · CryptoKit / Keychain · CoreLocation / Nearby Interaction · Mapbox / MapKit · Xcode Cloud**

A shared mesh service carries group payloads over Bluetooth and optionally paired Wi-Fi Aware. Bounded forwarding and packet identifiers suppress duplicate delivery. Local persistence and receipt-driven statuses make intermittent connectivity explicit. Maps have a separate online preparation path.

The initial BLE PR documented a narrower rewrite informed by Bitchat's mesh concepts rather than adopting its full feature stack. Team source is not redistributed.

[Architecture and trade-offs](docs/architecture.md) · [Selected engineering contributions](docs/contributions.md)

## Validation and iteration

Four distinct working-app participant records covered eight tasks (32 slots): 20 direct, 9 indirect and 3 unclassified. All four directly completed Quick Chat and Alert; only one directly completed inviting friends, and two directly completed establishing a meeting point. These are formative task observations, not radio reliability measurements.

I authored test execution, synthesis and urgent bugfix requirements; teammates conducted and synthesized the recorded participant sessions. I also addressed the chat-access and pending-delivery tickets. We have no measured post-fix improvement or field reliability rate.

| Decision | Rationale and trade-off |
| --- | --- |
| BLE baseline + optional Wi-Fi Aware | Works without cellular service when peer paths exist; introduces pairing, compatibility and state complexity. |
| Persistent pending outbox and receipts | Avoids immediate failure during temporary disconnects; adds expiry, deduplication and partial-delivery logic. |
| Pre-download venue maps | Useful offline geographic context; requires network preparation, storage and provider terms. |
| Keyed group payloads | Protects content for compatible keyed groups; old groups, key distribution and device state remain constraints. |

[Product decisions and validation](docs/product-decisions.md)

[Requirements and acceptance checks](docs/requirements.md)

## Status and limitations

Device compatibility, permission, radio range, OS background behavior and peer density affect connectivity. Last-seen is not live tracking; offline map coverage depends on prior download. No delivery SLA, battery benchmark, independent security certification or verified post-iteration uplift is claimed.

**About this repository:** Documentation-only portfolio showcase. Team implementation remains private; there is no source code, install script, raw research or secret here. Use the App Store link to try the app.

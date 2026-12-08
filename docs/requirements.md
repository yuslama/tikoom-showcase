# Requirements example | Honest delivery during disconnection

This public reconstruction is based on my authored urgent connectivity and outbox requirements, not a reproduction of private tickets or proof that every device scenario passed.

**User problem:** Festival friends move in and out of range. A user should not be blocked from an otherwise usable chat, lose a composed message, or mistake transmission for delivery.

**Core scope:** Group chat over any supported active peer transport; local pending messages, reconnection/resend, recipient acknowledgements and explicit states. Out of scope: global offline delivery guarantee, cloud fallback, permanent multi-hop store-and-forward, emergency communication.

| Given | When | Then | Verification |
| --- | --- | --- | --- |
| Bluetooth is off but a supported paired Wi-Fi Aware connection is active | User opens group | Chat remains accessible over available connection; Bluetooth guidance should not unnecessarily block it | Real compatible phones |
| No peer is reachable | User sends text | Sender retains message with a pending indicator | Unit + real disconnection scenario |
| Pending message is stored | App relaunches and eligible peer returns | Pending state survives; service attempts resend | Persistence + reconnect scenario |
| Only some recipients acknowledge | Sender views message | State reflects partial delivery, not delivery to everyone | Receipt state test |
| A relayed packet arrives twice | Recipient receives duplicate | The message is not displayed twice | Fake mesh/router test |

These cases express intended behavior and selected historical implementation. Independent full scenario retesting was not established.

**Proposed success metrics:** direct completion of invite/reconnect flow, share of messages with confirmed delivery under defined network conditions, time to receipt, retry expiry frequency and user understanding of pending/last-seen state. Evaluate battery cost and device support jointly. No target or outcome is invented.

[← Back to project overview](../README.md)

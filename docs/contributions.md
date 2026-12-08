# My role in Tikoom

Team final challenge, 2026. My primary role was PM with hands-on AI-assisted iOS development.

| Workstream | My work | Boundary |
| --- | --- | --- |
| Product | Focused requirements on friend coordination under poor signal; created and prioritized the backlog. | Shared research, product decisions and team delivery. |
| Testing | Authored tasks for execution/synthesis and severity-based bug triage with independent real-device retesting expectations. | Teammates conducted the recorded sessions and synthesis; completion status is not proof of all retests. |
| Mesh | Authored the initial BLE PR: shared service, fragmentation, peer presence, bounded flooding and fake network. | Informed by Bitchat; later Wi-Fi Aware and map work involved teammates. |
| Messaging | Authored early chat, voice/photo and alert PRs; addressed chat access when an alternate transport exists and sender outbox/resend. | Other developers built group/pairing/navigation and participated in integration. |
| Encryption | Authored keyed-group encryption, default-on change and later beta hardening. | Not an independent audit, not proof of all groups encrypted. |
| Quality and releases | Authored onboarding/settings/chat polish, accessibility/Assistive Access, localization, CI fixes and staging promotions. | Team design, release and verification; not sole authorship. |

December 8 author-filtered GitHub search: 58 PRs, 54 merged across branches, four not merged. Includes promotions, revisions and polish, not 54 independent features. December 7 tracker snapshot: 248 of 249 listed issues authored by me; not all assigned to me or implemented by me.

## AI-assisted workflow

I used coding assistants extensively and encouraged teammates to connect approved backlog and repository context to their agents. I put technical expectations, readable user intent and acceptance checks into the same issues. I treat generated changes as proposals to inspect and verify; a teammate still owns their implementation, and a person must verify the intended user experience.

Example: pending messages. My requirements explained that chat should remain accessible if any usable transport exists, the sender's pending message should survive a relaunch, and delivery status must reflect confirmation, not mere transmission. I authored and was assigned the urgent tickets; commit history corroborates my related implementation. Real-device disconnect/reconnect and receipt verification are the correct acceptance checks. No AI transcript proves which particular lines were generated or whether every teammate adopted the workflow.

AI adoption, hours saved and productivity impact were not measured. I would evaluate clarification requests, acceptance-criteria regressions and review cycles rather than treating issue or commit volume as output quality.

[← Back to project overview](../README.md)

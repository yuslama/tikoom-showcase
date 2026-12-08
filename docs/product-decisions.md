# Product decisions and validation

Five participants in early concept research reported poor signal; four described separation. The team chose nearby group coordination (join, chat, alert, location and meeting point) over lineup discovery or a general festival app. Organizer integration was deferred. The sample was small and recruited; no population prevalence or commercial demand is implied.

## Working-app observations

| Task | Direct | Indirect | Unclassified |
| --- | ---: | ---: | ---: |
| Create group | 3 | 1 | 0 |
| Invite friends | 1 | 3 | 0 |
| Extend Reach | 1 | 2 | 1 |
| Message / Quick Chat | 4 | 0 | 0 |
| Voice note / photo | 3 | 1 | 0 |
| Alert | 4 | 0 | 0 |
| Meeting point / navigate | 2 | 2 | 0 |
| Friend location / navigate | 2 | 0 | 2 |
| **Total** | **20** | **9** | **3** |

Four distinct records × eight tasks = 32 slots. This is a sanitized aggregate from the team's testing transcription. Of 29 classified outcomes, 20 were direct and 9 indirect; indirect is not direct success. Two slots were not recorded and one was not tested; none is treated as a measured failure. The concept and working-app records are separate samples, not additive.

Invite/pairing and meeting-point flows had more friction than core chat and alerts. Separate heuristic review flagged state visibility, terminology and feedback. I authored testing, synthesis and severity-based bugfix requirements; teammates conducted/synthesized testing and addressed pairing/map fixes. I directly addressed transport-dependent chat access and pending-message delivery. No post-fix improvement was measured.

## Next validation (proposed)

| Risk | Next experiment |
| --- | --- |
| Value | Observe whether groups actually reconnect at an event; repeat use after the event. |
| Usability | Repeat invitation, pairing and meeting-point tasks; distinguish direct and assisted completion. |
| Feasibility | Measure message delivery/latency, last-seen age, battery and device behavior under movement and disconnection. |
| Viability | Investigate organizer interest, map costs, onboarding friction and repeat usage. |

No field SLA, retention, commercial traction or quantified uplift is asserted.

[← Back to project overview](../README.md)

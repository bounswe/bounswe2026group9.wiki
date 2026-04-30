## Requirements Review
### Where We Stand

**Implemented and stable:**
- All core FRU/FRS for event creation, lifecycle, visibility, comments, ratings, bookmarks, going, capacity, host profiles, notifications, multi-location storage, equipment, categories, past events, guest access control, auth/roles.
- FRS-4 discovery is now feature-complete on the backend (advanced filters, distance ranking, custom time windows, accessibility filtering, default-area persistence) on the `feat/advanced-discovery-filters` branch.
- NFR-03 (HTTPS), NFR-04 (private-event backend enforcement), NFR-08 (mobile-friendly), NFR-09 (no GPS persistence) are met.

**Partial:**
- FRS-8.2 ordered itinerary segments (#149 open).
- Discovery UI consumption on web (#156) and mobile (#159) — backend ready, clients in progress.
- NFR-01, NFR-05, NFR-06, NFR-07 — implemented but not yet measured/verified at scale.

**Suspended (out of final scope, will be documented):**
- FRS-9.1/9.2 reporting and admin tooling.
- Automated CI testing on web/Android.
- AI voice agent.
- Nice-to-haves: online meeting events (FRU-1.1.2.1), P2P messaging (FRU-3.1.2.2).

---

### What We'll Cover for Final Delivery

**Backend**
1. Merge advanced discovery filters → closes FRS-4 entirely.
2. Itinerary segments (#149) → closes FRS-8.2.
3. Backend hardening (#152): structured logging + request timing → satisfies NFR-05, NFR-07.
4. E2E + performance suite (#153): 10K-event seed, golden-path scenarios, load test → verifies NFR-01, NFR-06.
5. QR code attendance (#232) and detailed post-event review (#235).
6. Three new committee features: notification-based recommendations, similar-events endpoint, suggested filter on Discovery.

**Clients**
- Web/mobile consumption of discovery filters, multi-location route mapper, QR code, review section, clickable profiles.
- Standards conformance issues (#243–#249, #251, #254): WCAG, JSON-LD, OpenAPI, RFC 3339, GeoJSON.

**Out of scope (documented as scope cut):** reporting, admin, automated web/Android CI, voice agent, online meetings, P2P messaging.

---

### Plan for Unimplemented Requirements

| Gap | Plan |
|---|---|
| FRS-8.2 itinerary | Lock backend contract this week, hand to UI teams. |
| NFR-01 / NFR-06 | Seed 10K events, run query benchmark in #153; tune indexes if >2s. |
| NFR-05 / NFR-07 | Add structured logging middleware in #152; track 5xx rate. |
| New 3 features | Backend-light (1 endpoint each), ship in week 2; UI in week 3. |
| Suspended items | Justify in final report rather than implement. |

**Sequencing:** Week 1 — merge discovery PR, start hardening, open issues for new features. Week 2 — itinerary, QR, review, recommendations/similar/suggested. Week 3 — E2E + perf verification, freeze.


## Acceptance Testing Strategy

## Data Strategy

## Example Acceptance Tests

## Individual Contributions

### Battal Hazar

### Can Emir Bora
- Created Lab Report 9 Page on wiki sidebar
- Wrote Requirements Review and put it on [Lab Report 9](https://github.com/bounswe/bounswe2026group9/wiki/Lab-9-Report) 

### Faik İhsan Südüpak

### İbrahim Fırat Yoğurtçu

### Muhittin Köybaşı

### Mustafa Koyuncu



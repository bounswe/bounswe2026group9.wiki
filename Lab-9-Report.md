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

### Acceptance Test AT-01 — Accessibility-Aware Event Discovery & Bookmark Lifecycle

> **Format:** Lecture-style acceptance test following the 6-stage process
> (define → plan → derive → run → negotiate → accept/reject).
> **Level:** Acceptance / Validation (V-Model top level).
> **Performed by:** Customer (Bounswe course staff acting as product owner) in the
> customer environment (production deployment at `thesocialeventmapper.social` and the
> released Android build), not by the development team on the dev site.

---

#### 1. Acceptance Criteria

The system passes AT-01 if and only if **all** of the following hold for a representative
end-user persona ("Aylin", a wheelchair user looking for events near Boğaziçi University):

| ID | Criterion | Source Requirement |
|---|---|---|
| AC-1 | Aylin can browse events as a guest with limited information; event detail pages are not accessible until she signs in. | FRU-4.1, FRU-4.2 |
| AC-2 | After signing in, Aylin can apply the **Today** quick filter combined with **wheelchair access = true** and **radius = 5 km** around her current GPS location, and only events satisfying *all three* constraints are returned. | FRS-4.3.2, FRS-4.3.3, FRU-2.1.1, FRU-2.1.1.1 |
| AC-3 | Search results are returned within **2 seconds** end-to-end (server time + render) with the database seeded to **≥ 10 000 published events**. | NFR-01, NFR-06 |
| AC-4 | Results are sorted by distance ascending; the closest matching event appears first. | FRS-4.2.1, FRS-4.2.2 |
| AC-5 | Aylin can open the event detail page, bookmark it, and the bookmark persists across sessions and devices (web ↔ mobile). | FRU-3.1.1, FRS-5.1 |
| AC-6 | When the host edits or cancels the bookmarked event, Aylin receives an in-app notification within **60 seconds**. | FRU-6.1.1, FRS-7.1, FRS-7.2, NFR-02 |
| AC-7 | Calling the private-event detail endpoint directly with Aylin's token (she is not the host) returns HTTP 403/404 — never the private payload. | FRU-4.3, FRS-3.1.3, NFR-04 |
| AC-8 | All client–server traffic during the scenario is HTTPS; no plaintext request is observed in the network capture. | NFR-03 |
| AC-9 | After the event ends, it disappears from default discovery results but remains visible on the host's profile page under "Past events". | FRS-10.1, FRS-10.2, FRS-10.3 |

**Pass threshold:** AC-1 through AC-9 must all pass. AC-3 (latency) and AC-6 (propagation
time) are measured, not estimated.

---

#### 2. Plan

| Item | Value |
|---|---|
| Environment | Production Azure Container Apps + Frankfurt Supabase; Android release build installed on a Pixel 7 over mobile data; Chrome on macOS for the web client. |
| Data | 10 000 seeded events (mixed categories, accessibility flags, geographic spread across Istanbul); one private event hosted by another user; one bookmarkable event near Boğaziçi University with `wheelchair_access=true`. |
| Personas | **Aylin** (registered, wheelchair user); **Mert** (host of the target event). |
| Tools | Browser DevTools (timings, HTTPS verification), Charles Proxy (network capture for AC-7/AC-8), stopwatch app for AC-6. |
| Schedule | Single 90-minute session with the customer present; one rerun slot reserved for negotiation. |
| Exit criteria | Signed acceptance form from the customer or written list of defects with severity. |

---

#### 3. Derived Test (concrete steps)

```gherkin
Feature: Accessibility-aware discovery and bookmark lifecycle

  Background:
    Given the production system is deployed and reachable over HTTPS
    And the database contains 10,000 published events
    And one event "Inclusive Jazz Night" exists with:
      | host                | Mert                          |
      | start_datetime      | today 20:00 Europe/Istanbul   |
      | location            | 41.0855, 29.0510 (Bebek)      |
      | wheelchair_access   | true                          |
      | visibility          | public                        |
    And one private event "Closed Workshop" exists hosted by another user

  Scenario: Aylin discovers, bookmarks, and is notified
    Given Aylin opens the mobile app as a guest near Boğaziçi University
    When she taps any event card on the discovery list
    Then she is redirected to sign-in                                # AC-1

    When she signs in and sets quick_filter=Today, wheelchair=true, radius=5km
    And she submits the search
    Then the response arrives in ≤ 2,000 ms                          # AC-3
    And every returned event has wheelchair_access=true              # AC-2
    And every returned event starts within today (Europe/Istanbul)   # AC-2
    And every returned event is within 5 km of her GPS               # AC-2
    And results are ordered by ascending distance                    # AC-4
    And "Inclusive Jazz Night" appears first

    When she opens "Inclusive Jazz Night" and taps Bookmark
    Then the bookmark is persisted
    When she signs in to the web client
    Then "Inclusive Jazz Night" appears in her bookmarks list        # AC-5

    When Mert edits the event title to "Inclusive Jazz Night — moved to 21:00"
    Then Aylin receives an in-app notification within 60 seconds     # AC-6
    When Mert cancels the event
    Then Aylin receives a cancellation notification within 60 seconds # AC-6

    # Security probes (run in parallel by tester)
    When Aylin's token is used to GET /events/{closed_workshop_id}
    Then the response is 403 or 404 and no private fields leak       # AC-7
    And the captured traffic shows only TLS 1.2+ HTTPS connections   # AC-8

    # Lifecycle probe (after event end_datetime passes)
    When the current time advances past the event's end_datetime
    Then "Inclusive Jazz Night" disappears from default discovery    # AC-9
    And it appears on Mert's host profile under Past events          # AC-9
```

---

#### 4. Run

The customer executes the scenario above in the customer environment.
Each criterion is recorded with **observed value, expected value, pass/fail, evidence
(screenshot / HAR file / log line)**.

| AC | Observed | Expected | Result | Evidence |
|---|---|---|---|---|
| 1 | … | guest blocked | ☐ | screenshot |
| 2 | … | all 3 constraints honored | ☐ | request log |
| 3 | … ms | ≤ 2 000 ms | ☐ | DevTools timing |
| 4 | … | distance ascending | ☐ | result list |
| 5 | … | bookmark cross-device | ☐ | screenshots |
| 6 | … s / … s | ≤ 60 s each | ☐ | stopwatch |
| 7 | HTTP … | 403/404 | ☐ | curl output |
| 8 | … | TLS 1.2+ only | ☐ | Charles capture |
| 9 | … | hidden / visible on profile | ☐ | screenshots |

*(table left blank intentionally — execution is not part of this submission.)*

---

#### 5. Negotiate Results

If any criterion fails, the customer and the team meet to classify it:

- **Blocking** (must fix before acceptance): AC-1, AC-7, AC-8 — security/access invariants.
- **Negotiable severity**: AC-3 (e.g., 2.4 s instead of 2.0 s — may be accepted with a
  documented index-tuning ticket), AC-6 (e.g., 75 s — may be accepted with a follow-up
  on the notification worker cadence).
- **Defect, non-blocking**: AC-4 sort ordering off-by-one for ties; recorded as a known
  issue and scheduled post-release.

The negotiation outcome is one of:
1. **Accept as-is** (all blocking pass, soft criteria within agreed tolerance).
2. **Conditional accept** with a fix list and a re-test date.
3. **Reject** — system returned to development.

---

#### 6. Decision

The customer signs the acceptance record stating one of the three outcomes above.
A signed *Accept as-is* or *Conditional accept* closes AT-01 and authorises the
final delivery release tag.

## Individual Contributions

### Battal Hazar

### Can Emir Bora
- Created Lab Report 9 Page on wiki sidebar
- Wrote Requirements Review and put it on [Lab Report 9](https://github.com/bounswe/bounswe2026group9/wiki/Lab-9-Report) 

### Faik İhsan Südüpak

### İbrahim Fırat Yoğurtçu

### Muhittin Köybaşı

### Mustafa Koyuncu



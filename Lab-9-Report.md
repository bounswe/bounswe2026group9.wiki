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

## [Data Strategy](https://github.com/bounswe/bounswe2026group9/wiki/Data-Strategy) (Summary)

Our test data strategy is **integration-first**: tests run against a real Supabase PostgreSQL database, with only external side-effects (SMTP, OAuth, storage, `pg_cron`) mocked. Data is organized in three layers — unit fixtures, an integration suite, and an E2E scenario seed (~10K events, ~500 users) used to validate Discovery, Suggested-event, and notification flows alongside scalability NFRs.

**Accumulating test data.** Unit and integration tests generate **run-scoped, ephemeral data** via `backend/tests_support.py`: every record is namespaced with a per-run `TEST_RUN_ID` and a domain prefix (`testuser_`, `eventtest_`, `notiftest_`, …), then deleted by an `autouse` cleanup fixture using a `LIKE` pattern, so parallel CI jobs never collide. For larger flows, a **scenario seed corpus** (`backend/seed/scenario_seed.py`) populates 4 interest-clustered user groups, a temporally spread event set across 81 cities, attendance histories, threaded comments, and a notification backlog. The corpus is captured as a versioned `pg_dump` snapshot and `pg_restore`d before nightly E2E runs so every PR sees the same baseline.

**Synthetic vs. existing data.** Mostly **synthetic** — Faker-generated user profiles, semi-synthetic event titles built from city × category templates (no Lorem ipsum), city-centered coordinates with Gaussian noise, programmatic dates spanning ±180 days, and in-memory PIL JPEGs paired with a mocked storage URL. The 15 predefined categories from `migration 002` are reused as-is. The seeder is gated by `SEED_SCENARIO=1` and only runs against `staging`/`test` projects.

**Methodologies.** Backend uses **pytest** with an integration-first fixture pyramid plus `hypothesis` for invariant smoke tests. Frontend uses **Jest + RTL + MSW** with handlers fed from the same seed JSON snapshots so backend/frontend schemas stay in sync. Mobile uses **JUnit + MockK + Compose Testing**. End-to-end **scenario testing** (not unit) is driven by **Playwright** for web and **Maestro** for Android, exercising journeys such as the community recommendation loop, host lifecycle, private-access via invite, and capacity / age-gate enforcement.

**Validating realism.** Validation is layered: (1) **statistical** — long-tail category distribution, going-per-event mean/std, geographic spread, and comment density are checked with SQL aggregates and a Gini coefficient, with ±20% deviation triggering a snapshot regenerate; (2) **behavioral / NFR** — k6 load tests confirm discovery search p95 < 2 s with 10K events, 5xx rate < 1% under 500 concurrent users, and cancelled events vanish from Discovery within 60 s; (3) **named scenario walkthroughs** — each customer-facing scenario (relocation-based suggestions, notification-driven recommendations, "you may also like", Suggested filter, host leaderboard) is asserted in a Playwright run with screenshots, so the demo flow is reproducible without manual UAT; (4) **schema-drift protection** — migrations run on a clean DB in CI and the seed is `pydantic`-validated against backend response models so any drift fails fast.


## Example Acceptance Tests

### **AC01 - Battal**

| Field | Description |
|---|---|
| Test Case ID | TC-ACC-DISC-MOB-01 |
| Title | Mobile Advanced Discovery Filtering |
| Priority | High |
| Related Requirements | FRU-2 / FRS-4, NFR-01, NFR-08 |
| Preconditions | The mobile app is installed and connected to the deployed backend. The user is logged in as a Registered User. The test database contains events with different categories, locations, dates, and accessibility values. |
| Test Data | Category: Music; Date: Today; Radius: 5 km; Accessibility: Wheelchair accessible; User location: seeded test location; Dataset: normal dataset or 10,000-event dataset for performance verification. |
| Test Steps | 1. Open the mobile application. <br> 2. Log in as a registered user. <br> 3. Navigate to the Discovery screen. <br> 4. Apply category filter: Music. <br> 5. Apply date filter: Today. <br> 6. Apply distance radius: 5 km. <br> 7. Enable wheelchair accessibility filter. <br> 8. Submit the search/filter request. <br> 9. Observe the returned event list and ordering. |
| Expected Result | The system displays only events matching all selected filters. Events outside the selected radius, category, time window, or accessibility condition are not shown. Results are ordered according to distance/ranking rules. The mobile UI remains usable and responsive. Search results are returned within 2 seconds when tested against the required dataset. |
| Actual Result | To be filled during execution. |
| Status | To be filled as Pass/Fail. |
| Defect ID | To be filled if the test fails. |
| Notes | This test validates mobile consumption of the advanced discovery backend and should be included in regression after discovery-related changes. |

### **AC02 - Can Emir**

| Field | Value |
|---|---|
| **Title** | Wheelchair user discovers a nearby event today, bookmarks it, and is notified when it changes |
| **Priority** | High |
| **Module** | Discovery + Bookmark + Notifications |
| **Type** | Acceptance / Validation (Level 3) |
| **Performed by** | Customer in customer environment (production web + Android release build) |
| **Requirements** | FRU-2.1, FRU-3.1.1, FRU-4.1, FRS-3.1.3, FRS-4.3.2, FRS-4.3.3, FRS-5.1, FRS-7.1, NFR-01, NFR-04 |
| **Automated** | No (manual; backend filters covered by automated tests) |

#### Description
Verify that a registered user can find an accessible event near her, view its details only after sign-in, bookmark it, and receive a notification when the host edits or cancels it — within the agreed performance and security limits.

#### Pre-conditions
- Production system reachable over HTTPS.
- DB seeded with ≥ 10 000 published events.
- One target event exists today, near Boğaziçi University, `wheelchair_access = true`, public.
- One private event exists, hosted by a different user.
- Test account "Aylin" registered and signed out.

#### Test Data
- Filters: `quick_filter = today`, `wheelchair = true`, `radius_km = 5`, GPS = (41.0855, 29.0510).
- Aylin's bearer token (after sign-in).

#### Steps

| # | Step | Expected |
|---|---|---|
| 1 | As guest, tap any event card on Discovery | Redirected to sign-in (no detail shown) |
| 2 | Sign in as Aylin and apply the filters above | Results return in ≤ 2 s; every result is today, wheelchair-accessible, within 5 km, sorted by ascending distance; target event appears first |
| 3 | Open target event detail and tap Bookmark | Bookmark saved; visible in bookmarks on web client too |
| 4 | Host edits the event title | In-app notification arrives within 60 s |
| 5 | Host cancels the event | Cancellation notification arrives within 60 s |
| 6 | With Aylin's token, `GET /events/{private_event_id}` | HTTP 403/404, no private fields in response |
| 7 | Wait until target event's `end_datetime` passes | Event removed from default discovery; still visible on host's profile under Past events |

#### Expected Result
All seven steps pass. Failure of step 1, 6, or 7 is blocking; deviations on step 2 latency or step 4–5 propagation time are negotiable within agreed tolerance.

#### Actual Result
*(filled by tester at execution)*

#### Post-condition
Aylin's bookmark removed, test events cleaned up, account left signed out.

#### Status
Pass / Fail — *(filled by tester)*

#### Notes
Single test covers four requirement families (discovery, access control, bookmark+notifications, archiving) and three NFRs (latency NFR-01, scale NFR-06, transport NFR-03 + private-event enforcement NFR-04) in one user journey, executed in the customer environment per the lecture's acceptance-testing definition.

### **AC03 - Mustafa**

| Field | Description |
|---|---|
| Test Case ID | TC-ACC-EVT-MOB-03 |
| Title | Private Event Creation for Unregistered User |
| Priority | High |
| Related Requirements | Event Creation & User Authentication |
| Preconditions | The application is installed on the target Android device. The user "Ali Kaymaz" does not have an existing account in the database. The application is in a fresh state and not logged in. |
| Test Data | User Email: ali.kaymaz@boun.edu.tr; Password: BounRunner2024!; Title: Boğaziçi Running Club: Sprint Session; Description: A private fast-paced sprint for club members from Aşiyan to Karaköy; Start: Aşiyan; End: Karaköy; Visibility: Private; Category: Sports / Sprinting. |
| Test Steps | 1. Launch the application and select the “Create Event” button. <br> 2. Select the “Sign Up” option and enter the test email, password, and contact visibility settings. <br> 3. Sign in using the newly created credentials. <br> 4. Open the sidebar menu and select the “Create Event” option. <br> 5. Enter the Event Title, Description, Start Time, and Duration. <br> 6. Upload an Event Image from the device gallery. <br> 7. Enter "Bebek" as the start point and "Sarıyer" as the end point. <br> 8. Select the "Sports/Sprint" category and toggle the visibility setting to "Private." <br> 9. Click the button to finalize the event creation. |
| Expected Result | The system prevents access initially and requires sign-up. Account creation redirects to the Log In page. Authentication leads to the main interface. The form accepts all data and provides an image preview. The system calculates and displays the suggested route. Upon submission, a success message is displayed. The event status is marked as “Published,” and it is visible in "My Events" but not in public search. |
| Actual Result | To be filled during execution. |
| Status | To be filled as Pass/Fail. |
| Defect ID | To be filled if the test fails. |
| Notes | This test validates the full end-to-end flow from registration to private event publishing for a new student user. |

 ### **AC04 - İbrahim Fırat Yoğurtçu**

| Field | Description |
|---|---|
| Test Case ID | TC-ACC-EVENT-CAPACITY-01 |
| Title | Capacity Enforcement Blocks New "Going" When Event Is Full |
| Priority | Critical |
| Related Requirements | FRU-3 / FRS-5, FRS-6, NFR-04 |
| Preconditions | The web frontend is deployed and connected to the deployed backend over HTTPS. A host account has created and **published** a public event `İstanbul Sahil Koşusu — Sabah Seansı` (Sports, 2026-05-15 07:00, Caddebostan Sahil) with `attendeeLimit = 2`. One seeded registered user is already in the Going list, so `goingCount = 1`. Two additional registered users (User A and User B) exist, are verified, are not 18+ restricted, and are not yet in the Going list. |
| Test Data | Event title: `İstanbul Sahil Koşusu — Sabah Seansı`; Capacity: 2; Initial goingCount: 1; User A: `user_a@test.com` / `User_A_Pass!23`; User B: `user_b@test.com` / `User_B_Pass!23`. |
| Test Steps | 1. Open the web application and log in as User A. <br> 2. Navigate to the event detail page for the seeded event. <br> 3. Click the **Going** button while the capacity indicator shows `1 / 2`. <br> 4. Observe the updated event detail UI (capacity indicator, status badge, CTA state). <br> 5. Log out User A and log in as User B. <br> 6. Open the same event detail page and inspect the Going button state. <br> 7. Issue a direct `POST /api/events/<id>/going` request with User B's auth token, bypassing the disabled UI. <br> 8. Reload the event detail page as User B and re-check the attendee list. <br> 9. Log in as the host and open the host dashboard view of the event. |
| Expected Result | After Step 3 the Going button transitions to the active state and `goingCount` becomes `2 / 2`. From Step 4 onward the UI shows a `FULL / Sold Out` status badge and the Going CTA is disabled with a clear "Event is full" message. In Step 7 the backend rejects the request with HTTP `409 Conflict` (or `400`) and an error body such as `{"detail": "Event is full"}`, and `goingCount` remains `2`. In Step 8 User B is not present in the attendee list and no confirmation notification is delivered to User B. In Step 9 the host dashboard shows attendee count `2 / 2` containing only the seeded user and User A. Capacity is enforced consistently in both the UI and the backend. |
| Actual Result | To be filled during execution. |
| Status | To be filled as Pass/Fail. |
| Defect ID | To be filled if the test fails. |
| Notes | This test simultaneously validates UI-level enforcement (Steps 4, 6) and backend-level enforcement (Step 7), as the Acceptance Testing Strategy requires both layers to enforce capacity. Should be included in regression after any change to the Going / capacity / event-detail flows. Can be automated with Playwright for the UI steps and an authenticated `request.post()` for the API bypass step. |

## Individual Contributions

### Battal Hazar
- Created acceptance test example TC-ACC-DISC-MOB-01.
- Rewieved Requirements Review and Acceptance Test Strategy pages.

### Can Emir Bora
- Created Lab Report 9 Page on wiki sidebar
- Wrote Requirements Review and put it on [Lab Report 9](https://github.com/bounswe/bounswe2026group9/wiki/Lab-9-Report) 
- Reviewed Data Strategy and Acceptance Testing Strategy Pages

### Faik İhsan Südüpak

### İbrahim Fırat Yoğurtçu
- Opened issue [#267](https://github.com/bounswe/bounswe2026group9/issues/267) for the Data Strategy deliverable.            
- Defined the project's data strategy and authored the [Data Strategy](https://github.com/bounswe/bounswe2026group9/wiki/Data-Strategy) wiki page. [#267](https://github.com/bounswe/bounswe2026group9/issues/267)  
### Muhittin Köybaşı

### Mustafa Koyuncu
- Created acceptance test - 03


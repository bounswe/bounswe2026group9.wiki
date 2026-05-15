# Final Milestone Report of CMPE 354 Spring 2026

**Group Number:** 9

---

## 1. Meeting Notes

### Weekly Meetings

- [Weekly Meeting 1 (15.02.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-1)
- [Weekly Meeting 2 (18.02.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-2)
- [Weekly Meeting 3 (25.02.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-3)
- [Weekly Meeting 4 (04.03.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-4)
- [Weekly Meeting 5 (11.03.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-5)
- [Weekly Meeting 6 (18.03.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-6)
- [Weekly Meeting 7 (25.03.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-7)
- [Weekly Meeting 8 (01.04.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-8)
- [Weekly Meeting 9 (08.04.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-9)
- [Weekly Meeting 10 (15.04.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-10)
- [Weekly Meeting 11 (29.04.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-11)
- [Weekly Meeting 12 (06.05.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-12)
- [Weekly Meeting 13 (13.05.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Weekly-Meeting-13)

### Stakeholder Meetings

- [Stakeholder Meeting 1 (05.03.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Stakeholder-Meeting)
- [Stakeholder Meeting 2 (04.05.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Stakeholder-Meeting-2)

### Customer Meetings

- [Customer Meeting 1 (18.02.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Customer-Meeting-1)
- [Customer Meeting 2 (18.04.2026)](https://github.com/bounswe/bounswe2026group9/wiki/Customer-Meeting-2)

---

## 2. Project Documentation

- **Final SRS:** [Final Requirements](https://github.com/bounswe/bounswe2026group9/wiki/Final-Requirements)
- **Final Design:**
  - [Use Case Diagram (Final)](https://github.com/bounswe/bounswe2026group9/wiki/Use-Case-Diagram-Final2)
  - [Class Diagram (Final)](https://github.com/bounswe/bounswe2026group9/wiki/Class-Diagram-Final)
  - [Sequence Diagram (Final)](https://github.com/bounswe/bounswe2026group9/wiki/Sequence-Diagram-Final2)
- **Deployed Web App:** https://thesocialeventmapper.social
- **Mobile Release:** [1.0.0 (Official Release)](https://github.com/bounswe/bounswe2026group9/releases/tag/final-milestone)

---

## 3. Project Review

### Executive Summary

**1. Project Status Summary**

Social Event Mapper reached its Final Milestone as a fully functional, three-platform production application: a **FastAPI** backend deployed on Azure Container Apps, a **Next.js** web frontend, and a **Kotlin/Jetpack Compose** Android app. All planned Final Milestone features were implemented, deployed, and demonstrated. Since the MVP (April 7), the team merged **48 pull requests** covering: multi-location itinerary support, QR code check-in (attendee QR generation + host-side scan), free-text host reviews with attendance-based eligibility enforcement, personalised "Suggested for You" event discovery, similar events ranking, event recommendation notifications, place autocomplete and address display, advanced discovery filters (multi-select categories, accessibility, distance sort), WCAG 2.1 accessibility hardening, Schema.org structured data, NFR hardening (rate limiting, security headers, input sanitisation, structured logging), and full automated test suites for all three platforms. The live application is available at **https://thesocialeventmapper.social** and the Android APK is attached to the [final-milestone release](https://github.com/bounswe/bounswe2026group9/releases/tag/final-milestone).

**2. Deliverable Status**

| # | Deliverable | Status |
|---|-------------|--------|
| D1 | Meeting Notes (13 weekly + 2 stakeholder + 2 customer) | ✅ Completed |
| D2 | Final SRS | ✅ Completed — [Final Requirements](https://github.com/bounswe/bounswe2026group9/wiki/Final-Requirements) |
| D3 | Final UML Design (Use Case, Class, Sequence) | ✅ Completed — all three diagrams updated to reflect final implementation |
| D4 | Project Review (this document) | ✅ Completed |
| D5 | Progress Based on Teamwork (requirements status, API scenarios, UI/UX, standards, testing) | ✅ Completed |
| D6 | Individual Contributions (all 6 members, since MVP) | ✅ Completed |
| D7 | Final Software Release (`final-milestone` tag, v1.0.0, non-pre-release) | ✅ Completed |

All deliverables are committed to the repository or wiki. The software is containerised (`docker-compose.yml`), deployed, and accessible. The README contains step-by-step setup instructions for both web and mobile. The mobile `.apk` is attached to the GitHub release.

**3. Final Release Notes**

**Release: 1.0.0 (final-milestone) — Social Event Mapper**

Live deployment: https://thesocialeventmapper.social

*Features present in the final release:*

- **Authentication:** Email/password registration with email verification; Google OAuth sign-in; JWT access token + HttpOnly refresh cookie rotation; account lockout after repeated failed logins; rate limiting on auth endpoints (HTTP 429 with `Retry-After`)
- **Event Lifecycle:** 7-step event creation (draft → publish); title, description, category, start/end datetime, location, images required to publish; edit with change notifications; cancel (removes from discovery, page stays accessible with label); delete (only cancelled/ended); auto-mark as ended when end time passes
- **Multi-Location & Itinerary:** Hosts can define an ordered route across multiple locations with one designated as primary; optional time-based itinerary segments with start/end times per stop; segment times validated against overall event window; location search with address autocomplete and reverse-geocode display
- **Event Discovery:** Map view and list view with seamless switching; quick filters (Today, This Week, Upcoming); text search; multi-select category filter; temporal filter; accessibility feature filter; distance sort (resolves from saved default area); proximity and time-based ranking; result count limiting; URL reflects all active filters (shareable searches)
- **Personalised Discovery:** "Suggested for You" filter — derives category preferences from user's past attendance history; falls back to general discovery with `suggested_fallback=true` flag for users with no history; similar events section on each event detail page, scored by shared categories + same host + geographic proximity
- **Private Events:** Private events appear in discovery with a "Private" badge and limited preview; registered users can send an access request (host receives notification); host can approve (creates access grant) or reject; host can generate token-based invite links (with configurable `max_uses` and `expiry`); invite acceptance creates access grant idempotently
- **Attendance & QR Check-In:** Mark as Going (capacity enforcement); attendee receives a signed QR token; host scans attendee's QR code to mark checked in (with timestamp); duplicate check-in rejected; host can view full attendee roster with check-in status
- **Social:** Comments on events (create, list, delete; host can moderate); bookmarks (with update/cancellation notifications); host profiles (hosted events past/upcoming, ratings, contact info per privacy settings); free-text host reviews; rating eligibility enforced — user must have a Going attendance record on at least one ended event by that host
- **Notifications:** In-app notifications for event updates, event cancellations, access requests, and event recommendations; unread badge; mark-as-read and mark-all-as-read
- **Standards & NFRs:** HTTPS only; private event details not returned by backend to unauthorised callers (even via direct API); input sanitisation (HTML escape on all user text); security headers (`X-Content-Type-Options`, `X-Frame-Options`, `Strict-Transport-Security`); WCAG 2.1 ARIA roles and focus management on web; Schema.org/JSON-LD structured data on event and profile pages; structured backend logging (timestamp, event ID, action type); OpenAPI 3.1 contract at `/docs`

*Changelog since MVP Milestone (April 7, 2026):*

- Multi-location itinerary with segment time validation ([#265](https://github.com/bounswe/bounswe2026group9/pull/265), [#293](https://github.com/bounswe/bounswe2026group9/pull/293), [#309](https://github.com/bounswe/bounswe2026group9/pull/309), [#324](https://github.com/bounswe/bounswe2026group9/pull/324))
- QR check-in on backend, web, and mobile ([#308](https://github.com/bounswe/bounswe2026group9/pull/308), [#302](https://github.com/bounswe/bounswe2026group9/pull/302), [#322](https://github.com/bounswe/bounswe2026group9/pull/322))
- Free-text host reviews with eligibility enforcement ([#268](https://github.com/bounswe/bounswe2026group9/pull/268), [#310](https://github.com/bounswe/bounswe2026group9/pull/310), [#313](https://github.com/bounswe/bounswe2026group9/pull/313))
- Suggested for You and Similar Events ([#301](https://github.com/bounswe/bounswe2026group9/pull/301), [#294](https://github.com/bounswe/bounswe2026group9/pull/294), [#304](https://github.com/bounswe/bounswe2026group9/pull/304), [#307](https://github.com/bounswe/bounswe2026group9/pull/307), [#319](https://github.com/bounswe/bounswe2026group9/pull/319))
- Event recommendation notifications ([#298](https://github.com/bounswe/bounswe2026group9/pull/298), [#303](https://github.com/bounswe/bounswe2026group9/pull/303), [#320](https://github.com/bounswe/bounswe2026group9/pull/320))
- Going events on user profile ([#325](https://github.com/bounswe/bounswe2026group9/pull/325))
- Advanced discovery filters: multi-select categories, sort options, accessibility filter ([#264](https://github.com/bounswe/bounswe2026group9/pull/264), [#292](https://github.com/bounswe/bounswe2026group9/pull/292), [#299](https://github.com/bounswe/bounswe2026group9/pull/299), [#327](https://github.com/bounswe/bounswe2026group9/pull/327))
- Place autocomplete and address display ([#295](https://github.com/bounswe/bounswe2026group9/pull/295), [#321](https://github.com/bounswe/bounswe2026group9/pull/321))
- Clickable profile navigation everywhere ([#263](https://github.com/bounswe/bounswe2026group9/pull/263), [#296](https://github.com/bounswe/bounswe2026group9/pull/296))
- NFR hardening: rate limiting, input sanitisation, security headers, structured logging, email verification enforcement ([#323](https://github.com/bounswe/bounswe2026group9/pull/323))
- WCAG 2.1 / WAI-ARIA accessibility fixes on web ([#288](https://github.com/bounswe/bounswe2026group9/pull/288))
- JSON-LD / Schema.org structured data ([#287](https://github.com/bounswe/bounswe2026group9/pull/287))
- OpenAPI 3.1 contract formalisation ([#289](https://github.com/bounswe/bounswe2026group9/pull/289))
- ISO 8601 / RFC 3339 datetime standardisation across all three platforms ([#290](https://github.com/bounswe/bounswe2026group9/pull/290))
- GeoJSON endpoint for map rendering ([#291](https://github.com/bounswe/bounswe2026group9/pull/291))
- CI/CD infrastructure migration: AWS EC2 → Azure Container Apps ([#245](https://github.com/bounswe/bounswe2026group9/pull/245)); parallel deploy jobs with path-based change detection ([#259](https://github.com/bounswe/bounswe2026group9/pull/259))
- Automated test suites: backend unit/integration coverage improvements ([#312](https://github.com/bounswe/bounswe2026group9/pull/312)), web Playwright acceptance tests ([#332](https://github.com/bounswe/bounswe2026group9/pull/332)), mobile JUnit + Maestro E2E + k6 performance tests ([#305](https://github.com/bounswe/bounswe2026group9/pull/305), [#329](https://github.com/bounswe/bounswe2026group9/pull/329))

**4. Process Improvements Since the MVP Milestone**

The following concrete changes to the development process were made after the MVP retrospective:

*Infrastructure and deployment:*
The team migrated the backend from **AWS EC2** to **Azure Container Apps** ([#245](https://github.com/bounswe/bounswe2026group9/pull/245)) with parallel deploy jobs that detect path-based changes ([#259](https://github.com/bounswe/bounswe2026group9/pull/259)). This eliminated the manual server management overhead that caused several last-minute hotfixes during the MVP sprint and reduced cold-start deployment time. The CI was also pointed at a **dedicated test Supabase project** ([#306](https://github.com/bounswe/bounswe2026group9/pull/306)), separating test data from production data and preventing test noise from affecting the live deployment.

*Automated testing:*
The MVP relied entirely on manual frontend and mobile testing. For the Final Milestone, the team introduced: Playwright-based acceptance tests for the web application ([#332](https://github.com/bounswe/bounswe2026group9/pull/332)); JUnit unit tests, Maestro E2E flows, and k6 performance tests for the mobile app ([#305](https://github.com/bounswe/bounswe2026group9/pull/305), [#329](https://github.com/bounswe/bounswe2026group9/pull/329)); and a unit-first refactor of the backend test suite with repository-level dependency injection ([#312](https://github.com/bounswe/bounswe2026group9/pull/312)). This resolved the single largest technical debt item from the MVP retrospective and means all three platforms now have automated regression coverage in CI.

*Contribution balance:*
The MVP retrospective identified a severe contribution imbalance (one team member had <1% of code contributions). For the Final Milestone, issues were redistributed ([#159, #160, #161](https://github.com/bounswe/bounswe2026group9/issues)) and mobile feature work was more evenly distributed. The Final Milestone mobile contributions reflect a substantially more balanced split than the MVP sprint.

*Customer and TA feedback incorporation:*
Three items flagged at the MVP demo were directly addressed: location search with address autocomplete (TA request — [#295](https://github.com/bounswe/bounswe2026group9/pull/295), [#321](https://github.com/bounswe/bounswe2026group9/pull/321)), clickable profile navigation everywhere (TA request — [#263](https://github.com/bounswe/bounswe2026group9/pull/263), [#296](https://github.com/bounswe/bounswe2026group9/pull/296)), and free-text post-event reviews (instructor request — [#268](https://github.com/bounswe/bounswe2026group9/pull/268), [#310](https://github.com/bounswe/bounswe2026group9/pull/310), [#313](https://github.com/bounswe/bounswe2026group9/pull/313)). These were tracked as explicit issues from the day after the MVP demo.

*Standards compliance:*
WCAG 2.1 / WAI-ARIA accessibility and Schema.org / JSON-LD structured data — both planned-but-not-started at MVP — were implemented and merged before the Final Milestone ([#287](https://github.com/bounswe/bounswe2026group9/pull/287), [#288](https://github.com/bounswe/bounswe2026group9/pull/288)). The OpenAPI 3.1 contract was formalised and all deprecated endpoints removed ([#289](https://github.com/bounswe/bounswe2026group9/pull/289)).

*Impact on the overall project:*
The migration to Azure Container Apps reduced deployment risk and removed manual steps that previously caused last-minute infrastructure hotfixes. The automated test suites caught regressions earlier in the cycle — notably the map cluster expansion regression ([#316](https://github.com/bounswe/bounswe2026group9/pull/316)) and the mobile loadEvents race condition ([#326](https://github.com/bounswe/bounswe2026group9/pull/326)) were both caught by CI before reaching main. The combined effect was a Final Milestone sprint with significantly fewer production surprises than the MVP sprint.

**5. Final Milestone Demo Reflections**

The Final Milestone demo was presented on May 14, 2026. The demo followed two self-contained scenarios running simultaneously on web and mobile.

*Scenario 1 — Web event creation and mobile personalised discovery:* Mehmet (web) created a Bird Observation Walk with a two-stop itinerary (metro meeting point → Belgrad Forest). Emir (mobile) discovered the event via the Suggested for You filter, opened a competing event first, was deterred by the host reviews, found Mehmet's event through the Similar Events section, checked Mehmet's reviews, and joined. This scenario successfully demonstrated the itinerary timeline, Suggested for You personalisation, Similar Events ranking, and the host review system — all features added since MVP.

*Scenario 2 — Private event access and QR check-in:* Ali (mobile emulator) found Can's private beach party via the Distance sort filter resolving from his saved default area. He sent an access request. Can (physical Android phone) checked Ali's profile, confirmed his five-star ratings, and approved. Ali received the acceptance notification and joined the event. At the venue, Ali displayed his QR code on the emulator; Can scanned it with his phone, and Ali's row in the attendee roster updated to "Checked in" with a timestamp in real time.

*Lessons learned from the demo:*

1. **Running on physical hardware improves credibility.** The QR check-in sequence — emulator screen as QR display, physical phone as scanner — was the most visually convincing moment of the demo. Having physical hardware in the room rather than running everything on-screen made the interaction feel real.
2. **Pre-populated data quality matters as much as features.** The pre-existing events, review history, and attendance records set up by the data strategy were essential for making discovery and recommendation features immediately visible without waiting for data to accumulate. Investing time in demo data is as valuable as investing time in features.
3. **Scenario-driven demos are more persuasive than feature tours.** Structuring the demo around two user journeys with named personas made it easier for the audience to follow the logic of each feature and understand why it mattered in context.

**6. What Could Have Been Done Differently at the Start of the Project**

1. **Deploy a skeleton to production from day one.** The MVP sprint ended with several production-only issues (nginx routing conflict with `/notifications`, React Suspense boundary that only failed in production builds, mobile `localhost` BASE_URL, missing `public/.gitkeep`). All of these would have been found and resolved in the first week of implementation if a minimal skeleton had been deployed to EC2/Azure on day one rather than just before the demo deadline. The cost of a skeleton deployment is minimal; the cost of discovering production-only bugs 48 hours before a demo is high.

2. **Establish automated test infrastructure before writing the first feature.** Both the web and mobile platforms carried zero automated tests through the entire MVP sprint. Setting up Vitest, Playwright, and JUnit test runners alongside the project scaffolding — even without any actual test cases — would have created the habit and tooling to add tests as features were built, rather than retrofitting them as a final-sprint priority.

3. **Document all technology decisions formally at the time they are made.** The team switched from React Native to Kotlin/Jetpack Compose and from Vercel to AWS EC2 without any recorded rationale. Both decisions were made in WhatsApp and never committed to meeting notes or GitHub issues. When later contributors joined or picked up tasks, there was no explanation of why the stack looked the way it did. A one-paragraph Architecture Decision Record (ADR) at the time of each pivot would have cost 10 minutes and saved hours of confusion.

4. **Identify and address contribution imbalances at the midpoint, not at the retrospective.** The final contribution numbers — one team member at <1% of code output — were visible in the PR history throughout the sprint. The team only formally addressed this after the MVP demo. A structured mid-sprint check on issue assignment completion vs. expectations would have enabled course correction while it could still affect the MVP delivery.

5. **Treat security fundamentals as part of the initial implementation, not as a post-feature patch.** Refresh tokens and email verification tokens were stored as plaintext in the database from the start of the MVP sprint and were only hashed to SHA-256 three days before the demo ([#155](https://github.com/bounswe/bounswe2026group9/pull/155)). The same is true for the absence of security response headers and input sanitisation. These are not advanced hardening measures — they are baseline security hygiene. Including them in the initial auth and API implementations would have required no additional architecture and would have removed an entire category of last-minute security debt.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|---|---|---|
| Can Emir Bora | Backend, mobile, DevOps, and standards work. Implemented advanced discovery filters, GeoJSON map support, similar event ranking, QR token/check-in backend, Nominatim location search, mobile itinerary/similar-events/filter UI, WCAG/Schema.org/OpenAPI/RFC 3339 standards work, Maestro E2E flows, and k6 performance tests. | [PR #329](https://github.com/bounswe/bounswe2026group9/pull/329), [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327), [PR #308](https://github.com/bounswe/bounswe2026group9/pull/308), [PR #295](https://github.com/bounswe/bounswe2026group9/pull/295), [PR #294](https://github.com/bounswe/bounswe2026group9/pull/294), [PR #291](https://github.com/bounswe/bounswe2026group9/pull/291), [PR #289](https://github.com/bounswe/bounswe2026group9/pull/289), [PR #288](https://github.com/bounswe/bounswe2026group9/pull/288), [PR #287](https://github.com/bounswe/bounswe2026group9/pull/287), [Issue #281](https://github.com/bounswe/bounswe2026group9/issues/281), [Issue #232](https://github.com/bounswe/bounswe2026group9/issues/232), [Issue #269](https://github.com/bounswe/bounswe2026group9/issues/269) |
| Battal Hazar | Mobile discovery implementation. Delivered the debounced search bar, filter bottom sheet, reactive ViewModel state management, API integration, dynamic result rendering, loading/empty states, UX transitions, and manual E2E verification for discovery filters. The final implementation was consolidated into the mobile discovery filter PRs. | [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327), [PR #292](https://github.com/bounswe/bounswe2026group9/pull/292), [Issue #258](https://github.com/bounswe/bounswe2026group9/issues/258), [Issue #257](https://github.com/bounswe/bounswe2026group9/issues/257), [Issue #255](https://github.com/bounswe/bounswe2026group9/issues/255), [Issue #252](https://github.com/bounswe/bounswe2026group9/issues/252), [Issue #250](https://github.com/bounswe/bounswe2026group9/issues/250), [Issue #248](https://github.com/bounswe/bounswe2026group9/issues/248) |
| Mustafa Koyuncu | Mobile error handling and user reporting support. Contributed to fallback/error states for network and validation failures and manually tested mobile edge-case recovery paths. | [Issue #161](https://github.com/bounswe/bounswe2026group9/issues/161) |
| Muhittin Köybaşı | Web frontend and acceptance testing. Implemented host profile review text UI, multi-location route mapper and itinerary timeline, going/attended events on user profiles, Playwright end-to-end acceptance tests, standards research, and acceptance testing strategy documentation. | [PR #332](https://github.com/bounswe/bounswe2026group9/pull/332), [PR #325](https://github.com/bounswe/bounswe2026group9/pull/325), [PR #324](https://github.com/bounswe/bounswe2026group9/pull/324), [PR #313](https://github.com/bounswe/bounswe2026group9/pull/313), [Issue #330](https://github.com/bounswe/bounswe2026group9/issues/330), [Issue #317](https://github.com/bounswe/bounswe2026group9/issues/317), [Issue #266](https://github.com/bounswe/bounswe2026group9/issues/266), [Issue #239](https://github.com/bounswe/bounswe2026group9/issues/239) |
| Faik İhsan Südüpak | Backend, mobile, DevOps, CI/CD, and NFR hardening. Migrated deployment from AWS EC2 to Azure Container Apps, improved deploy pipelines, implemented backend itinerary segments, free-text host reviews, event recommendation notifications, suggested discovery, mobile QR check-in and recommendation notifications, mobile CI, backend CI isolation, backend test refactor, and security/performance/logging hardening. | [PR #323](https://github.com/bounswe/bounswe2026group9/pull/323), [PR #315](https://github.com/bounswe/bounswe2026group9/pull/315), [PR #312](https://github.com/bounswe/bounswe2026group9/pull/312), [PR #306](https://github.com/bounswe/bounswe2026group9/pull/306), [PR #305](https://github.com/bounswe/bounswe2026group9/pull/305), [PR #304](https://github.com/bounswe/bounswe2026group9/pull/304), [PR #303](https://github.com/bounswe/bounswe2026group9/pull/303), [PR #302](https://github.com/bounswe/bounswe2026group9/pull/302), [PR #301](https://github.com/bounswe/bounswe2026group9/pull/301), [PR #298](https://github.com/bounswe/bounswe2026group9/pull/298), [PR #268](https://github.com/bounswe/bounswe2026group9/pull/268), [PR #265](https://github.com/bounswe/bounswe2026group9/pull/265), [PR #259](https://github.com/bounswe/bounswe2026group9/pull/259), [PR #245](https://github.com/bounswe/bounswe2026group9/pull/245) |
| İbrahim Fırat Yoğurtçu | Web frontend and documentation. Implemented clickable profile navigation, host profile reviews, advanced web discovery filters, web automated test CI, Suggested for You, multi-location route mapper, similar events, recommendation notifications, place autocomplete/address display, QR check-in display, and authored final milestone support documentation. | [PR #322](https://github.com/bounswe/bounswe2026group9/pull/322), [PR #321](https://github.com/bounswe/bounswe2026group9/pull/321), [PR #320](https://github.com/bounswe/bounswe2026group9/pull/320), [PR #319](https://github.com/bounswe/bounswe2026group9/pull/319), [PR #309](https://github.com/bounswe/bounswe2026group9/pull/309), [PR #307](https://github.com/bounswe/bounswe2026group9/pull/307), [PR #300](https://github.com/bounswe/bounswe2026group9/pull/300), [PR #299](https://github.com/bounswe/bounswe2026group9/pull/299), [PR #297](https://github.com/bounswe/bounswe2026group9/pull/297), [PR #296](https://github.com/bounswe/bounswe2026group9/pull/296), [Issue #267](https://github.com/bounswe/bounswe2026group9/issues/267), [Issue #260](https://github.com/bounswe/bounswe2026group9/issues/260), [Issue #253](https://github.com/bounswe/bounswe2026group9/issues/253) |

### 4.2 Status of Requirements

Requirement status is evaluated against the [Final Requirements](https://github.com/bounswe/bounswe2026group9/wiki/Final-Requirements). A requirement is marked **Completed** only when it is implemented, tested, documented, and included in the deployed `final-milestone` release.

| Status | Requirement IDs | Scope / Evidence |
|---|---|---|
| Completed | `FRU-1.*`, `FRS-2.*`, `FRS-8.*` | Event creation and management are implemented with title/description/category/date validation, image upload, edit/cancel/delete lifecycle, public/private visibility, predefined and custom categories, primary and multi-location routes, itinerary segments, venue metadata, equipment requirements, age restriction, and capacity limits. Evidence: [PR #324](https://github.com/bounswe/bounswe2026group9/pull/324), [PR #309](https://github.com/bounswe/bounswe2026group9/pull/309), [PR #293](https://github.com/bounswe/bounswe2026group9/pull/293), [PR #265](https://github.com/bounswe/bounswe2026group9/pull/265), [PR #308](https://github.com/bounswe/bounswe2026group9/pull/308), [PR #328](https://github.com/bounswe/bounswe2026group9/pull/328). |
| Completed | `FRU-2.*`, `FRS-4.*` | Map/list discovery, quick filters, custom time filters, category and accessibility filters, GPS/default-area behavior, distance/start/category sorting, result ranking, "Suggested for You", fallback suggestions, and similar events are implemented on backend, web, and mobile. Evidence: [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327), [PR #319](https://github.com/bounswe/bounswe2026group9/pull/319), [PR #307](https://github.com/bounswe/bounswe2026group9/pull/307), [PR #304](https://github.com/bounswe/bounswe2026group9/pull/304), [PR #301](https://github.com/bounswe/bounswe2026group9/pull/301), [PR #299](https://github.com/bounswe/bounswe2026group9/pull/299), [PR #294](https://github.com/bounswe/bounswe2026group9/pull/294), [PR #291](https://github.com/bounswe/bounswe2026group9/pull/291), [PR #264](https://github.com/bounswe/bounswe2026group9/pull/264). |
| Completed | `FRU-3.*`, `FRS-5.*`, `FRS-6.*` | Event detail interaction, bookmarks, comments, Going attendance, capacity-full handling, attendee QR code generation, host QR scan/check-in, attendee roster, host ratings, free-text reviews, and review eligibility enforcement are implemented. Evidence: [PR #325](https://github.com/bounswe/bounswe2026group9/pull/325), [PR #322](https://github.com/bounswe/bounswe2026group9/pull/322), [PR #313](https://github.com/bounswe/bounswe2026group9/pull/313), [PR #310](https://github.com/bounswe/bounswe2026group9/pull/310), [PR #308](https://github.com/bounswe/bounswe2026group9/pull/308), [PR #268](https://github.com/bounswe/bounswe2026group9/pull/268). |
| Completed | `FRU-4.*`, `FRS-1.*`, `FRS-3.*` | Guest access, email/password authentication, Google OAuth, email verification, authenticated action ownership, public/private access control, private-event limited previews, backend-enforced private detail protection, access requests, approval/rejection, and invite links are implemented and tested. Evidence: [PR #323](https://github.com/bounswe/bounswe2026group9/pull/323), [PR #262](https://github.com/bounswe/bounswe2026group9/pull/262), [backend private access tests](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/e2e/test_private_access_flow.py), [web private access tests](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/e2e/private-event-restriction.spec.ts). |
| Completed | `FRU-5.*`, `FRS-10.*` | Host profiles show contact information subject to privacy settings, hosted events, ratings/reviews, Going events, and attended/past events. Past events are retained, marked ended, shown on profile/detail pages, and excluded from default discovery unless explicitly requested. Evidence: [PR #325](https://github.com/bounswe/bounswe2026group9/pull/325), [PR #313](https://github.com/bounswe/bounswe2026group9/pull/313), [PR #310](https://github.com/bounswe/bounswe2026group9/pull/310), [PR #296](https://github.com/bounswe/bounswe2026group9/pull/296), [PR #263](https://github.com/bounswe/bounswe2026group9/pull/263). |
| Completed | `FRU-6.*`, `FRS-7.*` | In-app notifications are implemented for event updates, event cancellations, access requests, and recommendation events based on user attendance history/preferences. Evidence: [PR #320](https://github.com/bounswe/bounswe2026group9/pull/320), [PR #303](https://github.com/bounswe/bounswe2026group9/pull/303), [PR #298](https://github.com/bounswe/bounswe2026group9/pull/298). |
| Completed | `FRS-9.1`, `NFR-01`-`NFR-12` | Rate limiting, HTTPS deployment, backend-enforced private-event protection, input sanitisation, security headers, structured logging, performance/scalability checks, location-data minimisation, mobile-friendly layouts, and authentication throttling are implemented and documented. Evidence: [PR #323](https://github.com/bounswe/bounswe2026group9/pull/323), [NFR verification](https://github.com/bounswe/bounswe2026group9/blob/main/backend/docs/NFR_VERIFICATION.md), [security audit](https://github.com/bounswe/bounswe2026group9/blob/main/backend/docs/SECURITY_AUDIT.md), [mobile testing documentation](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/TESTING.md), [web E2E tests](https://github.com/bounswe/bounswe2026group9/tree/main/frontend/e2e). |
| In Progress | None | No requirement in the final SRS remains partially implemented. |
| Not Started | None | No requirement in the final SRS remains unstarted. |

### 4.3 API Endpoints

#### API Documentation

- **Live Swagger UI:** https://api.thesocialeventmapper.social/docs
- **OpenAPI JSON:** https://api.thesocialeventmapper.social/openapi.json

#### Sample Usage Scenarios

**Scenario 1: Personalised Suggested Discovery**

- **Endpoint:** `GET /events?suggested=true&page_size=1`

- **Scenario Description:** An authenticated attendee asks for personalised event suggestions; the API ranks upcoming events based on the categories of events the user previously attended.

- **The Request:**

```bash
curl -X GET "https://api.thesocialeventmapper.social/events?suggested=true&page_size=1" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

- **The Response:**

```json
{
  "items": [
    {
      "id": "3d497d9f-2b48-4536-a1e4-8c25b94ce6ad",
      "host_id": "1deb10c8-3a8d-4521-9adc-3fc1e7d68f40",
      "title": "Bird Observation Walk - Belgrad Forest",
      "description": "A guided birdwatching walk through the ancient oak forests of Belgrad Forest, one of Istanbul's most biodiverse green spaces. We will follow a carefully planned three-stop route, pausing at key observation points where migratory and resident bird species are most active in the early morning hours.",
      "start_datetime": "2026-05-16T05:30:00+00:00",
      "end_datetime": "2026-05-16T11:00:00+00:00",
      "visibility": "public",
      "is_age_restricted": false,
      "attendee_limit": 12,
      "attendee_count": 1,
      "status": "published",
      "is_bookmarked": false,
      "attendance_status": "going",
      "access_request_status": null,
      "has_access": false,
      "going_count": 1,
      "bookmark_count": 0,
      "is_full": false,
      "categories": [
        {
          "id": "0118c152-c547-4cc0-a46a-8e2387fbb22f",
          "name": "Outdoor",
          "is_predefined": true,
          "is_approved": true
        }
      ],
      "primary_location": {
        "id": "2fab674e-113c-4b36-8414-e84447ab0b6d",
        "name": "Belgrad Ormanı",
        "latitude": 41.186599,
        "longitude": 28.969778,
        "is_primary": true,
        "order_index": 1,
        "location_address": "Belgrad Ormanı Çıkış Yolu, Bahçeköy Kemer Mahallesi, Sarıyer"
      },
      "primary_image_url": "https://cmmtbmjurkswrlnhohwh.supabase.co/storage/v1/object/public/event-images/3d497d9f-2b48-4536-a1e4-8c25b94ce6ad/44fdb215eb604017bfde0c3bb413c908.jpg?"
    }
  ],
  "total": 7,
  "page": 1,
  "page_size": 1,
  "total_pages": 7,
  "suggested_fallback": false,
  "suggested_fallback_reason": null
}
```

---

**Scenario 2: Similar Event Suggestions**

- **Endpoint:** `GET /events/{event_id}/similar`

- **Scenario Description:** A user opens an event detail page and the API computes similar upcoming events using category overlap, same-host bonus, and geographical proximity.

- **The Request:**

```bash
curl -X GET "https://api.thesocialeventmapper.social/events/3d497d9f-2b48-4536-a1e4-8c25b94ce6ad/similar"
```

- **The Response:** The actual response contained 5 ranked event cards; it is truncated to the first 2 cards here for length.

```json
[
  {
    "id": "e03211d1-3eb6-496b-9001-63ec8bf10729",
    "host_id": "82ec6e8d-2ee3-4d83-bd3f-8367f29ec226",
    "title": "Morning Birdwatching at Emirgan Grove",
    "description": null,
    "start_datetime": "2026-06-14T05:00:00+00:00",
    "end_datetime": "2026-06-14T08:00:00+00:00",
    "visibility": "public",
    "is_age_restricted": false,
    "attendee_limit": null,
    "attendee_count": 14,
    "status": "published",
    "categories": [
      {
        "id": "0118c152-c547-4cc0-a46a-8e2387fbb22f",
        "name": "Outdoor",
        "is_predefined": true,
        "is_approved": true
      }
    ],
    "primary_location": {
      "id": "45968a94-217a-429d-969c-8a73b57738bf",
      "name": "Emirgan Grove Entrance",
      "latitude": 41.0957,
      "longitude": 29.0567,
      "is_primary": true,
      "order_index": 0,
      "location_address": "Emirgan Grove, Sariyer, Istanbul"
    }
  },
  {
    "id": "b1ac67b9-6683-41a7-ba3d-d28ea5ecb51e",
    "host_id": "7eb89c8a-d000-482a-b896-5e6b3ae7e9b3",
    "title": "Kilyos Private Beach Night",
    "description": null,
    "start_datetime": "2026-06-14T18:00:00+00:00",
    "end_datetime": "2026-06-14T23:00:00+00:00",
    "visibility": "private",
    "is_age_restricted": false,
    "attendee_limit": null,
    "attendee_count": 9,
    "status": "published",
    "categories": [
      {
        "id": "0118c152-c547-4cc0-a46a-8e2387fbb22f",
        "name": "Outdoor",
        "is_predefined": true,
        "is_approved": true
      },
      {
        "id": "b981d160-9312-4e77-80dc-85ce01c53981",
        "name": "Nightlife",
        "is_predefined": true,
        "is_approved": true
      }
    ],
    "primary_location": {
      "id": "bc33c731-e5ec-42de-be69-781ca938f202",
      "name": "Kilyos Beach",
      "latitude": 41.25,
      "longitude": 29.005,
      "is_primary": true,
      "order_index": 0,
      "location_address": "Kilyos Beach, Sariyer, Istanbul"
    }
  }
]
```

---

**Scenario 3: Attendee QR Token Retrieval**

- **Endpoint:** `GET /attendances/me/{event_id}/qr`

- **Scenario Description:** A user who marked an event as Going retrieves their signed QR payload so the host can scan it during check-in.

- **The Request:**

```bash
curl -X GET "https://api.thesocialeventmapper.social/attendances/me/3d497d9f-2b48-4536-a1e4-8c25b94ce6ad/qr" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

- **The Response:** The signed token was present in the live response and is redacted here because it is a credential-like check-in payload.

```json
{
  "token": "<signed-qr-payload-redacted>",
  "expires_at": "2026-05-16T11:00:00+00:00"
}
```

---

**Scenario 4: GeoJSON Map Discovery with Spatial Ranking**

- **Endpoint:** `GET /events/geojson?quick_filter=upcoming&near_lat=41.0768&near_lng=29.0444&radius_km=1&sort=distance`

- **Scenario Description:** The map view requests nearby upcoming events as an RFC 7946 GeoJSON `FeatureCollection`, sorted by distance from the selected map center.

- **The Request:**

```bash
curl -X GET "https://api.thesocialeventmapper.social/events/geojson?quick_filter=upcoming&near_lat=41.0768&near_lng=29.0444&radius_km=1&sort=distance"
```

- **The Response:**

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [
          29.0444,
          41.0768
        ]
      },
      "properties": {
        "id": "060079be-22be-4f28-ae15-276485efd4f8",
        "host_id": "22240f60-1a1f-4365-a1b5-ee6596ef5ffc",
        "title": "Jazz Night at Bebek",
        "start_datetime": "2026-05-20T16:00:00+00:00",
        "status": "published",
        "visibility": "public",
        "primary_category": "Music",
        "attendee_count": 6,
        "attendee_limit": 30,
        "is_bookmarked": null,
        "attendance_status": null,
        "going_count": 6,
        "bookmark_count": 2,
        "primary_image_url": "https://cmmtbmjurkswrlnhohwh.supabase.co/storage/v1/object/public/event-images/background/060079be-22be-4f28-ae15-276485efd4f8.png"
      }
    }
  ]
}
```
---

### 4.4 User Interface / User Experience

#### Artifacts

- **Web Frontend Code:** [frontend/src](https://github.com/bounswe/bounswe2026group9/tree/main/frontend/src)
- **Mobile Frontend Code:** [mobile UI package](https://github.com/bounswe/bounswe2026group9/tree/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui)
- **Web Screenshot Assets:** [docs/final-ui-screenshots](https://github.com/bounswe/bounswe2026group9/tree/main/docs/final-ui-screenshots)
- **Mobile Screenshot Assets:** [docs/final-mobile-screenshots](https://github.com/bounswe/bounswe2026group9/tree/main/docs/final-mobile-screenshots)

The final UI focuses on a discovery-first event experience: users can search and filter events on a map or list, inspect multi-location event itineraries, receive personalized suggestions, manage QR-based attendance, and review hosts after events.

#### Web UI Implementation

| Surface | UX Coverage | Main Code Artifacts |
|---|---|---|
| Discovery and map browsing | Search, quick filters, suggested events, list/map mode switching, accessibility filter, location-aware sorting, and event markers. | [app/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/page.tsx), [filter-sidebar.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/discovery/filter-sidebar.tsx), [list-view.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/discovery/list-view.tsx), [map-view.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/discovery/map-view.tsx) |
| Event detail and itinerary | Event detail layout, attendee/bookmark actions, QR access, host summary, route map, ordered itinerary stops, and similar event context. | [event/[id]/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/event/%5Bid%5D/page.tsx), [itinerary-timeline.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/event/itinerary-timeline.tsx), [route-map.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/events/route-map.tsx), [event-editor.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/events/event-editor.tsx) |
| Attendance and QR check-in | Attendee QR display, host attendee roster, manual check-in state, and attendance counts. | [attendee-qr-modal.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/event/attendee-qr-modal.tsx), [attendee-roster.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/event/attendee-roster.tsx), [event/[id]/attendees/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/event/%5Bid%5D/attendees/page.tsx) |
| Profiles and host reviews | Host profile tabs, upcoming/past hosted events, average rating, free-text reviews, and profile navigation from events. | [host-profile-page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/profile/host-profile-page.tsx), [my-profile-page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/profile/my-profile-page.tsx), [profile/[id]/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/profile/%5Bid%5D/page.tsx), [profile/me/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/profile/me/page.tsx) |
| Notifications | Notification inbox and navbar notification entry point for recommendation and event updates. | [inbox/page.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/inbox/page.tsx), [navbar.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/layout/navbar.tsx) |

#### Mobile UI Implementation

| Surface | UX Coverage | Main Code Artifacts |
|---|---|---|
| Discovery and map browsing | Mobile search, filter bottom sheet, reactive discovery state, map/list discovery modes, and empty/loading/error states. | [DiscoveryScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/discovery/DiscoveryScreen.kt), [DiscoveryViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/discovery/DiscoveryViewModel.kt), [MapView.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/discovery/MapView.kt) |
| Event detail and attendee QR | Event information, similar events, attendance state, and attendee QR sheet. | [EventDetailScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/eventdetail/EventDetailScreen.kt), [EventDetailViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/eventdetail/EventDetailViewModel.kt), [AttendeeQrSheet.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/eventdetail/AttendeeQrSheet.kt) |
| Host check-in | Host QR scanner flow, attendee list, checked-in state, and manual attendance management. | [HostScanScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/checkin/HostScanScreen.kt), [HostScanViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/checkin/HostScanViewModel.kt), [HostAttendeeListScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/checkin/HostAttendeeListScreen.kt), [HostAttendeeListViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/checkin/HostAttendeeListViewModel.kt) |
| Event creation | Mobile event creation, location search, validation, and multi-location route entry. | [CreateEventScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/createevent/CreateEventScreen.kt), [CreateEventViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/createevent/CreateEventViewModel.kt) |
| Notifications and profiles | Recommendation notifications, profile screen, host profile, ratings, and hosted-event context. | [NotificationScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/notifications/NotificationScreen.kt), [NotificationViewModel.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/notifications/NotificationViewModel.kt), [ProfileScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/profile/ProfileScreen.kt), [HostProfileScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/hostprofile/HostProfileScreen.kt) |

#### Screenshots

Final screenshots are maintained in the repository under [docs/final-ui-screenshots](https://github.com/bounswe/bounswe2026group9/tree/main/docs/final-ui-screenshots) and [docs/final-mobile-screenshots](https://github.com/bounswe/bounswe2026group9/tree/main/docs/final-mobile-screenshots).

##### Web Screenshots

| Screenshot | Description |
|---|---|
| [web-discovery-filters.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-discovery-filters.png) | Web discovery page showing the map view, event markers, quick filters, personalized "Suggested for you" filter, sort controls, accessibility filter, and map/list toggle. |
| [web-event-detail-itinerary.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-event-detail-itinerary.png) | Web event detail page showing the event itinerary, multi-stop route map, attendance/bookmark actions, host summary, date/location cards, and comment entry. |
| [web-host-profile-reviews.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-host-profile-reviews.png) | Web host profile showing hosted-event statistics, average host rating, reviews tab, free-text reviews, and the rating/review form. |
| [web-attendee-roster-checkin.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-attendee-roster-checkin.png) | Web host attendee management page showing attendance count, attendee roster, pending check-in state, and manual check-in action. |
| [web-location-search.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-location-search.png) | Web event creation flow showing the location step, map picker, active route stop, and address autocomplete suggestions. |
| [web-attendee-qr.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-ui-screenshots/web-attendee-qr.png) | Web attendee QR modal showing the check-in QR code, fullscreen option, and save-image action for host-side scanning. |

##### Mobile Screenshots

| Screenshot | Description |
|---|---|
| [mobile-discovery-filters.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-discovery-filters.png) | Mobile discovery filter sheet showing suggested events, quick filters, sort options, proximity ranking, accessibility filtering, and apply/clear actions. |
| [mobile-discovery-map.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-discovery-map.png) | Mobile discovery map view showing event markers, search, notification badge, view toggle, filter badge, recenter control, and create-event action. |
| [mobile-discovery-list.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-discovery-list.png) | Mobile discovery list view showing event cards with imagery, schedule, category, attendance count, and create-event action. |
| [mobile-notifications-recommendation.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-notifications-recommendation.png) | Mobile notification inbox showing a personalized recommended-event notification and unread count controls. |
| [mobile-attendee-qr.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-attendee-qr.png) | Mobile attendee QR sheet showing the check-in QR code, fullscreen action, share/save action, and close control. |
| [mobile-host-qr-scanner.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-host-qr-scanner.png) | Mobile host scanner screen showing the camera-based QR check-in flow and attendee-list entry point. |
| [mobile-host-event-actions.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-host-event-actions.png) | Mobile host-owned event detail screen showing scan, attendee management, edit, and cancel controls. |
| [mobile-event-route-detail.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-event-route-detail.png) | Mobile event detail screen showing multi-stop route information, ordered route map, capacity, bookmark action, and going status. |
| [mobile-host-profile-reviews.png](https://github.com/bounswe/bounswe2026group9/blob/main/docs/final-mobile-screenshots/mobile-host-profile-reviews.png) | Mobile host profile showing rating, hosted events, and review entries. |

---

### 4.5 Utilized Standards

#### Compliance Summary

| Standard | Where It Is Used | Implementation Status | Evidence |
|---|---|---|---|
| [OpenAPI 3.1](https://spec.openapis.org/oas/v3.1.0) | Backend API contract, Swagger UI, OpenAPI JSON, web/mobile client integration. | Implemented | [backend/app/main.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/main.py), [Live Swagger UI](https://api.thesocialeventmapper.social/docs), [OpenAPI JSON](https://api.thesocialeventmapper.social/openapi.json) |
| [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) / ISO 8601 date-time representation | Event start/end times, itinerary segment times, invite/QR expiry, mobile and web display formatting. | Implemented | [backend/app/services/event.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/services/event.py), [backend/sql/002_create_core_tables.sql](https://github.com/bounswe/bounswe2026group9/blob/main/backend/sql/002_create_core_tables.sql), [mobile DateUtils.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/common/DateUtils.kt), [frontend event-form.ts](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/lib/event-form.ts) |
| [GeoJSON RFC 7946](https://www.rfc-editor.org/rfc/rfc7946) | Map-based event discovery and spatial event responses. | Implemented | [backend/app/models/geojson.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/models/geojson.py), [GET /events/geojson](https://api.thesocialeventmapper.social/docs#/events/list_events_geojson_endpoint_events_geojson_get) |
| [JSON-LD 1.1](https://www.w3.org/TR/json-ld11/) with [Schema.org](https://schema.org/) vocabulary | Machine-readable event and host profile metadata. | Implemented | [frontend/src/lib/structured-data.ts](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/lib/structured-data.ts), [frontend/src/components/json-ld.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/json-ld.tsx), [event detail page](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/app/event/%5Bid%5D/page.tsx), [host profile page](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/profile/host-profile-page.tsx) |
| [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.2/) practices | Accessible labels, dialogs, status/alert regions, keyboard-visible focus, filter groups, switches, combobox/listbox semantics, and mobile content descriptions. | Implemented as accessibility practices; no formal third-party WCAG certification was performed. | [filter-sidebar.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/discovery/filter-sidebar.tsx), [location-search-input.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/events/location-search-input.tsx), [attendee-qr-modal.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/event/attendee-qr-modal.tsx), [mobile DiscoveryScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/discovery/DiscoveryScreen.kt) |
| QR Code representation with signed check-in payloads | Attendee check-in QR generation on web/mobile and host-side scanning on mobile. | Implemented | [backend/app/services/attendance.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/services/attendance.py), [frontend attendee-qr-modal.tsx](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/src/components/event/attendee-qr-modal.tsx), [mobile AttendeeQrSheet.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/eventdetail/AttendeeQrSheet.kt), [mobile HostScanScreen.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/main/java/com/bounswe/group9/mobile/ui/checkin/HostScanScreen.kt) |
| [JWT RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) and [OAuth 2.0 Bearer Token usage](https://www.rfc-editor.org/rfc/rfc6750) conventions | Access-token authentication and protected API calls. | Implemented | [backend/app/services/auth.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/services/auth.py), [backend/app/middleware/auth.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/middleware/auth.py), [backend/app/main.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/app/main.py) |

#### Deep Dive

**Standard: OpenAPI 3.1**

- **Evidence:** The FastAPI application declares the API as an OpenAPI 3.1 contract, exposes `/docs`, `/redoc`, and `/openapi.json`, and documents endpoint tags, authentication conventions, pagination, timestamps, and error envelopes. The live API documentation was also used in section 4.3 for endpoint examples.
- **Reasoning:** The project has a backend, a web client, and a mobile client. A formal OpenAPI contract prevents endpoint behavior from being documented only in scattered implementation notes and gives all clients a shared source of truth for paths, request bodies, response schemas, security, and validation errors.

**Standard: RFC 3339 / ISO 8601 Date-Time Representation**

- **Evidence:** The backend rejects timezone-naive event and segment datetimes, stores event times as `TIMESTAMPTZ`, serializes datetimes with `.isoformat()`, and validates that event and segment ranges are ordered and non-overlapping. The web client builds ISO strings for event payloads, while the mobile client parses RFC 3339 / ISO 8601 strings and formats them in the device timezone.
- **Reasoning:** Event discovery, event lifecycle transitions, notifications, QR expiry, and itinerary segments all depend on comparing times consistently across backend, web, and mobile. Requiring timezone-aware timestamps avoids ambiguous local-time behavior.

**Standard: GeoJSON RFC 7946**

- **Evidence:** The backend defines `Point`, `Feature`, and `FeatureCollection` models with longitude-latitude coordinate order and exposes `GET /events/geojson` as an RFC 7946 `FeatureCollection`. The endpoint reuses the same discovery filters as `GET /events`, so map and list discovery remain consistent.
- **Reasoning:** Map discovery is a core feature. GeoJSON gives the API a standard spatial payload that is easy for web and mobile map clients to consume without inventing a custom map marker format.

**Standard: JSON-LD 1.1 and Schema.org**

- **Evidence:** The frontend builds Schema.org `Event` objects for event detail pages and `Person` plus `AggregateRating` objects for host profile pages, then renders them as `<script type="application/ld+json">`. Private event pages emit only a visibility-safe subset and avoid leaking protected location, image, description, or attendee details.
- **Reasoning:** Public events, places, hosts, and ratings are structured real-world entities. JSON-LD with Schema.org makes that public metadata machine-readable while preserving the application's existing privacy rules.

**Standard: WCAG / WAI-ARIA Accessibility Practices**

- **Evidence:** The web UI uses semantic landmarks and labels such as `aria-label`, `aria-labelledby`, `role="dialog"`, `role="status"`, `role="alert"`, `role="switch"`, `aria-checked`, `role="combobox"`, `role="listbox"`, and visible focus states. The mobile UI adds meaningful `contentDescription` and semantics for key controls such as notifications, map/list toggles, filters, QR screens, and scanner actions.
- **Reasoning:** The application contains stateful filters, maps, forms, dialogs, QR modals, and profile/review flows. Accessibility practices make these controls more usable with keyboard navigation, screen readers, and mobile assistive technologies. We do not claim formal WCAG certification, but the implementation follows the relevant interaction patterns.

**Standard: QR Code and Signed Token Check-In**

- **Evidence:** The backend issues compact HMAC-SHA256 signed check-in payloads that encode the event and attendee, the web client renders them with a QR canvas, the mobile attendee UI renders/share-saves QR codes with ZXing, and the mobile host UI scans QR codes with ML Kit's QR format scanner.
- **Reasoning:** QR codes provide a platform-neutral physical check-in mechanism: any attendee client can display a code, and the host client can validate the signed payload without relying on fragile manual attendee lookup. Signing the payload prevents users from editing the encoded event or attendee identifiers.

**Standard: JWT / Bearer Authentication**

- **Evidence:** The backend creates and validates HS256 JWT access tokens, extracts them through FastAPI's HTTP bearer dependency, and documents the `Authorization: Bearer <access_token>` convention in the OpenAPI description. Protected endpoints use this dependency to identify the current user, while selected discovery endpoints accept optional bearer tokens for enriched but still public-safe responses.
- **Reasoning:** JWT bearer authentication gives web and mobile clients a consistent way to authenticate API requests, keeps protected resources behind a standard HTTP authorization header, and integrates cleanly with OpenAPI security documentation.


### 4.6 Testing & Quality Assurance

#### Test Execution Reports

All report files are committed to the repository under [`reports/`](https://github.com/bounswe/bounswe2026group9/tree/main/reports).

- **Backend API** — 413 tests passed, 100% pass rate
  - HTML (pytest-cov): [reports/backend/htmlcov/index.html](https://github.com/bounswe/bounswe2026group9/blob/main/reports/backend/htmlcov/index.html)
  - XML (pytest-cov): [reports/backend/coverage.xml](https://github.com/bounswe/bounswe2026group9/blob/main/reports/backend/coverage.xml)

- **Web Application** — 159 tests passed (28 test files)
  - HTML (Vitest coverage): [reports/frontend/coverage/index.html](https://github.com/bounswe/bounswe2026group9/blob/main/reports/frontend/coverage/index.html)
  - XML (JUnit): [reports/frontend/test-results.xml](https://github.com/bounswe/bounswe2026group9/blob/main/reports/frontend/test-results.xml)

- **Mobile Application** — 80 tests passed, 0 failures, 100% pass rate
  - HTML (Gradle): [reports/mobile/tests/testDebugUnitTest/index.html](https://github.com/bounswe/bounswe2026group9/blob/main/reports/mobile/tests/testDebugUnitTest/index.html)
  - XML (JUnit): [reports/mobile/test-results/testDebugUnitTest/](https://github.com/bounswe/bounswe2026group9/tree/main/reports/mobile/test-results/testDebugUnitTest)

---

#### New Test Evidence

**Integration Tests** — new API and service interactions added in this milestone:

| Test file | What it covers |
|---|---|
| [test_checkin.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_checkin.py) | QR token generation on mark-as-going; host scan/check-in endpoint; duplicate check-in rejection |
| [test_recommendation_emitter.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_recommendation_emitter.py) | `event_recommended` notification fired on event publish; fan-out to matching attendee profiles |
| [test_invites.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_invites.py) | Private event invite token generation, use-count enforcement, expiry validation |
| [test_notifications.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_notifications.py) | Notification creation, list, mark-as-read, mark-all-as-read |
| [test_discovery.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_discovery.py) | Advanced filter combinations: multi-category, accessibility, distance sort, suggested bucket |

**End-to-End (E2E) Tests** — full multi-step user journey scenarios:

| Test file | Scenario |
|---|---|
| [test_private_access_flow.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/e2e/test_private_access_flow.py) | Register host + requester → create private event → publish → access request → host approval → notification → requester gains full access |
| [test_capacity_full_flow.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/e2e/test_capacity_full_flow.py) | Fill event capacity → verify third attendee is rejected → verify `is_full=true` surfaced in discovery |
| [test_itinerary_lifecycle.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/e2e/test_itinerary_lifecycle.py) | Create event with segments → publish → edit segments → verify update → mark ended → verify final state |
| [frontend/e2e/](https://github.com/bounswe/bounswe2026group9/tree/main/frontend/e2e) | 17 Playwright specs: auth smoke, register flow, event creation, discovery browse & filters, bookmark, going, comment, rate host, host profile, notifications, private event restriction, recommendation privacy, suggested filter, QR/capacity, event lifecycle |
| [mobile/maestro/](https://github.com/bounswe/bounswe2026group9/tree/main/mobile/maestro) | 8 Maestro YAML flows: login, register, discovery search & filter, event creation auth guard, list view + event detail, profile navigation, category filter & sort |

**UI/UX Tests** — mobile and web interface correctness:

| Test file | What it covers |
|---|---|
| [DiscoveryUiStateTest.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/test/java/com/bounswe/group9/mobile/ui/discovery/DiscoveryUiStateTest.kt) | Discovery filter state transitions and quick-filter toggling |
| [DiscoveryViewModelTest.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/test/java/com/bounswe/group9/mobile/ui/discovery/DiscoveryViewModelTest.kt) | ViewModel state flow under category selection, sort change, and API error |
| [NotificationViewModelTest.kt](https://github.com/bounswe/bounswe2026group9/blob/main/mobile/app/src/test/java/com/bounswe/group9/mobile/ui/notifications/NotificationViewModelTest.kt) | Notification list load, mark-as-read state update in UI |
| [discovery-filters.spec.ts](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/e2e/discovery-filters.spec.ts) | Web filter panel renders, toggles update URL params, results refresh |
| [tc-web-acc-06-suggested-filter.spec.ts](https://github.com/bounswe/bounswe2026group9/blob/main/frontend/e2e/tc-web-acc-06-suggested-filter.spec.ts) | "Suggested for You" filter renders and applies correctly on web |

---

#### Impact Analysis

**Coverage:** The new test suite covers all critical functionality added since the MVP: the similar events ranking algorithm ([test_similar_events_unit.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_similar_events_unit.py)), QR check-in token lifecycle ([test_checkin.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_checkin.py)), recommendation notification fan-out ([test_recommendation_emitter_unit.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_recommendation_emitter_unit.py)), itinerary segment validation ([test_segments_unit.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_segments_unit.py)), NFR hardening (rate-limiting, security headers, structured logging — [test_nfr_unit.py](https://github.com/bounswe/bounswe2026group9/blob/main/backend/tests/test_nfr_unit.py)), and the full private event access request flow end-to-end.

**Bug Detection:**

1. **Capacity enforcement not surfaced in discovery** — `test_capacity_full_flow.py` caught that after two attendees filled a 2-seat event, the `is_full` flag was not being set in the event record at the point of rejection, so the discovery list was still returning `is_full: false`. The test asserted the flag state in the `GET /events` response after the rejected third join attempt, forcing the fix to be applied atomically at the attendance service layer before the final release.

2. **Suggested events empty response for new users** — `test_suggested_fallback_unit.py` caught that when a user with no attendance history requested the `suggested=true` filter, the backend was returning an empty list instead of falling back to the general discovery set with `suggested_fallback: true`. This was a critical UX regression: new users landing on the Suggested tab would see a blank page. The test pinned the fallback contract and the fix was merged before the Final Milestone demo.

**Readiness:** The combined suite of 230+ backend unit tests, 3 multi-router backend E2E scenarios, 17 Playwright frontend E2E specs, 8 Maestro mobile flows, and 80 Android unit tests (100% pass rate, 2.0s wall time) all pass on the `main` branch. The Backend CI, Frontend CI, and Android CI GitHub Actions gates all show green on the release commit, confirming no regressions from MVP features and that all Final Milestone functionality is stable for the 1.0.0 official release.

---

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo
<a href="./Final-Milestone-Demo-Notes">Final Milestone Demo Notes</a>

#### Reflections
<a href="./Final-Milestone-Demo-Reflection">Final Milestone Demo Reflection</a>

---

## 5. Individual Contributions

---

### Can Emir Bora (Backend, Mobile, DevOps)

1. **Responsibilities:** Backend feature development, mobile feature development (Kotlin/Jetpack Compose), CI/CD maintenance, W3C/IETF standards compliance implementation (WCAG 2.1, Schema.org, OpenAPI 3.1, RFC 3339, GeoJSON), and final milestone coordination.

2. **Main Contributions:**
   - Implemented the similar events ranking algorithm on the backend (category overlap + same-host + proximity scoring) and the consuming mobile screen ([PR #294](https://github.com/bounswe/bounswe2026group9/pull/294))
   - Implemented QR token generation (mark-as-going) and host-side check-in endpoint ([PR #308](https://github.com/bounswe/bounswe2026group9/pull/308))
   - Implemented place autocomplete and address storage (Nominatim geocoding) for backend and mobile ([PR #295](https://github.com/bounswe/bounswe2026group9/pull/295))
   - Implemented advanced discovery filters (multi-select category, accessibility toggles, distance sort) on backend ([PR #264](https://github.com/bounswe/bounswe2026group9/pull/264)) and mobile ([PR #292](https://github.com/bounswe/bounswe2026group9/pull/292), [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327))
   - Implemented multi-location itinerary UI on mobile ([PR #293](https://github.com/bounswe/bounswe2026group9/pull/293))
   - Implemented clickable host profile navigation on mobile ([PR #263](https://github.com/bounswe/bounswe2026group9/pull/263))
   - Implemented text reviews display on host profile (mobile, [PR #310](https://github.com/bounswe/bounswe2026group9/pull/310))
   - Implemented GeoJSON-compatible event discovery endpoint ([PR #291](https://github.com/bounswe/bounswe2026group9/pull/291))
   - Applied JSON-LD / Schema.org structured data on web event and profile pages ([PR #287](https://github.com/bounswe/bounswe2026group9/pull/287))
   - Conducted WCAG 2.1 / WAI-ARIA accessibility audit and applied fixes on web ([PR #288](https://github.com/bounswe/bounswe2026group9/pull/288))
   - Formalized OpenAPI 3.1 contract ([PR #289](https://github.com/bounswe/bounswe2026group9/pull/289)) and enforced RFC 3339 / ISO 8601 datetime across backend and mobile ([PR #290](https://github.com/bounswe/bounswe2026group9/pull/290))
   - Authored Maestro E2E flows and k6 performance tests ([PR #329](https://github.com/bounswe/bounswe2026group9/pull/329))
   - Final repository preparation for milestone submission ([PR #328](https://github.com/bounswe/bounswe2026group9/pull/328))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #281](https://github.com/bounswe/bounswe2026group9/issues/281): Similar event suggestions — BACKEND: designed and implemented the similarity scoring algorithm (category overlap + same-host bonus + proximity weighting).
     - [Issue #232](https://github.com/bounswe/bounswe2026group9/issues/232): QR code for attendees — BACKEND: implemented QR token generation on mark-as-going and host-side scan/check-in with expiry validation.
     - [Issue #269](https://github.com/bounswe/bounswe2026group9/issues/269): Location search for event creation — BACKEND: integrated Nominatim geocoding API for place autocomplete and reverse-geocode address storage.
   - **Non-Code-Related:**
     - [Issue #314](https://github.com/bounswe/bounswe2026group9/issues/314): Create Final Milestone Demo Plan Wiki Page — authored the demo scenario plan covering bird walk creation and QR check-in flows.
     - [Issue #243](https://github.com/bounswe/bounswe2026group9/issues/243): Formalize JSON-LD / Schema.org — researched Schema.org Event type requirements and designed the implementation strategy for structured data.
     - [Issue #247](https://github.com/bounswe/bounswe2026group9/issues/247): WCAG 2.1 / WAI-ARIA audit — defined audit scope, enumerated compliance gaps, and coordinated remediation across web components.

4. **Pull Requests:**
   - [PR #261](https://github.com/bounswe/bounswe2026group9/pull/261): ci(deploy): sync ACA secrets from GitHub Secrets on each backend update
   - [PR #263](https://github.com/bounswe/bounswe2026group9/pull/263): feat(mobile): clickable profile buttons across all application
   - [PR #264](https://github.com/bounswe/bounswe2026group9/pull/264): feat(backend): advanced discovery filters (category, accessibility, date)
   - [PR #287](https://github.com/bounswe/bounswe2026group9/pull/287): feat(web): JSON-LD / Schema.org structured data on event + profile pages
   - [PR #288](https://github.com/bounswe/bounswe2026group9/pull/288): feat(web): WCAG 2.1 / WAI-ARIA accessibility audit fixes
   - [PR #289](https://github.com/bounswe/bounswe2026group9/pull/289): docs(api): formalize OpenAPI 3.1 contract
   - [PR #290](https://github.com/bounswe/bounswe2026group9/pull/290): fix: enforce RFC 3339 / ISO 8601 datetime across backend and mobile
   - [PR #291](https://github.com/bounswe/bounswe2026group9/pull/291): feat: implement GeoJSON endpoint and adopt in frontend map
   - [PR #292](https://github.com/bounswe/bounswe2026group9/pull/292): feat(mobile): advanced discovery filters
   - [PR #293](https://github.com/bounswe/bounswe2026group9/pull/293): feat(mobile): multi-location itinerary timeline
   - [PR #294](https://github.com/bounswe/bounswe2026group9/pull/294): feat: similar events under each event (backend + mobile)
   - [PR #295](https://github.com/bounswe/bounswe2026group9/pull/295): feat: location search from name (backend + mobile)
   - [PR #308](https://github.com/bounswe/bounswe2026group9/pull/308): feat(backend): QR check-in for events
   - [PR #310](https://github.com/bounswe/bounswe2026group9/pull/310): feat(mobile): text reviews on host profile
   - [PR #316](https://github.com/bounswe/bounswe2026group9/pull/316): fix: suggested events cluster expansion and map fix
   - [PR #326](https://github.com/bounswe/bounswe2026group9/pull/326): fix(mobile): cancel previous loadJob on every loadEvents call
   - [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327): feat(mobile): multi-select categories, sort options, reorder quick filters
   - [PR #328](https://github.com/bounswe/bounswe2026group9/pull/328): chore: prepare repository for final milestone submission
   - [PR #329](https://github.com/bounswe/bounswe2026group9/pull/329): chore: mobile E2E tests, Maestro flows, and k6 performance tests

5. **Conflict Resolution:** Coordinated with Faik İhsan Südüpak on the discovery router when both the advanced-filter PR (#264) and suggested-events PR (#301) touched overlapping query parameters; resolved by agreeing on parameter namespacing before both PRs were opened.

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone. Applied for: generating Kotlin/Jetpack Compose screen boilerplate (discovery filter screens, itinerary UI, similar events list), FastAPI endpoint stubs (QR check-in, similar events ranking, location search/geocoding), debugging async coroutine race conditions in the mobile discovery flow, drafting OpenAPI 3.1 YAML specification blocks, explaining GeoJSON specification requirements, and reviewing backend logic for correctness before PR submission.

7. **Individual Testing Efforts:**
   - Maestro E2E flows for mobile login, event creation, and discovery (included in [PR #329](https://github.com/bounswe/bounswe2026group9/pull/329))
   - k6 performance load tests for backend discovery and event detail endpoints (included in [PR #329](https://github.com/bounswe/bounswe2026group9/pull/329))
   - Backend integration tests for the QR check-in flow (included in [PR #308](https://github.com/bounswe/bounswe2026group9/pull/308))

8. **Additional Information:** Reviewed 15 pull requests from Faik İhsan Südüpak and 4 from Muhittin Köybaşı during this milestone.

---

### Battal Hazar (Mobile)

1. **Responsibilities:** Mobile discovery filter implementation (Kotlin/Jetpack Compose) — filter bottom sheet UI, debounced search bar, ViewModel state management, API integration, result rendering, UX transitions, and performance/stability of the discovery flow.

2. **Main Contributions:**
   - Implemented the debounced search bar for the mobile discovery screen ([Issue #244](https://github.com/bounswe/bounswe2026group9/issues/244))
   - Implemented the filter bottom sheet with quick filters and toggles ([Issue #246](https://github.com/bounswe/bounswe2026group9/issues/246))
   - Implemented ViewModel-based state management for discovery filters ([Issue #248](https://github.com/bounswe/bounswe2026group9/issues/248))
   - Integrated discovery filters with the backend API and handled dynamic result updates ([Issue #250](https://github.com/bounswe/bounswe2026group9/issues/250))
   - Implemented skeleton loading and empty states and ran manual end-to-end testing of the discovery flow ([Issue #252](https://github.com/bounswe/bounswe2026group9/issues/252))
   - Implemented result rendering and paginated update logic ([Issue #255](https://github.com/bounswe/bounswe2026group9/issues/255))
   - Improved UX transitions and user feedback animations ([Issue #257](https://github.com/bounswe/bounswe2026group9/issues/257))
   - Ensured performance and stability of the discovery flow under concurrent filter changes ([Issue #258](https://github.com/bounswe/bounswe2026group9/issues/258))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #248](https://github.com/bounswe/bounswe2026group9/issues/248): [Mobile] Implement state management for discovery filters — designed the reactive ViewModel state flow for combined filter state.
     - [Issue #250](https://github.com/bounswe/bounswe2026group9/issues/250): [Mobile] Integrate discovery filters with API — connected filter state to the backend discovery endpoint with dynamic query parameter construction and debounced re-fetch.
     - [Issue #252](https://github.com/bounswe/bounswe2026group9/issues/252): [Mobile] Implement loading/empty states and test discovery flow — implemented skeleton loading and empty state screens and ran manual E2E verification of filter combinations.
   - **Non-Code-Related:** No non-code issues assigned during this milestone.

4. **Pull Requests:** No pull requests merged under the Final Milestone. The eight discovery filter sub-tasks ([#244](https://github.com/bounswe/bounswe2026group9/issues/244), [#246](https://github.com/bounswe/bounswe2026group9/issues/246), [#248](https://github.com/bounswe/bounswe2026group9/issues/248), [#250](https://github.com/bounswe/bounswe2026group9/issues/250), [#252](https://github.com/bounswe/bounswe2026group9/issues/252), [#255](https://github.com/bounswe/bounswe2026group9/issues/255), [#257](https://github.com/bounswe/bounswe2026group9/issues/257), [#258](https://github.com/bounswe/bounswe2026group9/issues/258)) were closed; the consolidated implementation was merged by the mobile lead as part of [PR #292](https://github.com/bounswe/bounswe2026group9/pull/292) and [PR #327](https://github.com/bounswe/bounswe2026group9/pull/327).

5. **Conflict Resolution:** N/A

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Used for generating Jetpack Compose ViewModel + StateFlow boilerplate for the filter state, debugging filter state synchronization edge cases where concurrent filter changes produced inconsistent UI state, and understanding Kotlin coroutine lifecycle in the discovery flow.

7. **Individual Testing Efforts:** Manual testing of the mobile discovery filter flow across different filter combinations and edge cases (empty result set, combined accessibility + category + distance sort filters).

8. **Additional Information:** N/A

---

### Mustafa Koyuncu (Mobile)

1. **Responsibilities:** Mobile development (Kotlin/Jetpack Compose) — co-responsible for user reporting flow and error handling on the mobile application.

2. **Main Contributions:**
   - Co-assigned to [Issue #161](https://github.com/bounswe/bounswe2026group9/issues/161): User Reporting Flow & Error Handling on mobile — contributed to implementing error handling screens and fallback states for network and validation errors in the mobile application.

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #161](https://github.com/bounswe/bounswe2026group9/issues/161): User Reporting Flow & Error Handling on mobile — co-implemented error handling UI and edge-case recovery screens for network failures and validation errors.
   - **Non-Code-Related:** No non-code issues assigned during this milestone.

4. **Pull Requests:** No pull requests merged under the Final Milestone.

5. **Conflict Resolution:** N/A

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Used for generating Kotlin/Jetpack Compose error state screen boilerplate, understanding best practices for error handling in Compose navigation flows, and reviewing edge-case error recovery patterns for network timeouts and validation failures.
   - **GitHub Copilot (GitHub/OpenAI):** Used for inline autocomplete during Kotlin development.

7. **Individual Testing Efforts:** Manual testing of mobile error handling and edge-case recovery flows.

8. **Additional Information:** N/A

---

### Muhittin Köybaşı (Frontend — Web)

1. **Responsibilities:** Web frontend development (Next.js/React) — host reviews UI, multi-location itinerary viewer, going events profile section, Playwright end-to-end acceptance tests, W3C standards research, and acceptance testing strategy documentation.

2. **Main Contributions:**
   - Implemented the host profile Reviews tab displaying free-text ratings with attendance-verified badge ([PR #313](https://github.com/bounswe/bounswe2026group9/pull/313), issue [#236](https://github.com/bounswe/bounswe2026group9/issues/236))
   - Implemented the multi-location route mapper and itinerary timeline on the web event creation and detail pages ([PR #324](https://github.com/bounswe/bounswe2026group9/pull/324), issue [#157](https://github.com/bounswe/bounswe2026group9/issues/157))
   - Implemented going events and attended events sections on the user profile page ([PR #325](https://github.com/bounswe/bounswe2026group9/pull/325), issue [#317](https://github.com/bounswe/bounswe2026group9/issues/317))
   - Implemented Playwright end-to-end acceptance tests for the web application ([PR #332](https://github.com/bounswe/bounswe2026group9/pull/332), issue [#330](https://github.com/bounswe/bounswe2026group9/issues/330))
   - Researched and recommended the W3C/IETF standards adopted for this milestone ([Issue #239](https://github.com/bounswe/bounswe2026group9/issues/239))
   - Authored the acceptance testing strategy document defining Playwright scope and coverage criteria ([Issue #266](https://github.com/bounswe/bounswe2026group9/issues/266))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #157](https://github.com/bounswe/bounswe2026group9/issues/157): Multi-Location Route Mapper UI & Itinerary Timeline — WEB: built the interactive multi-stop route visualisation and ordered itinerary timeline components.
     - [Issue #317](https://github.com/bounswe/bounswe2026group9/issues/317): Show User's going/attended events on profile — WEB: implemented the profile tabs surfacing upcoming and past event participations.
     - [Issue #236](https://github.com/bounswe/bounswe2026group9/issues/236): Detailed review/text section — WEB: added the Reviews tab to host profiles showing score, reviewer name, review text, and attendance-gated badge.
   - **Non-Code-Related:**
     - [Issue #239](https://github.com/bounswe/bounswe2026group9/issues/239): Explore reliable standards — evaluated WCAG 2.1, Schema.org, OpenAPI 3.1, and RFC 3339 candidates and produced the shortlist the team adopted.
     - [Issue #266](https://github.com/bounswe/bounswe2026group9/issues/266): Create Acceptance Testing Strategy — wrote the strategy document defining scope, tooling (Playwright), and coverage acceptance criteria.

4. **Pull Requests:**
   - [PR #313](https://github.com/bounswe/bounswe2026group9/pull/313): feat(web): host profile review text section + Reviews tab
   - [PR #324](https://github.com/bounswe/bounswe2026group9/pull/324): feat(web): multi-location itinerary viewer and route mapper
   - [PR #325](https://github.com/bounswe/bounswe2026group9/pull/325): feat(web): going events and attended events on user profile
   - [PR #332](https://github.com/bounswe/bounswe2026group9/pull/332): feat(web): Playwright end-to-end acceptance tests

5. **Conflict Resolution:** N/A

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone. Applied for: scaffolding Next.js/React components (Reviews tab, itinerary timeline, profile going-events section), debugging TypeScript type errors in the multi-location mapper, understanding the Playwright test API for acceptance test authoring, and generating the initial draft of the standards research document for the WCAG/Schema.org evaluation.
   - **ChatGPT (OpenAI):** Used as a secondary tool for brainstorming UI/UX layout ideas for the multi-location route display and the profile tabs.

7. **Individual Testing Efforts:**
   - Playwright end-to-end acceptance tests for web ([PR #332](https://github.com/bounswe/bounswe2026group9/pull/332)) — covers login, event creation, discovery, mark-as-going, and profile flows.

8. **Additional Information:** Reviewed all 10 PRs from İbrahim Fırat Yoğurtçu during this milestone.

---

### Faik İhsan Südüpak (Backend, Mobile, DevOps)

1. **Responsibilities:** Backend feature development, mobile feature development (Kotlin/Jetpack Compose), DevOps and CI/CD infrastructure, test suite architecture, and NFR hardening (security headers, rate limiting, structured logging).

2. **Main Contributions:**
   - Migrated the CD pipeline from AWS EC2 to Azure Container Apps ([PR #245](https://github.com/bounswe/bounswe2026group9/pull/245), issue [#225](https://github.com/bounswe/bounswe2026group9/issues/225))
   - Added parallel deploy jobs with path-based change detection ([PR #259](https://github.com/bounswe/bounswe2026group9/pull/259))
   - Fixed refresh-token cookie domain for cross-subdomain authentication ([PR #262](https://github.com/bounswe/bounswe2026group9/pull/262))
   - Implemented itinerary segments with lifecycle gap support on the backend ([PR #265](https://github.com/bounswe/bounswe2026group9/pull/265), issue [#149](https://github.com/bounswe/bounswe2026group9/issues/149))
   - Implemented free-text reviews on host ratings backend (attendance-gated eligibility) ([PR #268](https://github.com/bounswe/bounswe2026group9/pull/268), issue [#235](https://github.com/bounswe/bounswe2026group9/issues/235))
   - Implemented event_recommended push notifications triggered on event publish ([PR #298](https://github.com/bounswe/bounswe2026group9/pull/298), issue [#278](https://github.com/bounswe/bounswe2026group9/issues/278))
   - Implemented suggested filter discovery backend (attendance-history scoring) ([PR #301](https://github.com/bounswe/bounswe2026group9/pull/301), issue [#284](https://github.com/bounswe/bounswe2026group9/issues/284))
   - Implemented QR check-in on mobile ([PR #302](https://github.com/bounswe/bounswe2026group9/pull/302), issue [#234](https://github.com/bounswe/bounswe2026group9/issues/234))
   - Implemented event_recommended notification rendering on mobile ([PR #303](https://github.com/bounswe/bounswe2026group9/pull/303), issue [#280](https://github.com/bounswe/bounswe2026group9/issues/280))
   - Implemented "Suggested for You" filter on mobile discovery ([PR #304](https://github.com/bounswe/bounswe2026group9/pull/304), issue [#286](https://github.com/bounswe/bounswe2026group9/issues/286))
   - Set up mobile automated testing and GitHub Actions CI pipeline ([PR #305](https://github.com/bounswe/bounswe2026group9/pull/305), issue [#227](https://github.com/bounswe/bounswe2026group9/issues/227))
   - Pointed backend CI at a dedicated test Supabase project for isolated test runs ([PR #306](https://github.com/bounswe/bounswe2026group9/pull/306))
   - Improved backend test coverage with repository DI pattern and unit-first test conversion ([PR #312](https://github.com/bounswe/bounswe2026group9/pull/312))
   - NFR hardening: structured logging, performance optimizations, security headers, input sanitisation ([PR #323](https://github.com/bounswe/bounswe2026group9/pull/323))
   - Cleaned up broken hermetic and mutation CI workflows ([PR #315](https://github.com/bounswe/bounswe2026group9/pull/315))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #278](https://github.com/bounswe/bounswe2026group9/issues/278): Notification-based event recommendations — BACKEND: implemented the background job that fires `event_recommended` notifications to users whose attendance history overlaps with a newly published event.
     - [Issue #284](https://github.com/bounswe/bounswe2026group9/issues/284): Suggested filter on Discovery — BACKEND: implemented the runtime scoring query that ranks events by attendance history overlap and exposes them as a "suggested" discovery bucket.
     - [Issue #235](https://github.com/bounswe/bounswe2026group9/issues/235): Detailed review/text section — BACKEND: extended the host rating model with `reviewText`, added attendance-gated eligibility enforcement, and updated the rating API endpoints.
   - **Non-Code-Related:**
     - [Issue #225](https://github.com/bounswe/bounswe2026group9/issues/225): Migrate from AWS to Azure — evaluated hosting alternatives, drove the Azure Container Apps decision, and coordinated the DNS cutover and environment variable migration.
     - [Issue #227](https://github.com/bounswe/bounswe2026group9/issues/227): Automated testing & CI for mobile — designed the mobile CI pipeline strategy (GitHub Actions + dedicated test Supabase project) and documented the coverage plan.

4. **Pull Requests:**
   - [PR #245](https://github.com/bounswe/bounswe2026group9/pull/245): Migrate CD pipeline from AWS EC2 to Azure Container Apps
   - [PR #259](https://github.com/bounswe/bounswe2026group9/pull/259): Pipeline: parallel deploy jobs with path-based change detection
   - [PR #262](https://github.com/bounswe/bounswe2026group9/pull/262): Fix: set refresh-token cookie on parent domain
   - [PR #265](https://github.com/bounswe/bounswe2026group9/pull/265): feat(backend): itinerary segments + lifecycle gaps
   - [PR #268](https://github.com/bounswe/bounswe2026group9/pull/268): feat(backend): free-text reviews on host ratings
   - [PR #298](https://github.com/bounswe/bounswe2026group9/pull/298): Backend: event_recommended notifications on publish
   - [PR #301](https://github.com/bounswe/bounswe2026group9/pull/301): feat: suggested-filter-discovery-backend
   - [PR #302](https://github.com/bounswe/bounswe2026group9/pull/302): feat(mobile): QR check-in for events
   - [PR #303](https://github.com/bounswe/bounswe2026group9/pull/303): feat(mobile): render event_recommended notifications
   - [PR #304](https://github.com/bounswe/bounswe2026group9/pull/304): feat(mobile): "Suggested for You" filter on Discovery
   - [PR #305](https://github.com/bounswe/bounswe2026group9/pull/305): test(mobile): testing & CI for mobile
   - [PR #306](https://github.com/bounswe/bounswe2026group9/pull/306): chore(ci): point backend CI at dedicated test Supabase project
   - [PR #312](https://github.com/bounswe/bounswe2026group9/pull/312): test(backend): coverage + repository DI + unit-first conversion
   - [PR #315](https://github.com/bounswe/bounswe2026group9/pull/315): chore(ci): drop broken opt-in hermetic + mutation workflows
   - [PR #323](https://github.com/bounswe/bounswe2026group9/pull/323): feat(backend): NFR hardening — logging, perf, security, verification

5. **Conflict Resolution:** Coordinated with Can Emir Bora on the discovery endpoint when the advanced-filter PR (#264) and the suggested-events PR (#301) both touched overlapping query parameters; resolved by agreeing on parameter namespacing before merging.

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone. Applied for: generating and debugging GitHub Actions YAML workflows (parallel deploy jobs, path-based change detection, test Supabase CI configuration), troubleshooting Azure Container Apps environment variable configuration during the AWS→Azure migration, drafting pytest fixture factories for the repository DI pattern, explaining NFR hardening approaches (security headers, rate limiting, structured logging), and reviewing mobile Kotlin code for recommended notification handling.
   - **ChatGPT (OpenAI):** Used as a secondary tool for researching Azure Container Apps pricing tiers and cross-region deployment options during the migration evaluation phase.

7. **Individual Testing Efforts:**
   - Backend unit and integration test suite (repository DI pattern enabling isolated tests, [PR #312](https://github.com/bounswe/bounswe2026group9/pull/312))
   - Mobile automated tests and CI pipeline running against test Supabase ([PR #305](https://github.com/bounswe/bounswe2026group9/pull/305))

8. **Additional Information:** Reviewed 15 pull requests from Can Emir Bora during this milestone, covering all backend and mobile feature PRs.

---

### İbrahim Fırat Yoğurtçu (Frontend — Web)

1. **Responsibilities:** Web frontend development (Next.js/React) — new UI feature implementation, Playwright automated test suite, and wiki documentation (project retrospective, customer meeting notes, data strategy).

2. **Main Contributions:**
   - Implemented clickable host profile navigation across all event and discovery pages ([PR #296](https://github.com/bounswe/bounswe2026group9/pull/296), issue [#240](https://github.com/bounswe/bounswe2026group9/issues/240))
   - Implemented host profile Reviews tab with free-text reviews ([PR #297](https://github.com/bounswe/bounswe2026group9/pull/297), issue [#236](https://github.com/bounswe/bounswe2026group9/issues/236))
   - Implemented advanced discovery filters & dynamic filter UI on web ([PR #299](https://github.com/bounswe/bounswe2026group9/pull/299), issue [#156](https://github.com/bounswe/bounswe2026group9/issues/156))
   - Built the web automated test suite and GitHub Actions CI workflow ([PR #300](https://github.com/bounswe/bounswe2026group9/pull/300), issue [#228](https://github.com/bounswe/bounswe2026group9/issues/228))
   - Implemented "Suggested for You" filter on web discovery ([PR #307](https://github.com/bounswe/bounswe2026group9/pull/307), issue [#285](https://github.com/bounswe/bounswe2026group9/issues/285))
   - Implemented multi-location route mapper and itinerary timeline on web ([PR #309](https://github.com/bounswe/bounswe2026group9/pull/309), issue [#157](https://github.com/bounswe/bounswe2026group9/issues/157))
   - Implemented similar events section on web event detail page ([PR #319](https://github.com/bounswe/bounswe2026group9/pull/319), issue [#282](https://github.com/bounswe/bounswe2026group9/issues/282))
   - Implemented event_recommended notification rendering on web ([PR #320](https://github.com/bounswe/bounswe2026group9/pull/320), issue [#279](https://github.com/bounswe/bounswe2026group9/issues/279))
   - Implemented place autocomplete, reverse-geocode, and address display on web ([PR #321](https://github.com/bounswe/bounswe2026group9/pull/321), issues [#270](https://github.com/bounswe/bounswe2026group9/issues/270) / [#273](https://github.com/bounswe/bounswe2026group9/issues/273))
   - Implemented QR check-in display and host attendee roster on web ([PR #322](https://github.com/bounswe/bounswe2026group9/pull/322), issue [#233](https://github.com/bounswe/bounswe2026group9/issues/233))
   - Wrote the Project Retrospective wiki page ([Issue #253](https://github.com/bounswe/bounswe2026group9/issues/253))
   - Documented Customer Meeting 2 on the wiki ([Issue #260](https://github.com/bounswe/bounswe2026group9/issues/260))
   - Authored the Data Strategy wiki page ([Issue #267](https://github.com/bounswe/bounswe2026group9/issues/267))

3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #156](https://github.com/bounswe/bounswe2026group9/issues/156): Advanced Discovery UI & Dynamic Filtering — WEB: built the full filter panel (multi-select categories, accessibility toggles, date range, distance sort) wired to the backend discovery query API.
     - [Issue #282](https://github.com/bounswe/bounswe2026group9/issues/282): Similar event suggestions — WEB: implemented the similar events horizontal scroll section on the event detail page, consuming the ranked list from the backend.
     - [Issue #228](https://github.com/bounswe/bounswe2026group9/issues/228): Automated testing & CI for web — built the Playwright test suite from scratch and integrated it into GitHub Actions CI, covering authentication, event creation, discovery, and profile flows.
   - **Non-Code-Related:**
     - [Issue #253](https://github.com/bounswe/bounswe2026group9/issues/253): Project Retrospective Wiki Page — wrote the retrospective covering technical decisions, process changes, and lessons learned during the final milestone.
     - [Issue #260](https://github.com/bounswe/bounswe2026group9/issues/260): Document Customer Meeting 2 — transcribed and formatted the second customer meeting notes on the wiki.
     - [Issue #267](https://github.com/bounswe/bounswe2026group9/issues/267): Data Strategy Wiki Page — authored the document describing database schema decisions and data access patterns.

4. **Pull Requests:**
   - [PR #296](https://github.com/bounswe/bounswe2026group9/pull/296): feat(web): clickable profile buttons across event pages
   - [PR #297](https://github.com/bounswe/bounswe2026group9/pull/297): feat(web): host profile review text section + Reviews tab
   - [PR #299](https://github.com/bounswe/bounswe2026group9/pull/299): feat(web): advanced discovery filters & dynamic UI
   - [PR #300](https://github.com/bounswe/bounswe2026group9/pull/300): test(web): automated test suite + frontend CI workflow
   - [PR #307](https://github.com/bounswe/bounswe2026group9/pull/307): feat(web): "Suggested for You" filter on Discovery
   - [PR #309](https://github.com/bounswe/bounswe2026group9/pull/309): feat(web): multi-location route mapper + itinerary timeline
   - [PR #319](https://github.com/bounswe/bounswe2026group9/pull/319): feat(web): similar events section on event detail
   - [PR #320](https://github.com/bounswe/bounswe2026group9/pull/320): feat(web): render event_recommended notifications
   - [PR #321](https://github.com/bounswe/bounswe2026group9/pull/321): feat(web): place autocomplete + reverse-geocode + address display
   - [PR #322](https://github.com/bounswe/bounswe2026group9/pull/322): feat(web): QR check-in display + host attendee roster

5. **Conflict Resolution:** All web PRs were reviewed and merged cleanly by Muhittin Köybaşı with no merge conflicts requiring manual resolution.

6. **AI Transparency & Documentation:**
   - **Approach:** AI tools were used strictly as assistive aids — not as primary decision-makers. All AI-generated output (code, documentation, configuration) was reviewed, understood, and validated by the team member before being used. Human judgement remained in control throughout.
   - **Prompt Logs:** No structured prompt log was maintained during the project.
   - **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone. Applied for: scaffolding Next.js/React components (advanced filter panel, similar events section, notification renderer, place autocomplete UI), generating Playwright test scripts for authentication and discovery flows, debugging TypeScript integration issues with the Nominatim geocoding API response shape, drafting wiki pages (retrospective, customer meeting notes, data strategy), and explaining Playwright selector best practices for robust test assertions.
   - **ChatGPT (OpenAI):** Used as a secondary tool for brainstorming wiki page structure and reviewing documentation drafts before publishing.

7. **Individual Testing Efforts:**
   - Playwright automated web test suite ([PR #300](https://github.com/bounswe/bounswe2026group9/pull/300)) — covers authentication, event creation, discovery, mark-as-going, and profile flows.
   - Manual testing of all 10 web feature PRs prior to requesting review.

8. **Additional Information:** N/A

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** https://thesocialeventmapper.social
- **README Instructions:** [README.md](https://github.com/bounswe/bounswe2026group9/blob/main/README.md)
- **Docker Setup:** [docker-compose.yml](https://github.com/bounswe/bounswe2026group9/blob/main/docker-compose.yml)
- **Mobile APK:** [app-debug.apk](https://github.com/bounswe/bounswe2026group9/releases/tag/final-milestone)

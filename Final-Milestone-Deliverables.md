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
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |

### 4.2 Status of Requirements

- **Completed:** [List Requirement IDs]
- **In Progress:** [List Requirement IDs]
- **Not Started:** [List Requirement IDs]

### 4.3 API Endpoints

#### API Documentation

- [Link to your live API documentation]

#### Sample Usage Scenarios

**Scenario 1: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

---

**Scenario 2: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

---

**Scenario 3: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

---

**Scenario 4: [Name of Scenario]**

- **Endpoint:** `[METHOD] /api/path`

- **Scenario Description:** [Description]

- **The Request:**

```bash
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }'
```

- **The Response:**

```json
{
  "field": "value"
}
```

---

### 4.4 User Interface / User Experience

#### Artifacts

- **Link to Frontend Code:** [Link]
- **Screenshots:**
  - [Link] & [Description]
  - [Link] & [Description]

---

### 4.5 Utilized Standards

#### Compliance Summary

-

#### Deep Dive

**Standard:**

- **Evidence:**
- **Reasoning:**

---

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

- **Backend API:** [Link to HTML Report] | [Link to XML]
- **Web App:** [Link to HTML Report] | [Link to XML]
- **Mobile App:** [Link to HTML Report] | [Link to XML]

#### New Test Evidence

- **Integration Tests:** [Link to source code]
- **End-to-end (E2E) Tests:** [Link to source code]
- **UI/UX Tests:** [Link to source code]

#### Impact Analysis

- **Coverage:**
- **Bug Detection:**
  1.
  2.
- **Readiness:**

---

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo

[link to wiki page containing notes]

#### Reflections

[link to wiki page containing reflections]

---

## 5. Individual Contributions

### [Member Name] ([Subgroup])

1. **Responsibilities:**
2. **Main Contributions:**
3. **Significant Issues (Top 3 per category):**
   - **Code-Related:**
     - [Issue #ID]: [Brief explanation]
     - [Issue #ID]: [Brief explanation]
   - **Non-Code-Related:**
     - [Issue #ID]: [Brief explanation]
4. **Pull Requests:**
   - [PR #ID]: [Description] - [Conflict Resolution if applicable]
5. **AI Transparency & Documentation:**
   1. Tool summary:
      1. [Tool 1]: [Explanation]
      2. ...
      3. [Tool n]: [Explanation]
   2. **Prompts:** [Link to prompts (stored in GitHub Wiki of your repository)]
6. **Individual Testing Efforts:**
   1. [Test 1 Name, Commit #ID]: [Brief explanation]
   2. [Test 2 Name, Commit #ID]: [Brief explanation]
   3. ...
   4. [Test n Name, Commit #ID]: [Brief explanation]
7. **Additional Information:**

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** https://thesocialeventmapper.social
- **README Instructions:** [README.md](https://github.com/bounswe/bounswe2026group9/blob/main/README.md)
- **Docker Setup:** [docker-compose.yml](https://github.com/bounswe/bounswe2026group9/blob/main/docker-compose.yml)
- **Mobile APK:** [app-debug.apk](https://github.com/bounswe/bounswe2026group9/releases/tag/final-milestone)

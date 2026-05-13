# Final Milestone Demo Plan

## 1. Demo Structure and User Scenarios

### Demo Overview
This demo presents two self-contained event journeys, each running on one web and one mobile client simultaneously. The first scenario follows a host creating a bird observation walk on the web while an attendee discovers it on mobile — finding it through the Suggested for You filter, stumbling upon a different event first, deciding against it after reading poor reviews, and landing on the host's event through the Similar events section. The second scenario follows an attendee who discovers a private night beach party through the distance filter on the web application, requests access, and checks in at the venue with a QR code that the host scans from a physical Android phone.

### Users in the Demo

**Mehmet Kaya** is the host in the first scenario and uses the **web application**. He creates the bird observation walk, which includes a two-stop itinerary, and demonstrates the redesigned web discovery sidebar.

**Emir Demir** is the attendee in the first scenario and uses the **mobile application**. He discovers events through the Suggested for You filter, opens a pre-existing event whose host reviews do not impress him, finds the bird observation walk through the Similar events section, reads Mehmet's reviews, and joins.

**Ali Yılmaz** is the attendee in the second scenario and uses the **mobile emulator**. He finds the beach party through the distance filter, sends an access request, and displays his QR code on mobile at the venue.

**Can Öztürk** is the host in the second scenario and uses a **physical Android phone**. He receives and approves Ali's access request on the phone, then scans Ali's QR code from the mobile emulator screen at the venue.

---

### User Scenario 1 — Web Event Creation and Mobile Personalised Discovery

Mehmet starts already authenticated on the web application. He navigates to the discovery page and briefly shows the redesigned filter sidebar before moving to event creation. He opens the create-event page, fills in the details for the bird observation walk — title, description, meeting point, required equipment — and publishes the event. The event has a two-stop itinerary: a short gathering window at the metro station followed by the main walk at Belgrad Forest.

Emir starts already authenticated on the mobile application. He opens discovery and the **Suggested for You** filter is active, narrowing the list to events matching the categories he has attended before. He opens a pre-existing bird observation event from the list and taps the host's name to open the **host profile**. He reads through the **reviews list** and is not convinced. He navigates back to the event detail page and scrolls to the bottom where the **Similar events** section appears. Mehmet's newly created bird observation walk is listed there. He taps it and opens the event detail — the **itinerary timeline** is visible, showing both stops with their times. He taps Mehmet's name, the **host profile** opens, he reads the reviews and is satisfied. He navigates back and taps Going.

---

### User Scenario 2 — Private Event, Access Request, and QR Check-In

Can has already created a private night beach party before the demo begins.

Ali opens mobile discovery and switches the sort order to **Distance**, which resolves against his **saved default area** without prompting for live geolocation. Can's private beach party appears among the closest results. He opens it — since the event is private he can only see a limited preview. He sends an access request. Can receives the notification on his **physical Android phone**, opens Ali's profile first and checks his ratings — all five stars — and then approves the request. Ali receives an acceptance notification on mobile.

At the venue, Ali opens his **attendee QR view** on the mobile emulator. Can points his phone camera at Ali's QR code on the screen. The scan succeeds — Ali's row in the attendee list flips to "Checked in" with a timestamp and the counter increments.

---

## 2. Script

**0:00 – 0:20 — Introduction**
*(Mehmet / Web)*
Start the demo already authenticated as Mehmet on the web application and as Emir on the mobile application. Briefly introduce the two-scenario structure: the first focuses on event creation and personalised discovery, the second on private events and QR check-in.

---

**0:20 – 1:00 — Web: Discovery Sidebar**
*(Mehmet / Web)*
Navigate to the web discovery page. Walk through the redesigned **filter sidebar**: Quick Filters (Today / Weekend / This Week / Upcoming), Sort options (Start time / Distance / Category), Accessibility checkboxes, My Events section for authenticated users. Apply the Weekend quick filter and one accessibility checkbox. Point out that the URL updates to reflect every filter — searches are shareable.

---

**1:00 – 1:50 — Web: Event Creation**
*(Mehmet / Web)*
Open the create-event page. Fill in the title ("Bird Observation Walk — Belgrad Forest"), description, meeting point ("M6 Boğaziçi Metro"), and required equipment ("Binoculars, field notebook"). Add the two itinerary stops: type "Boğaziçi" in the location search, tap the university result, then pin the metro stop on the map for the first stop (16.06.2026 08:30–08:45, "Meeting in front of the M6 Boğaziçi Metro"); then type "Belgrad" for the second stop (16.06.2026 11:00–14:00, "Main event"). Publish the event.

---

**1:50 – 3:20 — Mobile: Suggested for You → Pre-Existing Event → Bad Reviews → Similar Events → Mehmet's Event → Good Reviews → Join**
*(Emir / Mobile)*
Open mobile discovery. The **Suggested for You** filter is active — explain that it narrows results based on past attended event categories. Open a pre-existing bird observation event (Morning Birdwatching at Emirgan Grove) from the list. Tap the host's name — the **host profile** opens with the **reviews list**. The reviews are not convincing; navigate back. Scroll to the bottom of the event detail page — the **Similar events** section appears. Mehmet's bird observation walk is listed there. Tap it. The event detail page opens — scroll to show the **itinerary timeline** with the forest entrance stop and arrival time. Tap Mehmet's name — his **host profile** opens with reviews. The reviews look good. Navigate back and tap Going.

---

**3:20 – 3:50 — Transition**
*(Mehmet)*
Brief handoff to the second scenario. Switch to Ali on the mobile emulator and Can on his physical Android phone.

---

**3:50 – 4:30 — Mobile: Distance Filter → Private Event → Access Request**
*(Ali / Mobile)*
Open mobile discovery. Switch sort to **Distance** — note that it resolves from the **saved default area** in the user's profile without asking for live location. Find Can's private beach party in the nearby results. Open it — only limited information is visible since it is private. Tap Request Access.

---

**4:30 – 5:00 — Phone: Check Ali's Profile → Approve Request / Mobile: Acceptance Notification**
*(Can / Phone → Ali / Mobile)*
Can receives the access request notification on his **physical Android phone**. Before approving, he taps Ali's name to open his **profile** — Ali has five-star ratings across the board. Satisfied, Can navigates back and approves the request with one tap. Switch to Ali on the mobile emulator — the acceptance notification has arrived. He opens the event and now sees the full event details.

---

**5:00 – 6:00 — QR Check-In at the Venue**
*(Ali / Mobile + Can / Phone)*
Ali opens the **attendee QR view** on the mobile emulator. Can points his phone camera at Ali's QR code on the screen. The scan succeeds — Ali's row in the attendee list flips to "Checked in" with a timestamp and the counter increments. Note: the token is signed per (event, attendee) pair and cannot be reused.

---

**6:00 – 6:20 — Closing**
*(Mehmet)*
Summarise that the demo covered the redesigned web discovery sidebar, single-stop event itinerary, Suggested for You and Similar events on mobile, clickable host profiles and reviews, private event access flow, and QR check-in. Open for questions.

---

## 3. Demo Data Strategy

### User Accounts

Five accounts are prepared in the database:

| Name | Username | Role in demo |
|---|---|---|
| Mehmet Kaya | mehmet_kaya | Host, scenario 1, web |
| Emir Demir | emir_demir | Attendee, scenario 1, mobile |
| Ali Yılmaz | ali_yilmaz | Attendee, scenario 2, web |
| Can Öztürk | can_ozturk | Host, scenario 2, physical phone |
| Kemal Aydın | kemal_aydin | Pre-existing bad-review host |

All five accounts are logged in before the demo starts. Mehmet and Can have host profiles with existing review history. Emir and Ali have attendee profiles with enough history and location data to make discovery, distance sorting, and recommendations meaningful.

### Events in the Database

| Event | Host | Status | Purpose |
|---|---|---|---|
| Bird Observation Walk — Belgrad Forest | Mehmet Kaya | Created live during demo | Scenario 1 target event |
| Morning Birdwatching at Emirgan Grove | Kemal Aydın | Active, ~14 June 2026 | Pre-existing event Emir opens and rejects |
| Emirgan Grove Nature Walk | Mehmet Kaya | Active, ~15 June 2026 | Fills Similar events section |
| Polonezkoy Nature Walk | Mehmet Kaya | Ended | Emir's past attendance, seeds Suggested for You |
| Kilyos Private Beach Night | Can Öztürk | Active, ~14 June 2026 | Scenario 2 private event |

### Scenario 1 Pre-Populated State

Emir has past attendance history on **Polonezkoy Nature Walk** (Outdoor, ended). This is enough for the **Suggested for You** filter to return Outdoor and related events. The filter returns Morning Birdwatching at Emirgan Grove before Mehmet's event is published, giving Emir something to open first.

Kemal Aydın's host profile contains three written reviews with mixed or negative language (all in English, reviewer names are realistic — e.g., alex_morgan, sarah_chen, james_oliver). The reviews make Emir's decision to keep browsing believable.

The **Similar events** section for Morning Birdwatching at Emirgan Grove includes Mehmet's Bird Observation Walk — Belgrad Forest (exact category match + Istanbul proximity → score ≥ 4) and Emirgan Grove Nature Walk as a second result.

Mehmet's host profile already contains several positive written reviews with English text before the demo begins. These should look clearly better than Kemal's reviews.

### Scenario 1 Live-Creation Data

Mehmet's event data to enter quickly during the demo:

- **Title:** Bird Observation Walk — Belgrad Forest
- **Category:** Outdoor
- **Meeting point:** M6 Boğaziçi Metro
- **Visibility:** Public
- **Required equipment / Special requirements:** Binoculars and a field notebook are recommended. Wear layered clothing suitable for early morning temperatures. Sturdy walking shoes required — trails are uneven in places.
- **Accessibility:** Wheelchair accessible path to first stop
- **Attendee limit:** 20
- **Itinerary:**
  - Stop 1 — M6 Boğaziçi Metro: 16.06.2026 08:30–08:45, "Meeting in front of the M6 Boğaziçi Metro" *(search "Boğaziçi", tap university result, then pin the metro on the map)*
  - Stop 2 — Belgrad Forest: 16.06.2026 11:00–14:00, "Main event"

### Scenario 2 Pre-Populated State

Can's **Kilyos Private Beach Night** already exists before the demo starts. It is located near Kilyos, Istanbul, which falls within Ali's saved default area so it appears when he sorts discovery by **Distance**.

Ali begins without access to the private event. Before approval he sees only a limited preview (title, distance, private badge). After Can approves his request Ali sees the full event details including location and attendee list.

### Background Events (App Population)

To make the app look natural and lived-in, 18 additional events are pre-populated across a variety of non-Outdoor categories. These do not interfere with the demo scenarios — none are Outdoor so they do not affect Emir's Suggested for You results.

| Title | Category | Location |
|---|---|---|
| Jazz Night at Bebek | Music | Istanbul |
| Open Mic Night — Kadıköy | Music | Istanbul |
| Berlin Summer Electronic Festival | Music | Berlin |
| Istanbul Street Food Tour | Food & Drink | Istanbul |
| Mediterranean Wine & Cheese Evening | Food & Drink | Izmir |
| Sunday Brunch Club — Cihangir | Food & Drink | Istanbul |
| Contemporary Art Exhibition Opening | Arts & Culture | Istanbul |
| Photography Workshop — Golden Horn | Arts & Culture | Istanbul |
| Istanbul Tech Meetup — AI in Practice | Technology | Istanbul |
| Startup Demo Day — Ankara | Business | Ankara |
| 5K Fun Run — Fenerbahçe Park | Sports | Istanbul |
| Beach Volleyball Tournament — Barcelona | Sports | Barcelona |
| Neighbourhood Clean-Up — Beşiktaş | Community | Istanbul |
| Language Exchange — Taksim | Community | Istanbul |
| Morning Yoga — Maçka Park | Health & Wellness | Istanbul |
| Rooftop Sunset Party — Beyoğlu | Nightlife | Istanbul |
| Amsterdam Night Out — Club ADE Special | Nightlife | Amsterdam |
| Family Picnic Day — Yıldız Park | Family | Istanbul |

All 18 events have cover images, going counts (2–4 attendees), and bookmarks seeded using secondary accounts (demohost, hasanyıldırım, kemal_aydin, alex_morgan, sarah_chen, james_oliver). Dates range from mid-May to mid-June 2026.

### Scenario 2 Access Request and QR Data

Ali sends an access request from the limited private event preview on the web. Can receives the request as a push notification on his physical Android phone and approves it with one action. Ali receives an acceptance notification on the web.

After access is approved, Ali joins the event and displays his attendee QR code on the web application. Can opens the host attendee list and scanner on his physical phone, points the camera at the QR on the web screen, and the scan resolves immediately. Ali's row updates to **Checked in** with a timestamp.

---

## 4. Role Assignments

- **Web Controller:** Ibrahim
- **Mobile Controller:** Ibrahim
- **Observer and Notetaker:** Mustafa
- **Mehmet Kaya user:** Can Emir
- **Emir Demir user:** Muhittin
- **Ali Yılmaz user:** Ihsan
- **Can Öztürk user:** Battal

Ibrahim performs the clicks, taps, scans, and form entries on all clients. The assigned user speakers narrate the intention of their demo persona. Mustafa watches reactions, records questions, and notes follow-up items.

---

## 5. Demo-Day Checklist

- Mehmet, Emir, Ali, and Can are logged in before the demo starts.
- Emir has past attended Outdoor events so Suggested for You is populated.
- The pre-existing Emirgan Grove bird event (Kemal Aydın) has visibly weak or mixed written reviews.
- Mehmet's Belgrad Forest event appears in the Similar events section for the Emirgan Grove event.
- Mehmet's host profile has positive written reviews (English).
- Web discovery has enough events for sidebar filters to visibly affect results or URL state.
- Can's private beach party (Kilyos) is near Ali's saved default area.
- Ali begins without access to Can's private event.
- Can can approve Ali's access request from his physical Android phone.
- Ali receives the acceptance notification on the web application.
- Ali can display a valid attendee QR code on the web after joining.
- Can can scan the QR code with his physical phone and see the checked-in timestamp.
- Supporting recap material is ready for recommendations, mobile location autocomplete, CI, and deployment changes.

# Final Milestone Demo Plan

## 1. Demo Structure and User Scenarios

### Demo Overview
This demo presents two self-contained event journeys, each running on one web and one mobile client simultaneously. The first scenario follows a host creating a bird observation walk on the web while an attendee discovers it on mobile — finding it through the Suggested for You filter, stumbling upon a different event first, deciding against it after reading poor reviews, and landing on the host's event through the Similar events section. The second scenario follows an attendee who discovers a private night beach party through the distance filter on mobile, requests access, checks in at the venue with a QR code, and writes a post-event text review — while the host manages the request and views the review from the web client.

### Users in the Demo

**Mehmet Kaya** is the host in the first scenario and uses the **web application**. He creates the bird observation walk, which includes a pre-built multi-stop itinerary, and demonstrates the redesigned web discovery sidebar.

**Emir Demir** is the attendee in the first scenario and uses the **mobile application**. He discovers events through the Suggested for You filter, opens a pre-existing event whose host reviews do not impress him, finds the bird observation walk through the Similar events section, reads Mehmet's reviews, and joins.

**Ayşe Yılmaz** is the attendee in the second scenario and uses the **mobile application**. She finds the beach party through the distance filter, sends an access request, checks in at the venue with her QR code, and leaves a written review after the event.

**Can Öztürk** is the host in the second scenario and uses the **web application**. He receives and approves Ayşe's access request on web, switches to his phone at the venue to scan her QR code, and afterwards views Ayşe's written review on the web client.

---

### User Scenario 1 — Web Event Creation and Mobile Personalised Discovery

Mehmet starts already authenticated on the web application. He navigates to the discovery page and briefly shows the redesigned filter sidebar before moving to event creation. He opens the create-event page, fills in the details for the bird observation walk — title, description, meeting point, required equipment — and publishes the event. The event has a multi-stop itinerary with three stops and arrival times built into it.

Emir starts already authenticated on the mobile application. He opens discovery and the **Suggested for You** filter is active, narrowing the list to events matching the categories he has attended before. He opens a pre-existing bird observation event from the list and taps the host's name to open the **host profile**. He reads through the **reviews list** and is not convinced. He navigates back to the event detail page and scrolls to the bottom where the **Similar events** section appears. Mehmet's newly created bird observation walk is listed there. He taps it and opens the event detail — the **multi-stop itinerary timeline** is visible, showing the full route with arrival times. He taps Mehmet's name, the **host profile** opens, he reads the reviews and is satisfied. He navigates back and taps Going.

---

### User Scenario 2 — Private Event, Access Request, QR Check-In, and Written Review

Can has already created a private night beach party before the demo begins.

Ayşe opens mobile discovery and switches the sort order to **Distance**, which resolves against her **saved default area** without prompting for live geolocation. Can's private beach party appears among the closest results. She opens it — since the event is private she can only see a limited preview. She sends an access request. Can receives a notification on the web application and approves it with one tap. Ayşe receives an acceptance notification on mobile.

At the venue, Ayşe opens her **attendee QR view** on mobile. Can picks up his phone and opens the **host attendee list and scanner** screen. He points the camera at Ayşe's QR code. The scan succeeds — her row in the attendee list flips to "Checked in" with a timestamp and the counter increments.

After the event ends, Ayşe opens Can's host profile on mobile, selects five stars, and types a written review. The **live character counter** is visible as she types. She submits. Can opens his host profile on the web application. The **reviews list** shows Ayşe's review at the top, newest-first. He taps Ayşe's name — her **clickable profile** opens from inside the reviews list.

---

## 2. Script

**0:00 – 0:20 — Introduction**
*(Mehmet / Web)*
Start the demo already authenticated as Mehmet on the web application and as Emir on the mobile application. Briefly introduce the two-scenario structure: the first focuses on event creation and personalised discovery, the second on private events, QR check-in, and written reviews.

---

**0:20 – 1:00 — Web: Discovery Sidebar**
*(Mehmet / Web)*
Navigate to the web discovery page. Walk through the redesigned **filter sidebar**: Quick Filters (Today / Weekend / This Week / Upcoming), Sort options (Start time / Distance / Category), Accessibility checkboxes, My Events section for authenticated users. Apply the Weekend quick filter and one accessibility checkbox. Point out that the URL updates to reflect every filter — searches are shareable.

---

**1:00 – 1:50 — Web: Event Creation**
*(Mehmet / Web)*
Open the create-event page. Fill in the title ("Bird Observation Walk — Belgrad Forest"), description, meeting point ("M6 Boğaziçi Metro"), and required equipment ("Binoculars"). Note that the event has a multi-stop itinerary built in — three stops with arrival times. Publish the event.

---

**1:50 – 3:20 — Mobile: Suggested for You → Pre-Existing Event → Bad Reviews → Similar Events → Mehmet's Event → Good Reviews → Join**
*(Emir / Mobile)*
Open mobile discovery. The **Suggested for You** filter is active — explain that it narrows results based on past attended event categories. Open a pre-existing bird observation event from the list. Tap the host's name — the **host profile** opens with the **reviews list**. The reviews are not convincing; navigate back. Scroll to the bottom of the event detail page — the **Similar events** section appears. Mehmet's bird observation walk is listed there. Tap it. The event detail page opens — scroll to show the **multi-stop itinerary timeline** with three stops and arrival times. Tap Mehmet's name — his **host profile** opens with reviews. The reviews look good. Navigate back and tap Going.

---

**3:20 – 3:30 — Transition**
*(Mehmet)*
Brief handoff to the second scenario. Switch to Ayşe on mobile and Can on web.

---

**3:30 – 4:10 — Mobile: Distance Filter → Private Event → Access Request**
*(Ayşe / Mobile)*
Open mobile discovery. Switch sort to **Distance** — note that it resolves from the **saved default area** in the user's profile without asking for live location. Find Can's private beach party in the nearby results. Open it — only limited information is visible since it is private. Tap Request Access.

---

**4:10 – 4:40 — Web: Approve Request / Mobile: Acceptance Notification**
*(Can / Web → Ayşe / Mobile)*
Can receives the access request notification on the web application. Opens it and approves with one tap. Switch to Ayşe on mobile — the acceptance notification has arrived. She taps it and reopens the event, now seeing the full event details.

---

**4:40 – 5:40 — QR Check-In at the Venue**
*(Ayşe / Mobile + Can / Phone)*
Ayşe opens the **attendee QR view** on her phone. Can picks up his phone and opens the **host attendee list and scanner** screen. He points the camera at Ayşe's QR code. The scan succeeds — her row flips to "Checked in" with a timestamp and the counter increments. Note: the token is signed per (event, attendee) pair and cannot be reused.

---

**5:40 – 6:40 — Post-Event: Free-Text Review on Mobile, Reviews List on Web**
*(Ayşe / Mobile → Can / Web)*
The event has ended. Ayşe opens Can's host profile on mobile, selects five stars, and types a written review — the **live character counter** is visible. She submits. Can opens his host profile on the web application. The **reviews list** shows Ayşe's review at the top, newest-first. He taps Ayşe's name — her **clickable profile** opens from inside the reviews list.

---

**6:40 – 7:30 — Features Recap**
*(Mehmet)*
Briefly mention what was not shown live: notification-based event recommendations, distance ranking from saved default area (briefly touched in Scenario 2), location autocomplete for event creation on mobile, automated CI pipelines for web and mobile, infrastructure migration off AWS, Supabase moved to a closer region.

---

**7:30 – 8:00 — Closing**
*(Mehmet)*
Summarise that the demo covered the redesigned web discovery sidebar, multi-stop event itinerary, Suggested for You and Similar events on mobile, clickable host profiles and reviews, private event access flow, QR check-in, and free-text reviews on both clients. Open for questions.

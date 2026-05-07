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

**3:20 – 3:50 — Transition**
*(Mehmet)*
Brief handoff to the second scenario. Switch to Ayşe on mobile and Can on web.

---

**3:50 – 4:30 — Mobile: Distance Filter → Private Event → Access Request**
*(Ayşe / Mobile)*
Open mobile discovery. Switch sort to **Distance** — note that it resolves from the **saved default area** in the user's profile without asking for live location. Find Can's private beach party in the nearby results. Open it — only limited information is visible since it is private. Tap Request Access.

---

**4:30 – 5:00 — Web: Approve Request / Mobile: Acceptance Notification**
*(Can / Web → Ayşe / Mobile)*
Can receives the access request notification on the web application. Opens it and approves with one tap. Switch to Ayşe on mobile — the acceptance notification has arrived. She taps it and reopens the event, now seeing the full event details.

---

**5:00 – 6:40 — QR Check-In at the Venue**
*(Ayşe / Mobile + Can / Phone)*
Ayşe opens the **attendee QR view** on her phone. Can picks up his phone and opens the **host attendee list and scanner** screen. He points the camera at Ayşe's QR code. The scan succeeds — her row flips to "Checked in" with a timestamp and the counter increments. Note: the token is signed per (event, attendee) pair and cannot be reused.

---

**6:40 – 7:40 — Post-Event: Free-Text Review on Mobile, Reviews List on Web**
*(Ayşe / Mobile → Can / Web)*
The event has ended. Ayşe opens Can's host profile on mobile, selects five stars, and types a written review — the **live character counter** is visible. She submits. Can opens his host profile on the web application. The **reviews list** shows Ayşe's review at the top, newest-first. He taps Ayşe's name — her **clickable profile** opens from inside the reviews list.

---

**7:40 – 8:00 — Closing**
*(Mehmet)*
Summarise that the demo covered the redesigned web discovery sidebar, multi-stop event itinerary, Suggested for You and Similar events on mobile, clickable host profiles and reviews, private event access flow, QR check-in, and free-text reviews on both clients. Open for questions.

## 3. Demo Data Strategy

### User Roles

We will prepare four authenticated demo users:

- **Mehmet Kaya**: host for the bird observation scenario.
- **Emir Demir**: attendee for the personalised discovery scenario.
- **Can Öztürk**: host for the private night beach party scenario.
- **Ayşe Yılmaz**: attendee for the private event, QR check-in, and written review scenario.

Each user should already be logged in before the demo starts. Mehmet and Can should have host profiles with existing review history. Emir and Ayşe should have attendee profiles with enough history and location data to make discovery, distance sorting, and recommendations meaningful.

### Example Events

We will prepare a small set of realistic events to support the story:

- **Bird Observation Walk — Belgrad Forest**: Mehmet's public event, created or published during the demo, with a three-stop itinerary and binoculars as required equipment.
- **Morning Birdwatching at Emirgan Grove**: a pre-existing bird observation event with a host profile containing weak or mixed reviews, so Emir has a reason to keep browsing.
- **Nature Photography Walk in Atatürk Arboretum**: a related public event used to make the Similar events section feel populated.
- **Private Night Beach Party**: Can's private event near Ayşe's saved default area, used for access request, QR check-in, and post-event review.
- **Completed Beach Gathering**: a completed version of Can's event or a linked past event that makes Ayşe eligible to submit a written review.

### Scenario 1 Pre-Populated State

Emir should have previous attendance history in categories such as **Bird Observation**, **Nature**, or **Outdoor Walks**. This lets the **Suggested for You** filter return relevant results immediately.

The pre-existing bird observation event should appear in Emir's Suggested for You results before Mehmet's event. Its host profile should include a few weak or mixed written reviews, making Emir's decision to continue browsing believable.

The pre-existing event's **Similar events** section should include Mehmet's **Bird Observation Walk — Belgrad Forest** and at least one other related event. Mehmet's host profile should already contain positive written reviews so Emir can compare hosts before joining.

### Scenario 1 Live-Creation Data

Mehmet's event data should be ready to enter quickly:

- **Title:** Bird Observation Walk — Belgrad Forest
- **Category:** Bird Observation / Nature
- **Meeting point:** M6 Boğaziçi Metro
- **Visibility:** Public
- **Required equipment:** Binoculars
- **Itinerary:** Three stops with names and arrival times

The event detail page should show the multi-stop itinerary timeline clearly after publishing.

### Scenario 2 Pre-Populated State

Can's **Private Night Beach Party** should already exist before the demo starts. It should be close to Ayşe's saved default area so it appears when she sorts discovery by **Distance**.

Ayşe should begin without access to the private event. Before approval, she should only see a limited preview. After Can approves her request, she should be able to see the full event details.

### Scenario 2 Access Request and QR Data

Ayşe should be able to request access from the private event preview. Can should receive the request on web and approve it with one action. Ayşe should then receive an acceptance notification on mobile.

After access is approved, Ayşe should be able to join the event and display her attendee QR code. Can should be able to open the host attendee list and scanner, scan Ayşe's QR, and see her row update to **Checked in** with a timestamp.

If time allows, prepare one duplicate-scan or invalid-QR state to demonstrate that QR check-in cannot be reused incorrectly.

### Scenario 2 Post-Event Review Data

Ayşe must be eligible to rate Can through a completed event. She will submit a five-star written review from mobile:

> Great organization, fast check-in, and the private guest approval made the event feel safe and well managed.

Can's web host profile should show Ayşe's review at the top of the reviews list, newest-first. Ayşe's name in the review should be clickable and open her profile.


## 4. Role Assignments

- **Web Controller:** Ibrahim
- **Mobile Controller:** Ibrahim
- **Observer and Notetaker:** Mustafa
- **Mehmet Kaya user:** Can Emir
- **Emir Demir user:** Muhittin
- **Ayşe Yılmaz user:** Ihsan
- **Can Öztürk user:** Battal

Ibrahim performs the clicks, taps, scans, and form entries on both clients. The assigned user speakers narrate the intention of their demo persona. Mustafa watches customer reactions, records questions, and notes follow-up items.

## 5. Demo-Day Checklist

- Mehmet, Emir, Can, and Ayşe are logged in before the demo starts.
- Emir has past attended bird/nature events so Suggested for You is populated.
- The pre-existing bird event has a host profile with visibly weak or mixed reviews.
- Mehmet's event appears in the Similar events section for the pre-existing bird event.
- Mehmet's host profile has positive written reviews.
- Web discovery has enough events for sidebar filters to visibly affect results or URL state.
- Can's private beach party is near Ayşe's saved default area.
- Ayşe begins without access to Can's private event.
- Can can approve Ayşe's access request from web.
- Ayşe receives the acceptance notification on mobile.
- Ayşe can display a valid attendee QR code after joining.
- Can can scan the QR code and see the checked-in timestamp.
- The completed beach event allows Ayşe to submit a written review.
- Can's web profile shows Ayşe's review at the top and links to her profile.
- Supporting recap material is ready for recommendations, mobile location autocomplete, CI, and deployment changes.


### Discovery & Map
* Map display: The system shall display events on an interactive map with pins and basic clustering in dense areas.
* Distance search: The system shall allow users to search events by distance (radius from current location or a selected point).
* Time window filter: The system shall allow users to filter events by a time window (e.g., now, today, weekend, custom range).
* Category filter: The system shall support categorical filtering (e.g., concert, workshop, exhibition, party) and multi-category tags.
* Visibility in discovery: The system shall exclude private events from map/search results for users who are not authorized.
---

### Hosting & Event Management
* Publish event: The system shall allow hosts to publish events with required fields: title, description, category, start/end time, and location.
* Event lifecycle: The system shall support event lifecycle states: draft, published, cancelled, ended, archived.
* Update/cancel: The system shall allow hosts to update or cancel events, and cancellations must be clearly shown to users.
* Multi-location / venue schedule: The system shall allow hosts to define one or more locations (venues) for an event, where each location entry includes at minimum a name/coordinates and optional notes (e.g., meeting point).
* Event timeline / itinerary: The system shall allow hosts to define a time-based roadmap (itinerary) for an event as a list of scheduled segments (e.g., agenda items), each with a start/end time and optional location association.
* Event visibility: The system shall support event visibility settings (public / private).
* Private event access control: For private events, the system shall ensure that only the host-approved users can discover and view the event (including in search results and on the map).
* Invitation management (minimum): The system shall allow hosts to invite/approve users for private events, and revoke access when needed.
* Equipment requirements: The system shall allow hosts to specify required and optional equipment for an event as a list (e.g., “laptop”, “yoga mat”, “ID”).
---

### Notifications
* Change notifications: The system shall notify users about cancellations/time/location changes for events they saved or RSVP’d (in-app at minimum).
Non-functional requirements

---

## Non-Functional Requirements (NFR)

### Performance

**NFR-01 — Search response time**  
- **Requirement:** The system shall return event search results (distance + time window + category filters) within 2 seconds for a typical query.  
- **Metric/Standard:** API response time ≤ 2s for typical queries.  
- **Validation:** Manual test (10 searches) and record response times (or run a simple staging test and record results).

**NFR-02 — Update/cancellation visibility time**  
- **Requirement:** Event updates and cancellations shall appear in map/list search results within 60 seconds.  
- **Metric/Standard:** Propagation time ≤ 60s.  
- **Validation:** Manual test: update/cancel an event and measure time until the change is visible in search.

---

### Security

**NFR-03 — HTTPS only**  
- **Requirement:** The system shall use HTTPS for all client-server communication.  
- **Metric/Standard:** HTTP requests are blocked or redirected to HTTPS.  
- **Validation:** Browser network inspection screenshot showing HTTPS.

**NFR-04 — Private event protection (backend enforced)**  
- **Requirement:** The backend shall not return private event details to unauthorised users, even via direct API calls.  
- **Metric/Standard:** Authorization checks on private-event endpoints.  
- **Validation:** Test with two accounts (authorised vs unauthorised) and confirm unauthorised access is blocked.

---

### Reliability

**NFR-05 — Low server error rate**  
- **Requirement:** The system shall keep unexpected server errors (**HTTP 5xx**) below **1%** of requests in normal usage.  
- **Metric/Standard:** 5xx code rate < 1%.  
- **Validation:** Log summary counting total requests vs 5xx during a test session.

---

### Scalability

**NFR-06 — Dataset size support**  
- **Requirement:** The system shall support at least 10,000 events in the database while still meeting NFR-01 (2-second search).  
- **Metric/Standard:** DB contains ≥ 10k events; search time ≤ 2s.  
- **Validation:** Seed DB with synthetic events and rerun the same search-time test.

---

### Observability

**NFR-07 — Minimal logging**  
- **Requirement:** The backend shall log errors and key event actions (publish, update, cancel) with timestamp and event ID.  
- **Metric/Standard:** Logs include `{timestamp, action, eventId}`.  
- **Validation:** Perform each action once and show the corresponding log entries.

---

### Usability

**NFR-08 — Mobile-friendly UI**  
- **Requirement:** Core pages (map/list discovery, event details, create event) shall work on mobile screen widths without broken layout or horizontal scrolling.  
- **Metric/Standard:** No horizontal scrolling on core pages.  
- **Validation:** Screenshots from the browser mobile emulator.

---

### Privacy

**NFR-09 — Location data minimization**  
- **Requirement:** The system shall not store precise user GPS coordinates permanently; location is used only for search and is not saved in the database.  
- **Metric/Standard:** No persistent storage of user GPS coordinates.  
- **Validation:** Database inspection + code review (no user location persistence).
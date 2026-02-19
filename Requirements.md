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

# Functional Requirements (FR)

## User Requirements (FRU)

**FRU-1. Event Creation and Management (Registered Users)**

* FRU-1.1. Registered users shall be able to create community events.

  * FRU-1.1.1. Users shall provide an event title, description, and category, and shall specify the start and end date/time.

    * FRU-1.1.1.1. Users shall provide the event duration.
    * FRU-1.1.1.2. Users shall provide the event coordinates.
    * FRU-1.1.1.3. Users shall provide at least one event image.

  * FRU-1.1.2. Users shall be able to upload one or more images for the event and display them on the event page.

    * FRU-1.1.2.1. (Nice-to-have) Users may create online meeting-type events.

  * FRU-1.1.3. Users shall be able to edit events they have created.

    * FRU-1.1.3.1. Only the event host (creator) shall be able to delete their event, and deletion shall not be permitted after the event start time.
    * FRU-1.1.3.2. The system shall support two modification outcomes for host-initiated changes: (a) the event is updated (edited), or (b) the event is cancelled.

      * FRU-1.1.3.2.1. Note: Define and document concrete edit/cancellation scenarios (rules) based on customer meeting notes.

  * FRU-1.1.4. Users shall be able to set the event’s visibility as public or private.

    * FRU-1.1.4.1. Private events shall be visible to all users in browse/search results (map/list), but their event detail content shall not be accessible to non-host users.

  * FRU-1.1.5. Users shall be able to classify the event by selecting an event type from a predefined catalog.

    * FRU-1.1.5.1. If no suitable catalog option exists, users shall be able to create a new catalog/type entry (subject to moderation/approval rules, if applicable).

  * FRU-1.1.6. Users shall be able to specify the event location.

    * FRU-1.1.6.1. Users shall be able to specify multiple locations as an ordered route/path (for events that take place across multiple points).

  * FRU-1.1.7. Users shall be able to mark an event as 18+ (age-restricted).
  * FRU-1.1.8. Users shall be able to set an optional attendee limit (capacity).


**FRU-2. Event Discovery (Map/List)**

* FRU-2.1. Users shall be able to browse and discover events via a map view and a list view.

  * FRU-2.1.1. Users shall be able to filter events by criteria including catalog/type, distance, and time/date.

   * FRU- 2.1.1.1. (Nice-to-have) Users shall be able to view events near a selected location on the map, preferably using GPS if available and permitted.

  * FRU-2.1.2. Users shall be able to select a specific time and search for events starting after that time.


**FRU-3. Event Page Interaction (Registered Users)**

* FRU-3.1. Registered users shall be able to view an event details page for public events.

  * FRU-3.1.1. Users shall be able to bookmark events to view later and to receive relevant notifications/updates.
  * FRU-3.1.2. Users shall be able to interact with other users on the event page.

    * FRU-3.1.2.1. Users shall be able to comment under an event.
    * FRU-3.1.2.2. (Nice-to-have) Users shall be able to use peer-to-peer messaging between users.

  * FRU-3.1.3. Users shall be able to rate the event host.


**FRU-4. Access Control (Unregistered Users)**

* FRU-4.1. Unregistered users shall not be able to view event detail pages for any events (public or private).
* FRU-4.2. Unregistered users shall only be able to browse events via map/list with limited information.
* FRU-4.3. Private events shall be visible to all users in browse/search results, but full details shall not be visible to non-host users.


**FRU-5. Host Profiles**

* FRU-5.1. Users shall be able to view host profile pages, including:

  * FRU-5.1.1. contact information (as permitted by the host’s privacy settings),
  * FRU-5.1.2. hosted events (past and upcoming), and
  * FRU-5.1.3. host ratings.


**FRU-6. Notifications**

* FRU-6.1. Users shall receive notifications when an event is updated or deleted, particularly for events they have bookmarked or otherwise follow.

  * FRU-6.1.1. Notifications shall always be sent when an event is edited (updated) or cancelled.

---

# Non-Functional Requirements (NFR)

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
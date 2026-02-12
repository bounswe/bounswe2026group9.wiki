### Discovery & Map
* Map display: The system shall display events on an interactive map with pins and basic clustering in dense areas.
* Distance search: The system shall allow users to search events by distance (radius from current location or a selected point).
* Time window filter: The system shall allow users to filter events by a time window (e.g., now, today, weekend, custom range).
* Category filter: The system shall support categorical filtering (e.g., concert, workshop, exhibition, party) and multi-category tags.

---

### Hosting & Event Management
* Publish event: The system shall allow hosts to publish events with required fields: title, description, category, start/end time, and location.
* Event lifecycle: The system shall support event lifecycle states: draft, published, cancelled, ended, archived.
* Update/cancel: The system shall allow hosts to update or cancel events, and cancellations must be clearly shown to users.

---

### Notifications
* Change notifications: The system shall notify users about cancellations/time/location changes for events they saved or RSVP’d (in-app at minimum).
Non-functional requirements

---

### Performance
* Search latency: Map search requests shall return results within ≤ 1 second (p95) under expected load.

---

### Freshness / Consistency
* Update propagation: Updates/cancellations shall propagate to search results within ≤ 30 seconds.
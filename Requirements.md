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

### Performance
* Search latency: Map search requests shall return results within ≤ 1 second (p95) under expected load.

---

### Freshness / Consistency
* Update propagation: Updates/cancellations shall propagate to search results within ≤ 30 seconds.
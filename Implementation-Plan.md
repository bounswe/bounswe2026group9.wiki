# Implementation Plan (MVP + Final Milestone)

## MVP Milestone (April 7)

**Goal:** A working end-to-end flow where users can register, create events with full metadata, discover and interact with them (bookmark, attend, comment), and receive notifications — backed by a deployed API with a database and basic tests.

### 1. Authentication & User Management
- User registration (username, email, password, date of birth) with terms acceptance
- Login / logout with token-based auth (JWT)
  - **Access token:** short-lived (15–30 minutes), used for API authorization
  - **Refresh token:** long-lived (7–10 days), stored securely (httpOnly cookie), used to obtain new access tokens without re-login
  - Token refresh endpoint: client sends expired access token + valid refresh token → receives new access token
  - Refresh token rotation: each refresh issues a new refresh token and invalidates the previous one
- Role distinction enforced: Guest vs. Registered User
- Backend middleware for protected routes

### 2. Event Creation & Lifecycle (Core)
- Create event with mandatory fields: title, description, category (from predefined catalog), start/end time, single location (name + coordinates), at least one image, visibility (public/private)
- **Image upload specifications:**
  - Maximum 10 images per event
  - Maximum 20 MB raw upload size per file
  - Accepted formats: JPEG, PNG, WebP
  - Backend-side automatic resize (max 2048px on the longest edge)
  - Storage: Supabase Storage (or equivalent object storage)
- Publish with backend validation (mandatory fields, end > start, duplicate check)
- Save as draft
- Edit event (obeying what is written in the requirements)
- Cancel event (set status to CANCELLED, remove from discovery, keep page with label)
- Delete event (only if CANCELLED or ENDED, only by host, not after start)
- Auto-mark as ENDED via scheduled job or DB trigger

### 3. Venue Metadata & Accessibility Info
- Optional fields on event creation: price (free/paid), language, health requirements
- Accessibility features: wheelchair access, accessible restroom, elevator, seating, captions/sign language, quiet-friendly
- Display all metadata on event detail page

### 4. Category Management
- Predefined category catalog (seeded in DB)
- Host selects at least one category when publishing
- Custom category creation if no suitable option exists (saved with `pendingApproval=true`)

### 5. Event Discovery (Basic)
- Map view showing published events with pins
- List view with event cards
- Switch between map and list
- **Text search:** free-text search over event title and description (basic substring/full-text search)
- Basic filtering: by category, by start–end date window, etc.
- Sort by start time
- Result count limiting (pagination or top-N)
- Default map area (hardcoded fallback if no GPS)

### 6. Event Detail Page & Access Control
- Full detail view for public events (registered users only)
- Limited preview for guests and private events (title, category, date — no description/images)
- Backend-enforced private event access control
- **Private event authorization flow:**
  - Only the host and explicitly invited users can view full private event details
  - Host can share a unique invite link that grants access to the full event page
  - When a non-authorized user encounters a private event in discovery, the UI displays a "Request Access" button that sends a notification to the host; the host can then approve or deny the request
  - Backend enforces access control regardless of how the URL is obtained (direct link without valid invitation/approval returns limited preview only)
- 18+ age restriction label displayed; enforcement against user's dateOfBirth (block access or show warning if underage)
- Display venue metadata, accessibility info, and equipment requirements

### 7. Bookmarking & Attendance
- **Bookmark / Interested:** for tracking purposes only; does **not** count toward capacity. Bookmarked users receive update and cancellation notifications.
- **Going:** represents a firm attendance commitment and **counts toward the capacity limit.** If the going count equals the attendee limit, additional users are blocked from marking "Going."
- Capacity limit enforcement: prevent Going when `goingCount >= attendeeLimit`, display "Full / Sold Out"
- Remove bookmark or going status at any time

### 8. Social Interaction
- Post comments on event pages, display publicly
- Rate host (score submission)
- Host profile page: hosted events (past + upcoming), average rating, contact info respecting privacy settings
- Attendee rating

### 9. Notifications
- In-app notifications sent to bookmarked/going users when event is updated or cancelled
- Notification list view with mark-as-read

### 10. Infrastructure & DevOps
- Backend API connected to database
- Frontend consuming the API
- Deployed to an accessible URL
- Basic CI pipeline (lint + test on push)

### 11. Testing & Documentation
- Unit tests for event validation, auth, access control, capacity logic
- Integration tests for critical API endpoints (register, create, publish, discover, bookmark, comment, notify)
- Preliminary README with setup instructions, API endpoint summary, and architecture overview

---

## Final Milestone (~May 14)

**Goal:** Complete feature set with advanced discovery, multi-location support, admin/moderation tools, full non-functional compliance, comprehensive testing, and complete documentation.

### 12. Advanced Discovery
- GPS-based location (with permission prompt + fallback to default area)
- User-configurable default map area (persisted across sessions)
- Quick filters: "Now," "Today," "Weekend"
- Accessibility feature filters
- Past events view (excluded from default results, explicit filter)
- Proximity-based sorting (distance + time combined ranking)

### 13. Multi-Location, Itinerary & Equipment
- Multiple locations per event with primary location for discovery
- **UI/UX flow:**
  - Host adds ordered locations via a form; each row contains location name, coordinates, and arrival time
  - Rows are reorderable with up/down buttons (drag-and-drop as enhancement)
  - The first location in the list automatically becomes the primary location used for discovery sorting
  - On the map, locations are displayed as numbered pins (1, 2, 3…) connected by a route line
- Ordered route/path (EventRoute) persisted as an ordered list of waypoints
- Time-based itinerary segments (each segment: location, start time, end time, description)
- Required/optional equipment displayed on event page

### 14. Admin & Moderation
- Admin dashboard: review reported events and profiles (accept/reject)
- Approve or reject custom categories
- **User management:**
  - Admin can temporarily suspend a user (with configurable duration) or permanently ban a user
  - Suspended/banned users cannot create events, post comments, or mark attendance
  - Suspension/ban status is checked via middleware on all write operations
- **Rate limiting on event creation:**
  - Configured as a global setting via environment variable (not per-user from admin panel)
  - Default: maximum 5 events per user per rolling 7-day window
  - Admin can update the global limit from the dashboard; changes take effect immediately

### 15. Reporting & Abuse Control
- Report event
- Report host profile
- Report status tracking (PENDING → ACCEPTED / REJECTED)

### 16. Non-Functional & Compliance
- HTTPS for all communication
- Search response < 2s with 10k events (NFR-01, NFR-06)
- Update/cancel visible in discovery within 60s (NFR-02)
- Server error rate < 1% (NFR-05)
- Mobile-friendly responsive UI on core pages (NFR-08)
- Location data not permanently stored (NFR-09)
- Error and key-action logging with timestamps (NFR-07)
- W3C validity, WCAG 2.1 AA compliance, OWASP top-10 checks

### 17. Comprehensive Testing
- Unit tests across all services and validators
- Integration tests for all API flows
- **End-to-end test scenarios:**
  - **Happy path:** register → create event → discover → bookmark → get notified on update
  - **Report → Moderation:** user reports an event → report appears in admin panel → admin accepts → event is removed from discovery
  - **Capacity enforcement:** event capacity is full → new user attempts to mark "Going" → system blocks and displays "Full / Sold Out"
  - **Private event access control:** user attempts to access a private event's detail page via direct URL → backend returns only the limited preview; full details are not leaked
- Performance/load testing against NFR thresholds

### 18. Documentation & Presentation
- Final requirements document
- Architecture document (system design, component diagram, DB schema)
- API documentation (Swagger/OpenAPI)
- User guide
- Deployment guide
- Team presentation demonstrating contributions across all lifecycle phases



Nice-to-have features such as online meeting-type events and peer-to-peer messaging are currently out of scope for MVP and Final unless time permits.
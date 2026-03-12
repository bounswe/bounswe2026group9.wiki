<html><head></head><body><h1>Implementation Plan (MVP + Final Milestone)</h1>
<h2>MVP Milestone (April 7)</h2>
<p><strong>Goal:</strong> A working end-to-end flow where users can register, create events with full metadata, discover and interact with them (bookmark, attend, comment), and receive notifications — backed by a deployed API with a database and basic tests.</p>
<h3>1. Authentication &amp; User Management</h3>
<ul>
<li>User registration (username, email, password, date of birth) with terms acceptance</li>
<li>Login / logout with token-based auth (JWT)</li>
<li>Role distinction enforced: Guest vs. Registered User</li>
<li>Backend middleware for protected routes</li>
</ul>
<h3>2. Event Creation &amp; Lifecycle (Core)</h3>
<ul>
<li>Create event with mandatory fields: title, description, category (from predefined catalog), start/end time, single location (name + coordinates), at least one image, visibility (public/private)</li>
<li>Publish with backend validation (mandatory fields, end &gt; start, duplicate check)</li>
<li>Save as draft</li>
<li>Edit event (pre-start only, with status transition to UPDATED)</li>
<li>Cancel event (set status to CANCELLED, remove from discovery, keep page with label)</li>
<li>Delete event (only if CANCELLED or ENDED, only by host, not after start)</li>
<li>Auto-mark as ENDED via scheduled job or DB trigger</li>
</ul>
<h3>3. Venue Metadata &amp; Accessibility Info</h3>
<ul>
<li>Optional fields on event creation: price (free/paid), language, health requirements</li>
<li>Accessibility features: wheelchair access, accessible restroom, elevator, seating, captions/sign language, quiet-friendly</li>
<li>Display all metadata on event detail page</li>
</ul>
<h3>4. Category Management</h3>
<ul>
<li>Predefined category catalog (seeded in DB)</li>
<li>Host selects at least one category when publishing</li>
<li>Custom category creation if no suitable option exists (saved with <code>pendingApproval=true</code>)</li>
</ul>
<h3>5. Event Discovery (Basic)</h3>
<ul>
<li>Map view showing published events with pins</li>
<li>List view with event cards</li>
<li>Switch between map and list</li>
<li>Basic filtering: by category, by start–end date window</li>
<li>Sort by start time</li>
<li>Result count limiting (pagination or top-N)</li>
<li>Default map area (hardcoded fallback if no GPS)</li>
</ul>
<h3>6. Event Detail Page &amp; Access Control</h3>
<ul>
<li>Full detail view for public events (registered users only)</li>
<li>Limited preview for guests and private events (title, category, date — no description/images)</li>
<li>Backend-enforced private event access control</li>
<li>18+ age restriction label displayed; enforcement against user's dateOfBirth (block access or show warning if underage)</li>
<li>Display venue metadata, accessibility info, and equipment requirements</li>
</ul>
<h3>7. Bookmarking &amp; Attendance</h3>
<ul>
<li>Bookmark/Interested functionality (create and remove)</li>
<li>Mark as Going (create and remove)</li>
<li>Capacity limit enforcement: prevent Going when attendee limit is reached, display "Full / Sold Out"</li>
</ul>
<h3>8. Social Interaction</h3>
<ul>
<li>Post comments on event pages, display publicly</li>
<li>Rate host (score submission)</li>
<li>Host profile page: hosted events (past + upcoming), average rating, contact info respecting privacy settings</li>
</ul>
<h3>9. Notifications</h3>
<ul>
<li>In-app notifications sent to bookmarked/going users when event is updated or cancelled</li>
<li>Notification list view with mark-as-read</li>
</ul>
<h3>10. Infrastructure &amp; DevOps</h3>
<ul>
<li>Backend API connected to database</li>
<li>Frontend consuming the API</li>
<li>Deployed to an accessible URL</li>
<li>Basic CI pipeline (lint + test on push)</li>
</ul>
<h3>11. Testing &amp; Documentation</h3>
<ul>
<li>Unit tests for event validation, auth, access control, capacity logic</li>
<li>Integration tests for critical API endpoints (register, create, publish, discover, bookmark, comment, notify)</li>
<li>Preliminary README with setup instructions, API endpoint summary, and architecture overview</li>
</ul>
<h3>MVP Deliverables Checklist</h3>

# | Deliverable
-- | --
1 | Register / Login / Logout
2 | Guest vs. Registered role enforcement
3 | Create event (all mandatory fields)
4 | Venue metadata & accessibility features (optional fields)
5 | Predefined + custom category selection
6 | Publish with validation
7 | Save as draft
8 | Edit event (before start)
9 | Cancel event + label
10 | Delete event (cancelled/ended only)
11 | Auto-end expired events
12 | Map view + List view + switch
13 | Filter by category + date range
14 | Sort + limit results
15 | Event detail page (public, with all metadata)
16 | Limited preview (guest / private)
17 | 18+ restriction enforcement
18 | Bookmark + Going + remove status
19 | Capacity limit + "Full/Sold Out" display
20 | Comments on event page
21 | Rate host
22 | Host profile page (events, rating, contact)
23 | In-app notifications (update/cancel)
24 | Notification list + mark-as-read
25 | Backend deployed + DB connected
26 | Frontend deployed + consuming API
27 | Unit + integration tests passing
28 | Preliminary docs


<hr>
<h2>Final Milestone (~May 14)</h2>
<p><strong>Goal:</strong> Complete feature set with advanced discovery, multi-location support, admin/moderation tools, full non-functional compliance, comprehensive testing, and complete documentation.</p>
<h3>12. Advanced Discovery</h3>
<ul>
<li>GPS-based location (with permission prompt + fallback to default area)</li>
<li>User-configurable default map area (persisted across sessions)</li>
<li>Quick filters: "Now," "Today," "Weekend"</li>
<li>Accessibility feature filters</li>
<li>Past events view (excluded from default results, explicit filter)</li>
<li>Proximity-based sorting (distance + time combined ranking)</li>
</ul>
<h3>13. Multi-Location, Itinerary &amp; Equipment</h3>
<ul>
<li>Multiple locations per event with primary location for discovery</li>
<li>Ordered route/path (EventRoute)</li>
<li>Time-based itinerary segments</li>
<li>Required/optional equipment displayed on event page</li>
</ul>
<h3>14. Admin &amp; Moderation</h3>
<ul>
<li>Admin dashboard: review reported events and profiles (accept/reject)</li>
<li>Approve or reject custom categories</li>
<li>Configurable rate limits on event creation per user</li>
</ul>
<h3>15. Reporting &amp; Abuse Control</h3>
<ul>
<li>Report event</li>
<li>Report host profile</li>
<li>Report status tracking (PENDING → ACCEPTED / REJECTED)</li>
</ul>
<h3>16. Non-Functional &amp; Compliance</h3>
<ul>
<li>HTTPS for all communication</li>
<li>Search response &lt; 2s with 10k events (NFR-01, NFR-06)</li>
<li>Update/cancel visible in discovery within 60s (NFR-02)</li>
<li>Server error rate &lt; 1% (NFR-05)</li>
<li>Mobile-friendly responsive UI on core pages (NFR-08)</li>
<li>Location data not permanently stored (NFR-09)</li>
<li>Error and key-action logging with timestamps (NFR-07)</li>
<li>W3C validity, WCAG 2.1 AA compliance, OWASP top-10 checks</li>
</ul>
<h3>17. Comprehensive Testing</h3>
<ul>
<li>Unit tests across all services and validators</li>
<li>Integration tests for all API flows</li>
<li>End-to-end tests for critical user journeys (register → create → discover → bookmark → get notified)</li>
<li>Performance/load testing against NFR thresholds</li>
</ul>
<h3>18. Documentation &amp; Presentation</h3>
<ul>
<li>Final requirements document</li>
<li>Architecture document (system design, component diagram, DB schema)</li>
<li>API documentation (Swagger/OpenAPI)</li>
<li>User guide</li>
<li>Deployment guide</li>
<li>Team presentation demonstrating contributions across all lifecycle phases</li>
</ul></body></html>
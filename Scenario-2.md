User Profile:

- Name: Ramazan Kaplan

Goals:

- Create a sprint event from Bebek to Sarıyer 

Pre-conditions: 

- Previously not signed up to the app.


Main Flow:

- Opens app:

- Clicks "Create Event" Button

- A notification appears and tells "You have to sign up for creating an event"!

- Clicks "Sign Up" button.

- Signs up with email, chosen password and marks there are optional data fields for contact informaiton such as phone number and mail so other people can see, fills those parts too.

- Directed to log in page.

- Logs in with using email and chosen password.

- Tries to find "create event" button in sidebar.

- Lands at "create event" page.

- Fills "Title", "Description", "Start Time", " Duration" parts in form. 

- Uploaded "Event Image".

- Created "Event Path" by entering start point and finish point to the system and checking the route.

- Chose "Category". For a sprint from Bebek to Sarıyer organized by Boğaziçi Athletics Club. 

- Selects event visibility as private.

- Event is created and tagged by app as "published".



Criteria:
# Criteria — Scenario Trace in 15 Parts (FRS Mapping)

## Part 1 — Opens app
**Scenario action:** Opens the app (guest, not signed up).  
**Matches (FRS):**
- **FRS-1.1** (Guest access)
- **FRS-1.3** (Roles & permissions)
- **NFR-08** (Mobile-friendly UI)
- **NFR-03** (HTTPS only)
- **NFR-05** (Low server error rate)

---

## Part 2 — Clicks “Create Event” (guest)
**Scenario action:** Clicks **Create Event** button as a guest.  
**Matches (FRS):**
- **FRS-1.2.1** (Auth required to publish)
- **FRS-1.3** (Permissions enforced by role)
- **NFR-08** (Mobile-friendly UI)

---

## Part 3 — Warning notification appears
**Scenario action:** Notification appears: “You have to sign up for creating an event!”  
**Matches (FRS):**
- **FRS-1.2.1** (System blocks publishing without authentication)
- **FRS-1.3** (Guest role cannot publish)
- **NFR-08** (Mobile-friendly UI)

---

## Part 4 — Clicks “Sign Up”
**Scenario action:** Clicks **Sign Up** button.  
**Matches (FRS):**
- **FRS-1.2** (Register supported)


---

## Part 5 — Completes sign up (email/password + optional contact info)
**Scenario action:** Signs up with email + password, and fills optional contact info (phone/mail) to be visible.  
**Matches (FRS):**
- **FRS-1.2** (Register supported)
- **FRS-6.3.3** (Contact info displayed according to privacy settings)
- **NFR-03** (HTTPS only)
- **NFR-09** (Location data minimization)

---

## Part 6 — Redirected to login page
**Scenario action:** After sign up, user is directed to **Log In** page.  
**Matches (FRS):**
- **FRS-1.2** (Sign in flow supported)

---

## Part 7 — Logs in
**Scenario action:** Logs in using email + chosen password.  
**Matches (FRS):**
- **FRS-1.2** (Sign in supported)
- **FRS-1.2.6** (Authenticated actions tied to the user account)
- **NFR-03** (HTTPS only)

---

## Part 8 — Searches “Create Event” in sidebar (as registered user)
**Scenario action:** Tries to find **Create Event** button in the sidebar.  
**Matches (FRS):**
- **FRS-1.3** (Registered user permissions allow event publishing access)
- **NFR-08** (Mobile-friendly UI)

---

## Part 9 — Lands on Create Event page
**Scenario action:** Lands at the **Create Event** page.  
**Matches (FRS):**
- **FRS-1.3** (Role-based access to publishing UI)
- **NFR-08** (Mobile-friendly UI)

---

## Part 10 — Fills core event fields
**Scenario action:** Fills **Title**, **Description**, **Start Time**, **Duration**.  
**Matches (FRS):**
- **FRS-2.1** (Validate event data before publishing)
- **FRS-2.1.1** (Mandatory fields include title/description/start time/end time or duration)
- **FRS-2.1.3** (Prevent publishing if mandatory fields missing/invalid)


---

## Part 11 — Uploads event image
**Scenario action:** Uploads **Event Image**.  
**Matches (FRS):**
- **FRS-2.1.1** (At least one image required)
- **FRS-2.1.3** (Block publishing if missing)
- **NFR-05** (Low server error rate)

---

## Part 12 — Creates event path (route check)
**Scenario action:** Creates “Event Path” by entering start and finish points (:contentReference[oaicite:0]{index=0} → :contentReference[oaicite:1]{index=1}) and checks the route.  
**Matches (FRS):**
- **FRS-2.1.1** (Location name + coordinates required)
- **NFR-09** (Location data minimization):
- **NFR-01** (Search response time)

**Conditional (only if your system stores the route as multiple points/locations):**
- **FRS-8.1** (Multiple locations)
- **FRS-8.1.1** (Primary location for discovery)

---

## Part 13 — Chooses category
**Scenario action:** Chooses category for a sprint organized by :contentReference[oaicite:2]{index=2}.  
**Matches (FRS):**
- **FRS-2.6.1** (Predefined category catalog)
- **FRS-2.6.2** (At least one category required)

**Conditional (only if category is custom-created):**
- **FRS-2.6.2.1** (Predefined or custom category)
- **FRS-2.6.3** (May allow custom category creation)

---

## Part 14 — Sets visibility to private
**Scenario action:** Selects event visibility as **private**.  
**Matches (FRS):**
- **FRS-3.1** (Public/private visibility)
- **FRS-3.1.3** (Backend-level access control)
- **NFR-04** (Private event protection)

**Conditional (depending on implementation):**
- **FRS-3.1.1** (Private events show limited preview in discovery)
- **FRS-3.1.2** (Full private details restricted to host)

---

## Part 15 — Event is created and tagged as “published”
**Scenario action:** Event is created and tagged as **published**.  
**Matches (FRS):**
- **FRS-1.2.1** (Authenticated publishing)
- **FRS-2.1** (Validation before publishing)
- **FRS-2.1.3** (Publishing blocked if invalid/missing)
- **FRS-2.2.1** (Lifecycle includes “published” state)
- **NFR-07** (Minimal logging)
- **NFR-02** (Update/cancellation visibility time)
- **NFR-06** (Dataset size support)

Mock-up:
## User Profile
- **Name:** Ramazan Kaplan  
- **Background:** A Boğaziçi University student and an active member of the university running club; he is an experienced fast runner.  
- **Goal:** Create a private sprint event with a route from Bebek to Sarıyer.  

## Preconditions
- The user has **not previously registered** for the application.
- The user is **not authenticated** at the beginning of the scenario.

---

## Main Flow (15 Steps — Formal)

### Step 1
The user launches the application.

### Step 2
The user selects the **“Create Event”** button.

### Step 3
The system displays a notification indicating that the user must sign up in order to create an event.

### Step 4
The user selects the **“Sign Up”** option.

### Step 5
The user registers using an email address and a chosen password.  
Additionally, the user provides optional contact information (e.g., phone number and email visibility settings) so that other users can view these details.

### Step 6
Upon successful registration, the system redirects the user to the **Log In** page.

### Step 7
The user signs in using the registered email address and password.

### Step 8
The user navigates the application interface and searches for the **“Create Event”** option in the sidebar.

### Step 9
The user accesses the **Create Event** page.

### Step 10
The user completes the event form fields: **Title**, **Description**, **Start Time**, and **Duration**.

### Step 11
The user uploads an **Event Image**.

### Step 12
The user defines the **Event Path** by entering the start and end points (Bebek → Sarıyer) and verifies the suggested route.

### Step 13
The user selects an appropriate **Category** for the event, specifying that it is a sprint organized by the Boğaziçi running club.

### Step 14
The user sets the event visibility to **Private**.

### Step 15
The system creates the event and assigns the lifecycle status **“Published.”**

Criteria:
# Criteria — Scenario Trace in 15 Parts (FRS Mapping)

## Part 1 — Opens app
**Scenario action:** Opens the app (guest, not signed up).  
**Matches (FRS):**
- **FRU-4.2** — Unregistered users can browse map/list with limited information *(general guest capability in scenario context)*
- **FRS-1.1** (Guest access)
- **FRS-1.3** (Roles & permissions)
- **NFR-08** (Mobile-friendly UI)
- **NFR-03** (HTTPS only)
- **NFR-05** (Low server error rate)


---

## Part 2 — Clicks “Create Event” (guest)
**Scenario action:** Clicks **Create Event** button as a guest.  
**Matches (FRS):**
- **FRU-4.1** — Unregistered users shall not be able to view event detail pages *(access restriction context; they also can’t complete create/publish)*
- **FRU-4.2** — Unregistered users have limited access (cannot create)
- **FRS-1.2.1** (Auth required to publish)
- **FRS-1.3** (Permissions enforced by role)
- **NFR-08** (Mobile-friendly UI)

---

## Part 3 — Warning notification appears
**Scenario action:** Notification appears: “You have to sign up for creating an event!”  
**Matches (FRS):**
- **FRU-1.1** — Registered users can create community events *(implies unregistered cannot complete creation)*
- **FRU-4.2** — Unregistered users limited to browsing (not creation)
- **FRS-1.2.1** (System blocks publishing without authentication)
- **FRS-1.3** (Guest role cannot publish)
- **NFR-08** (Mobile-friendly UI)

---

## Part 4 — Clicks “Sign Up”
**Scenario action:** Clicks **Sign Up** button.  
**Matches (FRS):**
- **FRU-1.1** (context) — Event creation is a registered-user capability.
- **FRS-1.2** (Register supported)


---

## Part 5 — Completes sign up (email/password + optional contact info)
**Scenario action:** Signs up with email + password, and fills optional contact info (phone/mail) to be visible.  
**Matches (FRS):**
- **FRU-5.1.1** — Host profile shows contact information according to privacy settings *(contact info concept appears here)*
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
- **FRU-1.1** — Enables registered-user event creation capability (context)
- **FRS-1.2** (Sign in supported)
- **FRS-1.2.6** (Authenticated actions tied to the user account)
- **NFR-03** (HTTPS only)

---

## Part 8 — Searches “Create Event” in sidebar (as registered user)
**Scenario action:** Tries to find **Create Event** button in the sidebar.  
**Matches (FRS):**
- **FRU-1.1** — Registered users can create community events
- **FRS-1.3** (Registered user permissions allow event publishing access)
- **NFR-08** (Mobile-friendly UI)

---

## Part 9 — Lands on Create Event page
**Scenario action:** Lands at the **Create Event** page.  
**Matches (FRS):**
- **FRU-1.1** — Event creation (registered users)
- **FRS-1.3** (Role-based access to publishing UI)
- **NFR-08** (Mobile-friendly UI)

---

## Part 10 — Fills core event fields
**Scenario action:** Fills **Title**, **Description**, **Start Time**, **Duration**.  
**Matches (FRS):**
- **FRU-1.1.1** — Provide title, description, category, and specify start/end date-time  
- **FRS-2.1** (Validate event data before publishing)
- **FRS-2.1.1** (Mandatory fields include title/description/start time/end time or duration)
- **FRS-2.1.3** (Prevent publishing if mandatory fields missing/invalid)


---

## Part 11 — Uploads event image
**Scenario action:** Uploads **Event Image**.  
**Matches (FRS):**
- **FRU-1.1.2** — Upload one or more images and display them on event page
- **FRS-2.1.1** (At least one image required)
- **FRS-2.1.3** (Block publishing if missing)
- **NFR-05** (Low server error rate)

---

## Part 12 — Creates event path (route check)
**Scenario action:** Creates “Event Path” by entering start and finish points (:contentReference[oaicite:0]{index=0} → :contentReference[oaicite:1]{index=1}) and checks the route.  
**Matches (FRS):**
- **FRU-1.1.6** — Specify event location
- **FRU-1.1.6.1** — Specify multiple locations as an ordered route/path *(this step is exactly that)*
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
- **FRU-1.1.1** — Provide category
- **FRU-1.1.5** — Classify event by selecting type from predefined catalog
- **FRS-2.6.1** (Predefined category catalog)
- **FRS-2.6.2** (At least one category required)

**Conditional (only if category is custom-created):**
- **FRS-2.6.2.1** (Predefined or custom category)
- **FRS-2.6.3** (May allow custom category creation)

---

## Part 14 — Sets visibility to private
**Scenario action:** Selects event visibility as **private**.  
**Matches (FRS):**
- **FRU-1.1.4** — Set visibility public or private
- **FRU-1.1.4.1** — Private events visible in map/list but details not accessible to non-host users
- **FRU-4.3** — Private events visible in browse/search, full details not visible to non-host users *(same idea, access-control emphasis)*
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
- **FRU-1.1** — Successful event creation by a registered user
- **FRS-1.2.1** (Authenticated publishing)
- **FRS-2.1** (Validation before publishing)
- **FRS-2.1.3** (Publishing blocked if invalid/missing)
- **FRS-2.2.1** (Lifecycle includes “published” state)
- **NFR-07** (Minimal logging)
- **NFR-02** (Update/cancellation visibility time)
- **NFR-06** (Dataset size support)

Mock-up:
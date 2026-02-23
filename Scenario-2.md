## User Profile
- **Name:** Ramazan Kaplan  
- **Background:** A Boğaziçi University student and an active member of the university running club; he is an experienced fast runner.  
## Goal:
- Create a private sprint event with a route from Bebek to Sarıyer.  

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

# Criteria — Scenario Trace in 15 Parts (FRS Mapping)

## Part 1 — The user launches the application.
- **FRU-4.2** — Unregistered users can browse map/list with limited information *(general guest capability in scenario context)*
- **FRS-1.1** (Guest access)
- **FRS-1.3** (Roles & permissions)
- **NFR-08** (Mobile-friendly UI)
- **NFR-03** (HTTPS only)
- **NFR-05** (Low server error rate)


---

## Part 2 — The user selects the **“Create Event”** button.
- **FRU-4.1** — Unregistered users shall not be able to view event detail pages *(access restriction context; they also can’t complete create/publish)*
- **FRU-4.2** — Unregistered users have limited access (cannot create)
- **FRS-1.2.1** (Auth required to publish)
- **FRS-1.3** (Permissions enforced by role)
- **NFR-08** (Mobile-friendly UI)

---

## Part 3 — The system displays a notification indicating that the user must sign up in order to create an event.
- **FRU-1.1** — Registered users can create community events *(implies unregistered cannot complete creation)*
- **FRU-4.2** — Unregistered users limited to browsing (not creation)
- **FRS-1.2.1** (System blocks publishing without authentication)
- **FRS-1.3** (Guest role cannot publish)
- **NFR-08** (Mobile-friendly UI)

---

## Part 4 — The user selects the **“Sign Up”** option.
**Scenario action:** Clicks **Sign Up** button.  
**Matches (FRS):**
- **FRU-1.1** (context) — Event creation is a registered-user capability.
- **FRS-1.2** (Register supported)


---

## Part 5 — The user registers using an email address and a chosen password.  
Additionally, the user provides optional contact information (e.g., phone number and email visibility settings) so that other users can view these details.
- **FRU-5.1.1** — Host profile shows contact information according to privacy settings *(contact info concept appears here)*
- **FRS-1.2** (Register supported)
- **FRS-6.3.3** (Contact info displayed according to privacy settings)
- **NFR-03** (HTTPS only)
- **NFR-09** (Location data minimization)

---

## Part 6 — Upon successful registration, the system redirects the user to the **Log In** page.
- **FRS-1.2** (Sign in flow supported)

---

## Part 7 — The user signs in using the registered email address and password.
- **FRU-1.1** — Enables registered-user event creation capability (context)
- **FRS-1.2** (Sign in supported)
- **FRS-1.2.6** (Authenticated actions tied to the user account)
- **NFR-03** (HTTPS only)

---

## Part 8 — The user navigates the application interface and searches for the **“Create Event”** option in the sidebar.
- **FRU-1.1** — Registered users can create community events
- **FRS-1.3** (Registered user permissions allow event publishing access)
- **NFR-08** (Mobile-friendly UI)

---

## Part 9 — The user accesses the **Create Event** page.
- **FRU-1.1** — Event creation (registered users)
- **FRS-1.3** (Role-based access to publishing UI)
- **NFR-08** (Mobile-friendly UI)

---

## Part 10 — The user completes the event form fields: **Title**, **Description**, **Start Time**, and **Duration**.
- **FRU-1.1.1** — Provide title, description, category, and specify start/end date-time  
- **FRS-2.1** (Validate event data before publishing)
- **FRS-2.1.1** (Mandatory fields include title/description/start time/end time or duration)
- **FRS-2.1.3** (Prevent publishing if mandatory fields missing/invalid)


---

## Part 11 — The user uploads an **Event Image**.
**Scenario action:** Uploads **Event Image**.  
**Matches (FRS):**
- **FRU-1.1.2** — Upload one or more images and display them on event page
- **FRS-2.1.1** (At least one image required)
- **FRS-2.1.3** (Block publishing if missing)
- **NFR-05** (Low server error rate)

---

## Part 12 — The user defines the **Event Path** by entering the start and end points (Bebek → Sarıyer) and verifies the suggested route.
- **FRU-1.1.6** — Specify event location
- **FRU-1.1.6.1** — Specify multiple locations as an ordered route/path *(this step is exactly that)*
- **FRS-2.1.1** (Location name + coordinates required)
- **FRS-8.1** (Multiple locations)
- **FRS-8.1.1** (Primary location for discovery)
- **NFR-09** (Location data minimization):
- **NFR-01** (Search response time)

---

## Part 13 — The user selects an appropriate **Category** for the event, specifying that it is a sprint organized by the Boğaziçi running club.
- **FRU-1.1.1** — Provide category
- **FRU-1.1.5** — Classify event by selecting type from predefined catalog
- **FRS-2.6.1** (Predefined category catalog)
- **FRS-2.6.2** (At least one category required)
- **FRS-2.6.2.1** (Predefined or custom category)

---

## Part 14 — The user sets the event visibility to **Private**.
- **FRU-1.1.4** — Set visibility public or private
- **FRU-1.1.4.1** — Private events visible in map/list but details not accessible to non-host users
- **FRU-4.3** — Private events visible in browse/search, full details not visible to non-host users *(same idea, access-control emphasis)*
- **FRS-3.1** (Public/private visibility)
- **FRS-3.1.3** (Backend-level access control)
- **NFR-04** (Private event protection)

---

## Part 15 — The system creates the event and assigns the lifecycle status **“Published.”**
- **FRU-1.1** — Successful event creation by a registered user
- **FRS-1.2.1** (Authenticated publishing)
- **FRS-2.1** (Validation before publishing)
- **FRS-2.1.3** (Publishing blocked if invalid/missing)
- **FRS-2.2.1** (Lifecycle includes “published” state)
- **NFR-07** (Minimal logging)
- **NFR-02** (Update/cancellation visibility time)
- **NFR-06** (Dataset size support)

## Mock-up:

![Scenerio2_1](https://github.com/user-attachments/assets/a301a23a-abe3-4364-9539-9a0c6d3bc17a)

![Scenerio2_2](https://github.com/user-attachments/assets/ea406e5d-be17-45e1-989f-a501fff56031)

![Scenerio2_3](https://github.com/user-attachments/assets/7a4f4998-9334-4b9f-ba38-c55297d13364)

![Scenerio2_4](https://github.com/user-attachments/assets/691ee372-8de4-4875-8b06-2ade312a2102)

![Scenerio2_5](https://github.com/user-attachments/assets/38355bf2-607c-4185-bc72-767b8e731356)

![Scenerio2_6](https://github.com/user-attachments/assets/2dfd06b4-f132-4b9e-a5d3-581ac4b7c752)

![Scenerio2_7](https://github.com/user-attachments/assets/da9d700b-7fec-4a46-8e34-fe5fa84704b6)

![Scenerio2_8](https://github.com/user-attachments/assets/92df172e-8480-45c4-a896-09dea1aa26ac)

![Scenerio2_9](https://github.com/user-attachments/assets/23c0d52c-0db7-4513-a510-689518f7d0e6)

![Scenerio2_10](https://github.com/user-attachments/assets/91434fed-d265-45ff-8553-fb4672a16e9a)

![Scenerio2_11](https://github.com/user-attachments/assets/53bc20ed-4a85-4161-8001-fb512ebb7e00)

![Scenerio2_12](https://github.com/user-attachments/assets/ab9a2eba-c1f4-4fdf-8267-28f990a82c38)

![Scenerio2_13](https://github.com/user-attachments/assets/f34a41a7-23df-4415-990a-82814de7acb5)
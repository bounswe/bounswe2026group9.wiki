## User Profile
 - Ece Yılmaz(24)/ Student 
 - Lives in İstanbul, regularly discovers weekend activities online. Uses a laptop more than a phone for planning.

## Goals
 - Explore nearby events quickly using the web map view.
 - Filter events happening this weekend.
 - Choose a relevant event and confirm details.
 - Mark attendance (“Going”).
 - Use the comment section to communicate with the other attendees/host

## Pre-Conditions
 - User is already registered in the system.
 - User can log in via Web UI.
 - User has a predefined location saved in the profile (or set previously), so the map can center around it.
 - The event “Bird Watching” in Sarıyer exists, starts at Belgrad Forest on Sunday at XX:00, and has a requirement “Binoculars required”.

## Main Flow
 1. User opens the platform from a desktop browser and logs in via the Web UI.
 2. System shows the map view and lists event pins based on the user’s predefined location.
 3. User opens the filters and selects “This Weekend”.
 4. System updates the map to display only events happening this weekend.
 5. User clicks the map pin for the Bird Watching event in Sarıyer.
 6. System opens the event detail page/panel with location (Belgrad Forest) and start time (Sunday XX:00).
 7. User clicks “I am going to attend.”
 8. System updates the attendance status to “Going” (and reflects it on the event page).
 9. User continues reviewing the event details and later notices the requirements field under the event details: “Binoculars required.”
 10. User scrolls to the comments section.
 11. User writes a comment asking for a binocular recommendation from the host and other attendees.
 12. System posts the comment under the event.

## Criteria
**User Requirements (FRU)**
- **FRU-2.1.** Users shall be able to browse and discover events via a map view and a list view.
- **FRU-2.1.1.** Users shall be able to filter events by criteria including catalog/type, distance, and time/date.
- **FRU-3.1.** Registered users shall be able to view an event details page for public events.
- **FRU-3.1.2.** Users shall be able to interact with other users on the event page.
- **FRU-3.1.2.1.** Users shall be able to comment under an event.

**System Requirements (FRS)**
- **FRS-1.2.** The system shall allow users to register, sign in, and sign out of the platform.
- **FRS-1.2.3.** The system shall require users to be authenticated to comment on events.
- **FRS-1.2.5.** The system shall require users to be authenticated to mark events as going.
- **FRS-4.1.** The system shall provide both map and list views for event discovery.
- **FRS-4.3.** The system shall support filtering.
- **FRS-4.3.2.** The system shall provide quick filters such as “Now,” “Today,” and “Weekend.”
- **FRS-5.2.** The system shall allow registered users to mark an event as Going.
- **FRS-6.1.** The system shall allow registered users to comment on events.
- **FRS-6.2.** The system shall display comments publicly on the event page.
- **FRS-8.3.** The system shall allow hosts to specify required and optional equipment or materials.
- **FRS-8.3.1.** The system shall display equipment requirements on the event details page.

## Mock-up
 - <img width="800" height="600" alt="Blank board - Page 1-2" src="https://github.com/user-attachments/assets/726dfd67-3b26-4f31-b752-a670905a20a8" />
 - <img width="800" height="600" alt="Blank board - Page 1-3" src="https://github.com/user-attachments/assets/e7245db5-1f98-4f56-8a88-92e7d0d9c1fb" />
 - <img width="800" height="600" alt="Blank board - Page 1-4" src="https://github.com/user-attachments/assets/64f3b48a-63a1-4ea9-8b13-12b3a294be82" />
 - <img width="800" height="600" alt="Blank board - Page 1-5" src="https://github.com/user-attachments/assets/b142185a-b560-4a2c-9060-b27773b69c5c" />
 - <img width="800" height="600" alt="Blank board - Page 1-6" src="https://github.com/user-attachments/assets/4a6f5b6f-37ac-401e-9faa-f9f77f32b775" />
 - <img width="800" height="600" alt="Blank board - Page 1-7" src="https://github.com/user-attachments/assets/a202d1ad-9707-4743-bf13-d13c8989120b" />
 - <img width="800" height="600" alt="Blank board - Page 1-8" src="https://github.com/user-attachments/assets/7b718a67-7662-41d8-8d4f-c35297e77268" />
 - <img width="800" height="600" alt="Blank board - Page 1-9" src="https://github.com/user-attachments/assets/5cb4a573-d882-4ee0-92ae-8ba8ad1e26a7" />


# Stakeholder Meeting 2 Notes

**Date:** May 4, 2026
**Time:** 15:00 – 16:00
**Location:** Online (Zoom) / Boğaziçi University
**Attendees:**
* **Customer/Stakeholder:** Ahmetcan Gürbüz
* **Group 9 Members:** Can Emir Bora, Faik İhsan Südüpak, Muhittin Köybaşı, Battal Yılmaz, İbrahim Fırat Yoğurtçu, Mustafa Koyuncu

---

## 📝 Agenda
1. Reviewing progress on core event features and gathering feedback.
2. Clarifying the host rating and review system.
3. Discussing event discovery and personalised recommendations.
4. Defining attendance tracking and check-in behaviour.
5. Agreeing on notification preferences and delivery expectations.

---

## 💬 Q&A and Elicitation

**Q1 (Group 9):** We are planning a host rating and review system where attendees can leave a star rating and a written review after an event ends. Should reviews be moderated, or should they go live immediately?
**Customer:** They should go live immediately — I don't want friction for the reviewer. But the host should be able to flag a review as abusive, and a simple reporting mechanism should exist. I don't want a full moderation queue; community-driven flagging is enough.

**Q2 (Group 9):** Should a user be able to rate a host even if they only attended one event, or should there be a minimum attendance history before they can leave a review?
**Customer:** One event is enough. If someone attended and the event ended, they earned the right to leave a review. Requiring a history would discourage honest early feedback. The important thing is that only verified attendees — people who actually joined — can rate.

**Q3 (Group 9):** We are working on a "Suggested for You" feature that recommends events based on the categories a user has attended before. How important is personalisation relative to simple chronological browsing?
**Customer:** Very important. The chronological list gets overwhelming fast in a city like Istanbul. I want the default view to surface relevant events rather than just the newest ones. That said, users should always be able to switch to a plain list if they prefer — personalisation should never feel like a cage.

**Q4 (Group 9):** For multi-stop event itineraries, should each stop be shown on the map as a separate pin, or should the route be displayed as a path?
**Customer:** A path connecting the stops would be ideal — it immediately communicates that this is a journey, not a single location. Each stop should still be tappable to see its name and scheduled arrival time. If a path is too complex to implement for the milestone, individual numbered pins are a fine fallback.

**Q5 (Group 9):** We are building a QR-based check-in system where the host scans the attendee's QR code at the venue. Should the QR be reusable across events, or unique per event?
**Customer:** It must be unique per event — ideally signed per attendee and event pair. I don't want someone screenshotting another user's QR and reusing it. Security here matters because for private events, check-in is the last line of access control.

**Q6 (Group 9):** Regarding notifications — should users be able to control which types of notifications they receive, or is a single on/off toggle sufficient?
**Customer:** Granular control is better. At minimum I'd want separate toggles for event reminders, access request updates, and host activity. Some users will want all of them; others only care about events they've already joined. A single on/off would frustrate the second group.

**Q7 (Group 9):** Should attendee profiles be visible to hosts and other attendees, or should they remain private by default?
**Customer:** Profiles should be viewable — that's part of what makes the platform social. A host deciding whether to approve an access request to a private event needs to be able to check who the person is. Default to public profiles, but let users hide specific fields like their email or phone number.

---

## 🎯 Action Items & Key Takeaways
* **Reviews Go Live Immediately:** No pre-moderation queue; implement a flag/report mechanism for abusive content instead.
* **Attendance-Gated Reviews:** Only users with a confirmed attendance on an ended event may submit a rating or review for that host.
* **Personalisation as Default, Not Mandatory:** Suggested for You should be the default discovery mode but must be easy to exit in favour of a plain list.
* **Itinerary on Map:** Render multi-stop itineraries as a connected path; numbered pins are acceptable as a fallback.
* **Per-Event QR Tokens:** QR codes must be scoped and signed per (event, attendee) pair and must not be reusable.
* **Granular Notification Settings:** Implement separate toggles for at least three notification categories: reminders, access updates, and host activity.
* **Public Profiles by Default:** Allow field-level visibility controls (email, phone) rather than a blanket private/public toggle.

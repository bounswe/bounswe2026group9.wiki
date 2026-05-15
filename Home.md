# 🗺️ Social Event Mapper

**CMPE 354 – Software Engineering | Boğaziçi University | Spring 2026 | Group 9**

Welcome to the **Social Event Mapper** Wiki! This platform is an interactive, map-based event discovery system designed to support urban social life by connecting communities and increasing accessibility to social gatherings of all kinds.

---

## [🚀 MVP Milestone Deliverables (Release 0.1.0-alpha)](https://github.com/bounswe/bounswe2026group9/wiki/MVP-Milestone-Deliverables)
## [🚀 Final Milestone Deliverables (Official Release 1.0.0)](https://github.com/bounswe/bounswe2026group9/wiki/Final-Milestone-Deliverables)


---

## 🌐 Project Overview

**Domain:** Event Discovery & Urban Social Life

The system enables users to discover nearby social events in real time and allows event organizers to publish and manage event information. We aim to build an open platform where every individual can create their own events—from concerts and workshops to private parties and neighborhood gatherings.

**Bridging Effect:** The platform bridges the gap between event organizers and individuals seeking social participation. It promotes inclusivity by enabling access across different communities and urban environments.

---

## 🎯 Core Features & 🛠️ Technical Landscape

<table>
<tr>
<td width="50%" valign="top">

### Objectives
- **Interactive Discovery:** Real-time map and list interface with personalised "Suggested for You" filtering and similar-event recommendations.
- **Event Management:** Enable hosts to publish, update, and cancel events; define multi-location itineraries; manage attendees via QR code check-in and attendee roster.
- **Advanced Search:** Multi-select category filter, accessibility feature filter, distance sort, date/time range, and quick filters (Today, This Week, Upcoming).
- **Visibility Control:** Support for both public and private events with token-based invite links and access request flows.
- **Standards Compliance:** WCAG 2.1 accessibility, Schema.org/JSON-LD structured data, OpenAPI 3.1 API documentation, RFC 3339 datetimes, GeoJSON geographic data.

</td>
<td width="50%" valign="top">

### Technical Challenges
- **Complex Queries:** Geospatial-temporal querying, distance-based search, attendance-history similarity scoring, and personalised event ranking.
- **Real-time Handling:** Managing live updates, sudden cancellations, and event recommendation notification delivery.
- **Security:** Backend-enforced private event access control, rate limiting, security headers, and QR token generation with expiry validation.
- **Deployment:** Deployed on Azure Container Apps with Dockerised services, path-based CI/CD pipelines, and automated test suites for all three platforms (backend, web, mobile).

</td>
</tr>
</table>

---

## 👥 Team Members

<table>
  <tr>
    <td align="center">
      <img width="250" height="1" /><br>
      <a href="./Can-Emir-Bora"><b>Can Emir Bora</b></a>
    </td>
    <td align="center">
      <img width="250" height="1" /><br>
      <a href="./Faik-%C4%B0hsan-S%C3%BCd%C3%BCpak"><b>Faik İhsan Südüpak</b></a>
    </td>
    <td align="center">
      <img width="250" height="1" /><br>
      <a href="./%C4%B0brahim-F%C4%B1rat-Yo%C4%9Furt%C3%A7u"><b>İbrahim Fırat Yoğurtçu</b></a>
    </td>
  </tr>
  <tr>
    <td align="center"><a href="./Muhittin-K%C3%B6yba%C8%99%C4%B1"><b>Muhittin Köybaşı</b></a></td>
    <td align="center"><a href="./Battal-Hazar"><b>Battal Hazar</b></a></td>
    <td align="center"><a href="./Mustafa-Koyuncu"><b>Mustafa Koyuncu</b></a></td>
  </tr>
</table>

---

![179082aa-f54b-4523-a3a0-7a2c3d546959](https://github.com/user-attachments/assets/3854ff61-8341-4eeb-a6b2-ff2239d18170)




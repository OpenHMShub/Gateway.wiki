# Overview

WinterShelterPortal (WSP) is a secure, web-based application built using Ignition Perspective, designed for congregations and partner organizations participating in the Room In The Inn initiative.

Each organization uses the portal to register, configure, and manage its own shelter offerings — including bed availability, scheduling, and guest information.

WSP provides a simple, mobile-friendly interface for viewing real-time shelter availability across all participating organizations.
Access is granted by an administrator via email invitation.

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

🔹 Main Tabs: TODO

* Registration – Allows organizations to sign up or update shelter details, including contact info, shelter location, and capacity.

* Schedule – Manage shelter availability by setting dates, times, and the number of beds offered.

* Support – Create and submit support tickets directly to the RITI administration for assistance or issue reporting.

* FAQ -  Provides answers to common questions about using the portal and participating in the Winter Shelter program.

***
***
***

## Registration

![Screenshot 2025-04-17 095140](https://github.com/user-attachments/assets/ef16d0b2-9db3-45aa-ae95-eadfaa993374)

The Registration tab provides the administrator with a way to record new fee information through a five-step process.

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:**
*  (WinterShelterPortal) `WinterShelter/Detail/Congregation_Detail` 
*  (Global) `WinterShelterGlobal/Registration/Detail/RegistrationDetail`

**Main Functions:**

* Register new shelter locations and contact details

* Input bed capacity and available resources

* Specify shelter operating dates and times

* Add or update any applicable fees

* Review and confirm submitted registration data

**Database:**

* Tables accessed by the view: `shelter`

* Stored procedures or named queries:

* 1. (Global) `"WinterShelterGlobal/Registration/updateShelterCongregation"`

* 2. (Global) `"WinterShelterGlobal/Registration/updateShelterSeasonal"`

* 3. (Global) `"WinterShelterGlobal/Registration/InsertCongregationLog"`

* 4. (Global) WinterShelterGlobal/Registration/Detail/RegistrationDetail/Buttons/NextButton onActionPerformed* param insertQ 

***

## Schedule

![Screenshot 2025-04-17 095322](https://github.com/user-attachments/assets/a0bfd948-8875-4bb2-b621-b60e1a2353f9)

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:** (Global) `WinterShelterGlobal/Detail/Tabs/Detail_Schedule` / 

**Main Functions:**

* Register new shelter locations and contact details

* Input bed capacity and available resources

* Specify shelter operating dates and times

* Add or update any applicable fees

* Review and confirm submitted registration data

**Database:**

* **Tables accessed by the view:**

* 1. `shelter.ScheduleParticipant;`

* 2. `participant.HistoryDashboard;`

* 3. `shelter.LocationSeasonal;`

* **Stored procedures or named queries:**

* 1. (Global) `"Calendar/GetEvents"`

* 2. (Global) `"WinterShelterGlobal/Schedule"`

***

## Winter Shelter Portal - Support

![Screenshot 2025-04-17 095452](https://github.com/user-attachments/assets/5676d93a-2968-459a-8f26-fce5b174effc)

The Support tab enables administrators to manage and process shelter-related requests (tickets).

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:** (Global) `WinterShelterGlobal/Support/Detail/Details_Support`

**Main Functions:**

* Submit new support tickets to RITI administrators

* Track the status of existing tickets

* View responses and updates from the support team

***

## Winter Shelter Portal - FAQ

![image](https://github.com/user-attachments/assets/30fd52ab-29e4-4ae3-a62e-78a7a0258c80)

The FAQ tab offers responses to common questions and relevant contact information.

**Page Overview:**

**Parth:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail`

**Ignition Designer Path:** (Global) `WinterShelterGlobal/Detail/Tabs/Detail_FAQ`

**Main Functions:**

* download a report

* responses to common questions and relevant contact information


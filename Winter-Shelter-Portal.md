# Overview

WinterShelterPortal (WSP) is a secure, web-based application built using Ignition Perspective, designed for congregations and partner organizations participating in the Room In The Inn initiative.

Each organization uses the portal to register, configure, and manage its own shelter offerings — including bed availability, scheduling, and guest information.

WSP provides a simple, mobile-friendly interface for viewing real-time shelter availability across all participating organizations.
Access is granted by an administrator via email invitation.

![Screenshot 2025-04-16 092930](https://github.com/user-attachments/assets/843fd217-16ce-4236-b2eb-99924decf848)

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

![Screenshot 2025-04-16 095347](https://github.com/user-attachments/assets/de02a6f2-71b8-43e1-acb2-4f5fcb96072f)

The Registration tab provides the administrator with a way to record new fee information through a five-step process.

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:** (WinterShelterPortal) `WinterShelter/Detail/Congregation_Detail` / (Global) `WinterShelterGlobal/Registration/Detail/RegistrationDetail`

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

![Screenshot 2025-04-16 095509](https://github.com/user-attachments/assets/32a754be-afd2-44f7-bb66-b149707d88ed)

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:** (Global) `WinterShelterGlobal/Detail/Tabs/Detail_Schedule` / 

**Main Functions:**

* Register new shelter locations and contact details

* Input bed capacity and available resources

* Specify shelter operating dates and times

* Add or update any applicable fees

* Review and confirm submitted registration data

**Database:**

* Tables accessed by the view: `shelter.ScheduleParticipant; participant.HistoryDashboard; shelter.LocationSeasonal;`

* Stored procedures or named queries:

* 1. (Global) `"Calendar/GetEvents"`

* 2. (Global) `"WinterShelterGlobal/Schedule"`

***

## Winter Shelter Portal - Support

![Screenshot 2025-04-16 095509](https://github.com/user-attachments/assets/5cb49ead-4907-4ead-9d08-c1dc868ead21)

The Support tab enables administrators to manage and process shelter-related requests (tickets).

**Path:** `/data/perspective/client/WinterShelterPortal/WinterShelter/Congregations/Detail/:locationId/:backID/:tab_id`

**Ignition Designer Path:** (Global) `WinterShelterGlobal/Support/Detail/Details_Support`

**Main Functions:**

* Submit new support tickets to RITI administrators

* Track the status of existing tickets

* View responses and updates from the support team

***

## Winter Shelter Portal - FAQ

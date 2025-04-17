**Discovery** is the mobile version of the project, designed for quick access to important information directly from a phone. The app allows users to view data stored in the database without requiring authentication.

Path: /data/perspective/client/WinterShelterPortal/Discovery

🔹 Main Tabs: 

* Participants – view registered participants and their details.

* Winter Shelters – browse available winter shelters.

* Providers – see provider info including contacts and addresses.

* Optimized for mobile devices and accessible via browser.

![](https://github.com/user-attachments/assets/e1c60d4e-a0fd-4b95-b5de-c1ba2437101d.png) 
![image](https://github.com/user-attachments/assets/ad6dea6d-70c5-4f6b-a371-e709f8e26b48)
![image](https://github.com/user-attachments/assets/dde4eda6-8af7-4952-a1e2-08f180d62688)

**Available Tabs and Data Sources:** TODO

[Participants

[Participants Detail

[Winter Shelter Page

[Winter Shelter Detail

[Providers

[Providers Detail

***

## Participants

![image](https://github.com/user-attachments/assets/41503f3b-2cd7-42ba-8247-4f40be5a2d4a)

The Participants page is accessible via the Participants button in the bottom menu. It allows users to view a list of all participants registered in the system.

**Parth:** `/data/perspective/client/Discovery/`

**Ignition Designer Path:** `Participants/Dashboard/Participant_Dashboard`

**Main Functions:**

* Display a list of all participants.

* See Detail Information about Partitipants

**Database:**

* Tables accessed by the view: `humans.Human; participant.Participant`

* Stored procedures or named queries:

* 1. `“Participants/Dashboard/ParticipantsDashboardSelect“`

***

### Participants Detail

![image](https://github.com/user-attachments/assets/5f4a6a03-8381-428b-ae44-36642c597a4f)

The Participants Detail page is accessible by clicking on a selected participant from the Participants page. This page provides detailed information about the selected participant, including their case notes and service records.

**Parth: **`/data/perspective/client/Discovery/Participants/Detail/{participantId}`

**Ignition Designer Path:** (Discovery) `Participants/Detail/Participant_Detail`

**Main Functions:**

* Display detailed information about the selected participant.

* Show 'Case Notes' related to the participant.

* Display 'Services' records associated with the participant.

**Database:**

* Tables accessed by the view:

* 1. `humans.Human; `

* 2. `participant.Participant;`

* 3. `participant.CaseNotes;`

* 4. `participant.Services;`

* Stored procedures or named queries:

* 1. `“Participants/Personal/PersonalDetailSelect“`

* 2. `“Participants/CaseNotes/CaseNotesDetailSelect“`

* 3. `“Participants/Services/ServicesDetailSelect“`

***

## Winter Shelter

![image](https://github.com/user-attachments/assets/29ca418d-750f-47e3-a67f-08915fb322cf)

The Winter Shelter page is accessible via the Winter button in the bottom menu. It allows users to view a list of all congregations registered in the system.

**Parth:** `/data/perspective/client/Discovery`

**Ignition Designer Path:** `WinterShelter/Dashboard/WinterShelter_Dashboard`

**Main Functions:**

* Display a list of all congregations

* See Detail Information about Shelters

**Database:**

* Tables accessed by the view: 

* 1. `shelter.Location; `

* 2. `Organization.Congregation`

* Stored procedures or named queries:

* 1. `“WinterShelterGlobal/Dashboard/Registrations“ `

***

### Winter Shelter Detail

![image](https://github.com/user-attachments/assets/9fe82586-c54a-446e-a066-d7763e4b490a)

The Winter Shelter Detail pag is accessible by clicking on a selected congragation from WINTER page. This page provides detailed information about the selected congregationn

**Parth:** `/WinterShelter/Congregations/Detail/:locationId`

**Ignition Designer Path:** `WinterShelter/Detail/WinterShelter_Detail`

**Main Functions:**

* Detail Information about Selected Congregationn

**Database:**

* Tables accessed by the view: 

* 1. `shelter.Location; `

* 2. `organization.Congregation `

***

## Providers

![image](https://github.com/user-attachments/assets/535e6c43-e62a-447f-a572-51b509b8c0ad)

The Provider page is accessible via the Proviers button in the bottom menu. It allows users to view a list of all providers registered in the system.

**Parth: **`/data/perspective/client/Discovery/Providers`

**Ignition Designer Path:** `Providers/Dashboard/Provider_Dashboard`

**Main Functions:**

* Display a list of all Proviers.

* See Detail Information about Proviers 

**Database:**

* Tables accessed by the view: `organization.Provider `

***

### Providers Detail

![image](https://github.com/user-attachments/assets/c0a05cf7-ee81-40ae-bb14-d47f7fdf18e1)

The Providers Detail page is accessible by clicking on a selected provider from the Providers page. This page provides detailed information about the selected provider.

**Parth:** `/data/perspective/client/Discovery/Providers/Detail/:trackID/:tab_id`

**Ignition Designer Path:** `Providers/Detail/Provider_Detail`

**Main Functions:**

* Display Detail Information about Provider

**Database:**

* Tables accessed by the view: `organization.Provider `

* Stored procedures or named queries:

* 1. view `“Providers/Preview/Cards/Preview”`

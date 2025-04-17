# RITI
```mermaid
classDiagram
direction BT
class APICalls {
   varchar(100) url
   datetime timestamp
   int status_code
   int id
}
class ActivityLog {
   int locationId
   varchar(250) activityType
   varchar(1000) activityDescription
   datetime timeCreated
   int referenceId
   int id
}
class ApplicantStatus {
   int employerId
   int participantId
   nvarchar(50) position
   datetime appliedDate
   datetime interviewedDate
   datetime hiredDate
   bit hiredState
   nvarchar(500) appliedComment
   nvarchar(500) interviewedComment
   nvarchar(500) hiredComment
   datetime timeCreated
   datetime timeRetired
   int id
}
class Attendance_KPI_PreviousSeason {
   int seasonId
   int active_Congregations
   int active_Participants
   int totalBeds
   int nov_attendance
   int dec_attendance
   int jan_attendance
   int feb_attendance
   int march_attendance
   int id
}
class AuditLog {
   int reservationId
   int bedLogId
   varchar(250) action
   datetime actionTime
   int employeeId
   varchar(250) userName
   int bedId
   int participantId
   int id
}
class AutomatedTaskRules {
   int automatedTaskId
   int RuleNumber
   varchar(500) entryCriterialLabel
   int entryCriteriaTime
   varchar(100) entryCriteriaTimeUnits
   int taskDueDateTime
   varchar(100) taskDueDateTimeUnints
   varchar(500) taskSubject
   int taskType
   varchar(500) taskNotes
   datetime timeCreated
   datetime timeRetired
   int taskPriority
   int id
}
class AutomatedTaskType {
   nvarchar(500) type
   datetime timeCreated
   datetime timeRetired
   bit isActive
   nvarchar(500) description
   int id
}
class Bed {
   int roomId
   datetime timeCreated
   datetime timeRetired
   nvarchar(50) bedName
   int id
}
class BedLog {
   int bedId
   int participantId
   datetime eventStart
   datetime eventEnd
   int exitDestinationId
   int reservationId
   int exit_ProviderId
   int id
}
class BusinessDescription {
   varchar(300) BusinessDescription
   int BusinessDescriptionID
}
class CalendarEvents {
   int calendarId
   int breezeId
   varchar(200) name
   datetime2 startDate
   datetime2 endDate
   varchar(200) description
   int duration
   int id
}
class CalendarEventsPointCounts {
   varchar(200) name
   int points
   int id
}
class CampusStore {
   int ParticipantId
   int Category
   int TransactionPoints
   int TotalPoints
   datetime timeCreated
   varchar(50) Notes
   datetime eventDate
   int id
}
class CampusStoreCategory {
   varchar(200) Name
   bit CanAdd
   bit CanDeduct
   int Id
}
class CaseManager {
   int EmployeeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class CaseNoteType {
   varchar(100) CaseNoteTypeName
   varchar(300) CaseNoteTypeNameDescription
   datetime timeCreated
   int id
}
class CaseNotes {
   int participantId
   int employeeId
   bit HMIS
   varchar(max) Note
   datetime timeCreated
   varchar(60) userName
   datetime noteDate
   datetime startTime
   datetime endTime
   int taskId
   varchar(200) notifyStaffId
   int id
}
class CaseNotesDashboard {
   int noteId
   int participantId
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date noteDate
   bit HMIS
   nvarchar(4000) CaseNoteTypeID
   varchar(8000) CaseNoteTypeName
   varchar(max) Note
   int employeeId
   varchar(152) employeeName
   datetime startTime
   datetime endTime
   varchar(200) notifyStaffId
}
class CaseNotesEditLog {
   int participantId
   datetime actionDate
   int actionBy
   varchar(50) action
   int caseNoteId
   datetime oldStartTime
   datetime oldEndTime
   datetime newStartTime
   datetime newEndTime
   varchar(250) userName
   int id
}
class CaseNotesServices {
   int CaseNotesId
   int ServicesId
   datetime timeCreated
   int id
}
class CaseNotesTypes {
   int CaseNotesId
   int CaseNoteTypeID
   datetime timeCreated
   int id
}
class ChronicHomelssHistory {
   int ParticipantID
   bit chronicHomeless
   date chronicHomelessDate
   datetime timeCreated
   int id
}
class ColdWeatherReportData {
   nvarchar(200) month
   int year
   datetime monthDate
   varchar(10) dayOfWeek
   int ghBeds
   int ghUtilization
   int congregationalBeds
   int congregationalBedsUtilization
   int totalBedsCapacityRITI
   int totalBedsUtilizedRITI
   int addedBeds
   int unUtilizedBeds
   varchar(500) notes
   bit isCold
   int overflowShelter
   int id
}
class ColdWeatherReportSettings {
   nvarchar(200) settingName
   int settingValue
   int id
}
class CommunicationType {
   varchar(30) communicationTypeName
   varchar(200) communicationTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class CommunityPartner {
   int providerId
   varchar(2000) services
   datetime timeCreated
   datetime timeRetired
   int id
}
class Congregation {
   int providerId
   int breezeId
   datetime timeCreated
   datetime timeRetired
   varchar(3000) notes
   varchar(300) leader
   varchar(30) username
   varchar(10) hostingSince
   int id
}
class CongregationLog {
   int locationId
   datetime actionDate
   int actionBy
   varchar(50) action
   varchar(500) actionFields
   varchar(250) userName
   int id
}
class Coordinator {
   int humanId
   int locationId
   bit isPrimary
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class CurrentReservations {
   int participant_id
   varchar(50) facility_name
   int facilty_id
   int room_id
   varchar(30) room_name
   int bed_id
   nvarchar(50) bed_name
   datetime reservation_created
   datetime reservation_completed
   datetime start_date
   datetime end_date
}
class CurrentShelter {
   int participant_id
   varchar(50) facility_name
   int facilty_id
   int room_id
   varchar(30) room_name
   int bed_id
   nvarchar(50) bed_name
   datetime last_check_in
   datetime last_check_out
}
class Dashboard {
   int ID
   bit Suspension
   bit fullRegistration
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date BirthDate
   int Age
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   int VeteranId
   varchar(30) Veteran
   datetime timeCreated
   int isActive
   datetime LastRegistration
   datetime2 LastAction
   int shelterId
   varchar(50) shelter
   int reservation
}
class DisabilityType {
   varchar(30) disabilityTypeName
   varchar(200) disabilityTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class DobQuality {
   varchar(60) dobQualityName
   varchar(200) dobQualityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class DrugScreenDashboard {
   int id
   int participantID
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date testDate
   date entryDate
   int drugScreenReasonId
   varchar(60) DrugScreenReasonName
   int drugScreenTypeId
   varchar(30) drugScreenTypeName
   bit passed
   varchar(500) comments
   int enteredById
   varchar(152) enteredByName
   int administerdById
   varchar(152) administeredByName
}
class DrugScreenLog {
   int employeeId
   int participantId
   int drugScreenTypeId
   int providerId
   bit passed
   varchar(30) score
   varchar(30) gradeLevel
   varchar(500) comments
   datetime timeCreated
   datetime TestDate
   int drugscreenreasonid
   varchar(60) userName
   int id
}
class DrugScreenReason {
   varchar(60) DrugScreenReasonName
   varchar(100) DrugScreenReasonDescription
   datetime timeCreated
   int id
}
class DrugScreenType {
   varchar(30) drugScreenTypeName
   varchar(500) drugScreenTypeDescription
   datetime timeCreated
   int id
}
class EmergencyContactType {
   varchar(30) emergencyContactTypeName
   varchar(200) emergencyContactTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Employee {
   int humanId
   varchar(10) ctid
   varchar(60) jobTitle
   varchar(60) username
   bit isFacilitator
   datetime timeCreated
   datetime timeRetired
   datetime timeUpdated
   bit assignments
   int id
}
class EmployerAction_FV {
   varchar(80) Employer
   varchar(30) Job
   varchar(500) Participant Status
   varchar(2000) notes
   varchar(101) Participant Name
   datetime jobTimeCreated
   datetime jobParticipantTimeCreated
   datetime statusTimeCreated
   int employerID
}
class EmployerContacts {
   int employerId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class EmployerNew {
   varchar(80) Employer Name
   varchar(80) street
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(500) website
   datetime timeCreated
   datetime timeRetired
   int BusinessDescriptionID
   int id
}
class EmployerNewQualifier {
   int EmployerNewId
   int QualifierId
   datetime timeCreated
   int id
}
class EmployerNotes {
   int employerId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}
class Enrollments {
   int particpantId
   int programId
   int id
}
class Ethnicity {
   varchar(30) ethnicityName
   varchar(200) ethnicityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventAttendance {
   int eventId
   int humanId
   datetime2 checkin
   datetime2 checkout
   varchar(100) autonote
   int id
}
class EventAttendance {
   int participantId
   int scheduleId
   datetime2 checkin
   datetime2 checkout
   varchar(100) autonote
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventAttendeeCategories {
   varchar(200) name
   bit isActive
   int id
}
class EventCategories {
   varchar(200) name
   varchar(10) color
   bit isActive
   int id
}
class EventClosedDays {
   date blockedDay
   int id
}
class EventFrequencyType {
   varchar(30) frequencyType
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventLocations {
   varchar(200) name
   int id
}
class EventLocationsAliases {
   varchar(10) locationAlias
   varchar(200) locationName
   int id
}
class EventNotes {
   int eventId
   varchar(5000) note
   datetime timeCreated
   varchar(200) userName
   int id
}
class EventSchedule {
   int eventId
   int day
   int year
   nvarchar(200) month
   varchar(3000) notes
   datetime timeCreated
   datetime timeUpdated
   datetime timeCancelled
   datetime timeRetired
   datetime startsOn
   datetime endsOn
   int duration
   int locationId
   int points
   varchar(400) description
   int id
}
class EventSelectedAttendeeCategories {
   int attendeeCategoryId
   int eventId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventSelectedFacilitators {
   int facilitatorHumanId
   int eventId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventSheduleSelectedFacilitators {
   int facilitatorHumanId
   int scheduleId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventWeeklyScheduleNote {
   varchar(5000) time
   datetime date
   int locationId
   varchar(5000) note
   datetime timeCreated
   int id
}
class Events {
   int categoryId
   varchar(200) name
   datetime startsOn
   datetime endsOn
   bit allDayEvent
   varchar(200) description
   int repeatFrequencyTypeId
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   datetime timeCreated
   datetime timeRetired
   int points
   int facilitatorEmployeeId
   bit IsEventRepeat
   datetime repeatDateUntil
   tinyint scheduledWeekdays
   int duration_hours
   int locationId
   int id
}
class ExitDestination {
   varchar(500) destinationName
   varchar(500) destinationDescription
   int destinationTypeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class ExitDestinationType {
   varchar(100) destinationTypeName
   datetime timeCreated
   datetime timeRetired
   int id
}
class Facility {
   varchar(50) facilityName
   varchar(500) facilityDescription
   int facilityTypeId
   varchar(30) street
   varchar(30) city
   varchar(30) state
   int zipCode
   int beds
   int rooms
   varchar(30) phone
   varchar(30) email
   datetime timeCreated
   datetime timeRetired
   bit allResidential
   int id
}
class FacilityAssociatedPrograms {
   int id
   int facilityId
   int associatedProgramId
   datetime timeCreated
   datetime timeRetired
}
class FacilityLayout {
   int facilityId
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}
class FacilityType {
   varchar(50) facilityTypeName
   datetime timeCreated
   datetime timeRetired
   int id
}
class Family {
   varchar(100) surname
   datetime timeCreated
   int id
}
class Frequency {
   int locationId
   int frequencyTypeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class FrequencyType {
   varchar(30) frequencyType
   datetime timeCreated
   datetime timeRetired
   int id
}
class Gender {
   varchar(50) genderName
   varchar(200) genderDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Gender {
   nvarchar(50) genderAccepted
   int id
}
class GlobalLayout {
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}
class GroupMembership {
   int human_id
   varchar(25) breezeId
   varchar(50) first_name
   varchar(50) middle_name
   varchar(50) last_name
   varchar(30) suffix
   varchar(50) nick_name
   varchar(11) ssn
   int gender_id
   varchar(50) gender
   date dob
   int race_id
   varchar(60) race
   int disability_id
   varchar(30) disability
   int veteran_id
   varchar(30) veteran
   int participant_id
   datetime participant_retired
   int employee_id
   datetime employee_retired
   int volunteer_id
   datetime volunteer_retired
}
class HistoryDashboard {
   int ID
   bit Suspension
   bit fullRegistration
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date BirthDate
   int Age
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   int VeteranId
   varchar(30) Veteran
   datetime timeCreated
   int isActive
   datetime LastRegistration
   datetime2 LastAction
   int shelterId
   varchar(50) shelter
   int reservation
}
class HohRelationship {
   varchar(30) hohRelationshipName
   varchar(200) hohRelationshipDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class HopeUDashboard {
   nvarchar(200) month
   int day
   int year
   int generalPopBreakfast
   int generalPopLunch
   int cafeMWF
   int weekendSnackBags
   int snackPacks
   int morningCensus
   int dayCensus
   int showers
   int laundry
   int mailCheckRITI
   int morningNews
   int noOfClasses
   int classAttendance
   int inPersonStore
   int navigationService
   int footClinic
   bit isClosed
   bit isWeekend
   nvarchar(200) notes
   datetime date
   int navigationPhoneAccess
   int showersMissed
   int mailMissed
   int laundryMissed
   int phoneComputerAccessMissed
   bit isRecuperativeCareFull
   int recuperativeCareOccupancy
   int id
}
class HopeUDashboardMonthlyData {
   nvarchar(200) month
   int year
   datetime startDate
   int stateID
   int bithCertificate
   int travlersAid
   int legalClinic
   int vaccineClinic
   int housedESG
   int busPassesTotal
   int day_31
   int day_7
   int all_Day
   int ride_1
   int id
}
class HostLocationType {
   varchar(30) HostLocationType
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMore {
   nvarchar(30) HostMoreOption
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMoreLocation {
   int locationId
   int seasonId
   int hostMoreId
   int id
}
class Housing {
   int providerId
   varchar(30) facilityName
   varchar(30) street
   varchar(30) city
   varchar(20) state
   int zipCode
   int beds
   int rooms
   datetime timeCreated
   datetime timeRetired
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class IncidentAttendeeLog {
   int incidentLogId
   int incidentAttendeeTypeId
   int humanId
   datetime timeCreated
   int id
}
class IncidentAttendeeType {
   varchar(30) incidentAttendeeTypeName
   varchar(500) incidentAttendeeTypeDescription
   datetime timeCreated
   int id
}
class IncidentDashboard {
   int id
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date incidentDate
   varchar(30) incidentName
   int IncidentLocationTypeID
   varchar(100) incidentLocationTypeName
   varchar(max) incidentDescription
   bit physicalInjury
   bit propertyDamage
   bit suspension
   datetime timeCreated
}
class IncidentLocationType {
   varchar(100) incidentLocationTypeName
   varchar(500) incidentLocationTypeDescription
   datetime timeCreated
   int id
}
class IncidentLog {
   int employeeId
   varchar(30) incidentName
   varchar(max) incidentDescription
   varchar(500) incidentLocationDescription
   bit physicalInjury
   bit propertyDamage
   bit barParticipant
   datetime incidentDate
   datetime timeCreated
   int ParticipantID
   varchar(60) userName
   int IncidentLocationTypeID
   int id
}
class IncidentLogType {
   int IncidentLogId
   int IncidentTypeId
   datetime timeCreated
   int id
}
class IncidentType {
   varchar(70) incidentTypeName
   varchar(500) incidentTypeDescription
   datetime timeCreated
   int id
}
class Insurance {
   int providerId
   varchar(2000) services
   datetime timeCreated
   datetime timeRetired
   int id
}
class InsuranceType {
   varchar(200) TypeName
   varchar(500) TypeDescription
   datetime timeCreated
   int id
}
class Job {
   int employerId
   varchar(30) jobName
   varchar(5000) jobDescription
   bit jobTypeStatus
   bit isHiring
   varchar(3000) jobLocation
   datetime timeCreated
   datetime timeRetired
   datetime expectedStartDate
   datetime expectedEndDate
   int id
}
class JobParticipant {
   int participantId
   int jobId
   datetime timeCreated
   datetime timeRetired
   int id
}
class JobParticipantStatus {
   int jobParticipantId
   varchar(500) status
   datetime timeCreated
   datetime timeRetired
   varchar(2000) notes
   int id
}
class JobQualifier {
   int jobId
   bit requiresDrugScreen
   bit isFelonyFriendly
   bit isSexOffenderFriendly
   bit requiresUniform
   bit requiresExperience
   bit requiresPriorExperience
   bit requiresWorkLicense
   bit requiresDriversLicense
   bit requiresEducation
   bit requiresBackgroundCheck
   bit isSkilledLaborPosition
   bit addressRequired
   bit internetRequired
   varchar(5000) notes
   datetime timeCreated
   datetime timeRetired
   int id
}
class LastActivity {
   int participant_id
   datetime2 last_activity
}
class LawEnforcement {
   int providerId
   varchar(2000) services
   varchar(500) areaGoverned
   datetime timeCreated
   datetime timeRetired
   int id
}
class Location {
   int congregationId
   bit hostLocal
   varchar(100) locationName
   nvarchar(70) addressLine1
   nvarchar(70) addressLine2
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationNotes {
   int locationId
   varchar(1000) note
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationRegistrationDetails {
   int locationId
   int seasonId
   int genderId
   int transportTypeId
   int transportCapacity
   int frequencyTypeId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(3000) scheduleDaysOfTheYear
   varchar(80) congregationStreet
   varchar(80) congregationStreet2
   varchar(80) congregationCity
   varchar(80) congregationState
   int congregationZip
   varchar(80) congregationPhone
   int congregationProviderId
   varchar(80) hostLocationStreet
   varchar(80) hostLocationStreet2
   varchar(80) hostLocationCity
   varchar(80) hostLocationState
   int hostLocationZip
   bit hostLocal
   int primaryCoordHumanId
   varchar(5000) primaryCoordNotes
   varchar(40) primaryCoordPrefCommunication
   int secondaryCoordHumanId
   varchar(5000) secondaryCoordNotes
   varchar(40) secondaryCoordPrefCommunication
   varchar(3000) hostMoreIds
   varchar(10) pickupTime
   int id
}
class LocationSeasonal {
   int locationId
   int seasonId
   int genderId
   int transportId
   int frequencyId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   datetime timeRetired
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(10) pickupTime
   datetime BedsCapacityVsAllotmentEmail
   datetime IncompleteRegistrationEmail
   int id
}
class Medical {
   int providerId
   varchar(2000) services
   int physicians
   int nurses
   datetime timeCreated
   datetime timeRetired
   int id
}
class MedicationBinsLog {
   varchar(50) location
   int shelterId
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   datetime disposedOn
   int disposedByStaffEmployeeId
   varchar(500) selectedMedications
   int id
}
class MedicationBinsMaster {
   varchar(50) BinLocation
   int BinNumber
   int id
}
class Medications {
   varchar(500) name
   datetime timeRetired
   datetime timeCreated
   varchar(50) actor
   int id
}
class MergeAudit {
   int staffId
   varchar(200) username
   int keepParticipant
   varchar(max) mergeParticipants
   text actions
   datetime timestamp
   int id
}
class Organization {
   varchar(80) orgName
   datetime timeCreated
   datetime timeRetired
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Places {
   int siteId
   varchar(200) placeName
   varchar(5000) placeDescription
   bit isWS
   int locationId
   varchar(70) street
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int facilitatorId
   int id
}
class Priority {
   nvarchar(50) priority
   int id
}
class Program {
   int ctid
   varchar(50) programName
   varchar(3000) programDescription
   bit autoEnroll
   datetime timeCreated
   datetime timeRetired
   bit isResidential
   bit allowUnder18
   int id
}
class ProgramLog {
   int participantId
   int programId
   varchar(50) action
   datetime actionDate
   varchar(100) userName
   int id
}
class ProgramProviderTypes {
   int programId
   int providerTypeId
   int id
}
class ProgramService {
   int programId
   int serviceId
   int id
}
class ProgramsHistory {
   int ParticipantID
   int ProgramID
   datetime EntryDate
   datetime ExitDate
   datetime timeCreated
   varchar(200) EnteredBy
   int assignedStaffId
   datetime AssignedDate
   int AssignedBy
   int id
}
class Provider {
   varchar(500) locationDescription
   varchar(80) providerName
   varchar(500) website
   varchar(80) street
   varchar(80) street2
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(80) contactName
   varchar(80) contactPhone
   varchar(80) contactEmail
   datetime timeCreated
   datetime timeRetired
   int providerTypeId
   int id
}
class ProviderContacts {
   int providerId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class ProviderHuman {
   int providerId
   datetime timeCreated
   datetime timeRetired
   varchar(100) firstname
   varchar(100) lastname
   varchar(12) phone
   varchar(12) altphone
   varchar(100) email
   int id
}
class ProviderNotes {
   int providerId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Qualifier {
   varchar(200) Qualifier_Description
   datetime timeCreated
   int ID
}
class RITILinks {
   varchar(100) name
   varchar(250) url
   datetime timeCreated
   int id
}
class Race {
   varchar(60) raceName
   varchar(200) raceDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class ReferenceRelationType {
   varchar(30) referenceRelationshipTypeName
   varchar(200) referenceRelationshipTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Referral {
   int ParticipantId
   int ProviderId
   int Type_Id
   int Status_Id
   datetime timeCreated
   int ProgramId
   int employee_id
   int ReasonForEntry_Id
   datetime latestReferralUpdate
   int id
}
class ReferralDashboard {
   int id
   int participantId
   int isActive
   varchar(152) name
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date birthDate
   int age
   date referralDate
   int providerTypeId
   varchar(200) providerType
   int providerId
   varchar(80) providerName
   int referralTypeId
   varchar(200) referralType
   int statusId
   varchar(200) referralStatus
   int programId
   varchar(50) programName
   int ReasonForEntryId
   nvarchar(200) ReasonForEntry
   datetime checkinDate
}
class ReferralLog {
   int ReferralId
   int ReferralType_ID
   int ReferralStatus_ID
   varchar(1000) Comment
   datetime timeCreated
   varchar(100) userName
   int id
}
class ReferralReasonForEntry {
   nvarchar(200) reason
   int id
}
class ReferralStatus {
   varchar(200) ReferralStatusName
   varchar(1000) ReferralStatusDescription
   datetime timeCreated
   int id
}
class ReferralType {
   varchar(200) ReferralTypeName
   varchar(1000) ReferralTypeDescription
   datetime timeCreated
   int id
}
class RegistrationLog {
   int participantId
   datetime actionDate
   int actionBy
   varchar(50) action
   varchar(500) actionFields
   varchar(250) userName
   int id
}
class ReinstatementLog {
   int participantId
   int suspensionId
   varchar(3000) Comment
   datetime timeCreated
   varchar(60) userName
   int suspensionTypeId
   datetime timeBegin
   datetime timeEnd
   int duration
   int id
}
class Reservation {
   int bedId
   int participantId
   datetime timeCreated
   datetime timeRetired
   datetime reservationStart
   datetime reservationEnd
   nvarchar(500) notes
   datetime reservationExpiration
   nvarchar(100) reservationType
   nvarchar(100) referralStatus
   int providerTypeId
   int providerId
   int programId
   nvarchar(250) waitingListName
   int referralId
   bit prescribedControlledSubstance
   int id
}
class ResidentialDashboard {
   float july_value
   float aug_value
   float sept_value
   float oct_value
   float nov_value
   float dec_value
   float jan_value
   float feb_value
   float march_value
   float april_value
   float may_value
   float june_value
   varchar(9) fiscal_year
   varchar(255) parameter
   varchar(255) parameter_display_value
   bit is_manual
   int id
}
class Room {
   int facilityId
   varchar(30) roomName
   int numberBeds
   bit isHandicapAccess
   datetime timeCreated
   datetime timeRetired
   varchar(100) gender
   bit smoking
   int id
}
class RoomLayout {
   int roomId
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}
class SORegistryHistory {
   int ParticipantID
   bit soRegistry
   date soRegistryDate
   datetime timeCreated
   int id
}
class SSNQuality {
   varchar(60) ssnQualityName
   varchar(200) ssnQualityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Schedule {
   int locationId
   int seasonId
   int genderId
   int totalBeds
   int reservedBeds
   int dayOfYear
   varchar(3000) notes
   datetime timeCreated
   datetime timeUpdated
   datetime timeCancelled
   datetime timeRetired
   varchar(50) HostLocationType
   int id
}
class ScheduleParticipant {
   int participantId
   int scheduleId
   int locationId
   int seasonId
   int dayOfYear
   datetime timeCreated
   datetime timeRetired
   int id
}
class Seasons {
   nvarchar(50) Seasons
   int id
}
class Service {
   int ctid
   varchar(250) serviceName
   varchar(3000) serviceDescription
   int serviceTypeId
   datetime timeCreated
   datetime timeRetired
   bit allowUnder18
   int id
}
class ServiceLocation {
   varchar(2000) location
   datetime timeCreated
   datetime timeRetired
   int id
}
class ServiceType {
   varchar(50) serviceTypeName
   varchar(2000) serviceTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class ServicesDashboard {
   int rowId
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int employeeId
   varchar(152) employeeName
   int programid
   varchar(50) programName
   int serviceTypeId
   int serviceId
   varchar(250) serviceName
   datetime serviceDate
   bit HMIS
   int quantity
   varchar(300) comment
   int noteId
   int GenderId
   varchar(50) genderName
   int ServiceLocationId
   varchar(2000) serviceLocation
}
class ServicesDashboard_ADHTemporaryGoLiveDeprecated {
   int rowId
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int employeeId
   varchar(152) employeeName
   int programid
   varchar(50) programName
   int serviceTypeId
   int serviceId
   varchar(250) serviceName
   date serviceDate
   bit HMIS
   int quantity
   varchar(300) comment
}
class Settings {
   nvarchar(50) settingName
   nvarchar(max) settingValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class ShelterTickets {
   date datePrinted
   int regularTickets
   int plusTickets
   int doublePlusTickets
   int ifRoomTickets
   datetime timeCreated
   datetime timeRetired
   int id
}
class Sites {
   varchar(200) siteName
   varchar(5000) siteDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Skills {
   varchar(200) skillName
   varchar(5000) skillDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Status {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class StorageBinsLog {
   varchar(2) col
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   datetime expireOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   datetime cancelledOn
   int cancelledByStaffEmployeeId
   int id
}
class StorageBinsXOptions {
   varchar(5) xValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class StorageBinsYOptions {
   varchar(5) yValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class Support {
   nvarchar(50) title
   int locationId
   int ticketTypeId
   datetime dueDate
   datetime completedDate
   int statusId
   nvarchar(100) congregationNotes
   nvarchar(100) RITINotes
   int staffId
   int priority
   nvarchar(100) Contact
   datetime timeCreated
   datetime timeRetired
   int id
}
class SupportStatus {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class Suspension {
   int incidentLogId
   int participantId
   int suspensionTypeId
   int suspensionTypeIdRevised
   varchar(3000) suspensionNotes
   datetime timeCreated
   datetime dateBegin
   datetime dateEnd
   datetime dateEndRevised
   bit reinstateRequired
   datetime dateReinstated
   varchar(50) userName
   int LocationTypeID
   int Duration
   int DurationRevised
   int id
}
class SuspensionDashboard {
   int id
   int participantId
   int isActive
   bit suspensionActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int incidentLogID
   int suspensionTypeId
   int suspensionTypeIdRevised
   varchar(30) suspensionTypeName
   varchar(30) suspensionTypeNameRevised
   varchar(3000) suspensionNotes
   int Duration
   int DurationRevised
   datetime dateBegin
   datetime DateEnd
   datetime DateEndRevised
   bit reinstateRequired
   datetime dateReinstated
}
class SuspensionType {
   varchar(30) suspensionTypeName
   varchar(500) suspensionTypeDescription
   varchar(30) suspensionTypeDuration
   datetime timeCreated
   int id
}
class SystemPerformance {
   varchar(250) tagpath
   varchar(250) tagvalue
   varchar(100) tagdatatype
   datetime timestamp
   int id
}
class TaskActivityLog {
   int participantId
   varchar(250) activityType
   varchar(250) activityDescription
   datetime timeCreated
   varchar(250) status
   int id
}
class Tasks {
   int participantId
   int taskTypeId
   nvarchar(50) title
   datetime dueDate
   int staffId
   int assignerId
   int priority
   int statusId
   nvarchar(max) notes
   datetime timeCreated
   datetime timeRetired
   datetime completedDate
   int id
}
class Tasks {
   int locationId
   int taskTypeId
   nvarchar(50) title
   datetime dueDate
   int staffId
   int priority
   int statusId
   nvarchar(max) notes
   datetime timeCreated
   datetime timeRetired
   nvarchar(255) contact
   datetime completedDate
   int assignerId
   int participantId
   int id
}
class TotalBedsPerCongregation {
   varchar(100) locationName
   int seasonId
   int totalBeds
   int id
}
class Transport {
   int locationId
   int transportTypeId
   int capacity
   datetime timeCreated
   datetime timeRetired
   int id
}
class TransportType {
   varchar(100) transportType
   datetime timeCreated
   datetime timeRetired
   int id
}
class Vendor {
   varchar(80) street
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(500) website
   datetime timeCreated
   datetime timeRetired
   int BusinessDescriptionID
   varchar(80) vendorName
   int id
}
class VendorBusinessDescription {
   varchar(300) BusinessDescription
   int BusinessDescriptionID
}
class VendorContacts {
   int vendorId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class VendorNotes {
   int vendorId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}
class VeteranStatus {
   varchar(30) veteranStatusName
   varchar(200) veteranStatusDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Volunteer {
   int humanId
   datetime timeCreated
   datetime timeUpdated
   datetime timeRetired
   varchar(2000) notes
   varchar(30) username
   int id
}
class WaitList {
   int participantid
   int WaitListProgramId
   text details
   datetime dateadded
   datetime dateremoved
   int id
}
class WaitListPrograms {
   int programId
   datetime timeCreated
   datetime timeRetired
   int providerId
   int id
}
class WaitListSnapshot {
   int totalPeopleOnWaitlist
   date snapshotDate
   int id
}
class WaitListView {
   int waitlist_id
   int waitlist_program_id
   varchar(50) program_name
   datetime date_added
   int participant_id
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   date BirthDate
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   text Notes
}
class calendars {
   int BreezeId
   varchar(200) name
   int id
}
class incomeSources {
   varchar(60) source
   datetime timeCreated
   int id
}
class services {
   int participantId
   int employeeId
   int programid
   int Serviceid
   datetime timeCreated
   varchar(60) userName
   bit HMIS
   int quantity
   varchar(300) comment
   int ServiceLocationId
   int id
}
class taskType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}
class ticketType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}
class vwEmployeeDetails {
   int employeeId
   int humanId
   varchar(60) jobTitle
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime humanTimeCreated
   date timeDeceased
   date humanTimeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   datetime employeeTimeRetired
   datetime employeeTimeCreated
}
class vwParticipantDetails {
   int participantId
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime participantTimeCreated
   datetime participantTimeRetired
   bit suspensionActive
   datetime timeRegistered
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime Expr2
   date timeDeceased
   date Expr3
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
}
class vwStorageBinsLogDetails {
   int id
   varchar(2) col
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   datetime expireOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   varchar(50) exitedByFirstName
   varchar(50) exitedByLastName
   varchar(50) participantFirstName
   varchar(50) participantMiddleName
   varchar(50) participantLastName
   varchar(50) exitedByMiddleName
   varchar(50) cancelledByFirstName
   varchar(50) cancelledByMiddleName
   varchar(50) cancelledByLastName
   int cancelledByStaffEmployeeId
   datetime cancelledOn
}

ApplicantStatus  -->  EmployerNew : employerId
ApplicantStatus  -->  Participant : participantId
Bed  -->  Room : roomId
BedLog  -->  Bed : bedId
BedLog  -->  ExitDestination : exitDestinationId
BedLog  -->  Participant : participantId
CalendarEvents  -->  calendars : calendarId
CampusStore  -->  Participant : ParticipantId
CaseManager  -->  Employee : EmployeeId
CaseNotes  -->  Employee : employeeId
CaseNotes  -->  Participant : participantId
CaseNotesServices  -->  CaseNotes : CaseNotesId
CaseNotesServices  -->  services : ServicesId
CaseNotesTypes  -->  CaseNoteType : CaseNoteTypeID
CaseNotesTypes  -->  CaseNotes : CaseNotesId
ChronicHomelssHistory  -->  Participant : ParticipantID
CommunityPartner  -->  Provider : providerId
Congregation  -->  Provider : providerId
Coordinator  -->  Human : humanId
Coordinator  -->  Location : locationId
DrugScreenLog  -->  DrugScreenReason : drugscreenreasonid
DrugScreenLog  -->  DrugScreenType : drugScreenTypeId
DrugScreenLog  -->  Employee : employeeId
DrugScreenLog  -->  Employee : providerId
DrugScreenLog  -->  Participant : participantId
Employee  -->  Human : humanId
EmployerContacts  -->  EmployerNew : employerId
EmployerNew  -->  BusinessDescription : BusinessDescriptionID
EmployerNewQualifier  -->  EmployerNew : EmployerNewId
EmployerNewQualifier  -->  Qualifier : QualifierId
EmployerNotes  -->  EmployerNew : employerId
Enrollments  -->  Participant : particpantId
Enrollments  -->  Program : programId
EventAttendance  -->  CalendarEvents : eventId
EventAttendance  -->  EventAttendance 
EventAttendance  -->  EventSchedule : scheduleId
EventAttendance  -->  Human : humanId
EventAttendance  -->  Participant : participantId
EventNotes  -->  Events : eventId
EventSchedule  -->  Events : eventId
EventSelectedAttendeeCategories  -->  Events : eventId
EventSelectedFacilitators  -->  Events : eventId
EventSheduleSelectedFacilitators  -->  EventSchedule : scheduleId
EventWeeklyScheduleNote  -->  EventLocations : locationId
Events  -->  EventCategories : categoryId
Events  -->  EventLocations : locationId
ExitDestination  -->  ExitDestinationType : destinationTypeId
Facility  -->  FacilityType : facilityTypeId
Frequency  -->  FrequencyType : frequencyTypeId
Frequency  -->  Location : locationId
HostMoreLocation  -->  HostMore : hostMoreId
HostMoreLocation  -->  Location : locationId
HostMoreLocation  -->  Seasons : seasonId
Housing  -->  Provider : providerId
IncidentAttendeeLog  -->  Human : humanId
IncidentAttendeeLog  -->  IncidentAttendeeType : incidentAttendeeTypeId
IncidentAttendeeLog  -->  IncidentLog : incidentLogId
IncidentLog  -->  Employee : employeeId
IncidentLog  -->  IncidentLocationType : IncidentLocationTypeID
IncidentLog  -->  Participant : ParticipantID
IncidentLogType  -->  IncidentLog : IncidentLogId
IncidentLogType  -->  IncidentType : IncidentTypeId
Insurance  -->  Provider : providerId
JobParticipant  -->  Job : jobId
JobParticipant  -->  Participant : participantId
JobParticipantStatus  -->  JobParticipant : jobParticipantId
JobQualifier  -->  Job : jobId
LawEnforcement  -->  Provider : providerId
LocationNotes  -->  Location : locationId
LocationSeasonal  -->  Frequency : frequencyId
LocationSeasonal  -->  Gender : genderId
LocationSeasonal  -->  HostLocationType : hostLocationTypeId
LocationSeasonal  -->  Location : locationId
LocationSeasonal  -->  Seasons : seasonId
LocationSeasonal  -->  Transport : transportId
Medical  -->  Provider : providerId
Places  -->  Location : locationId
Places  -->  Sites : siteId
ProgramProviderTypes  -->  Program : programId
ProgramProviderTypes  -->  ProviderType : providerTypeId
ProgramService  -->  Program : programId
ProgramService  -->  Service : serviceId
Provider  -->  ProviderType : providerTypeId
ProviderContacts  -->  Provider : providerId
ProviderHuman  -->  Provider : providerId
ProviderNotes  -->  Provider : providerId
Referral  -->  Participant : ParticipantId
Referral  -->  Program : ProgramId
Referral  -->  Provider : ProviderId
Referral  -->  ReferralStatus : Status_Id
Referral  -->  ReferralType : Type_Id
ReferralLog  -->  Referral : ReferralId
ReferralLog  -->  ReferralStatus : ReferralStatus_ID
ReferralLog  -->  ReferralType : ReferralType_ID
ReinstatementLog  -->  Participant : participantId
ReinstatementLog  -->  Suspension : suspensionId
ReinstatementLog  -->  SuspensionType : suspensionTypeId
Reservation  -->  Bed : bedId
Reservation  -->  Participant : participantId
Room  -->  Facility : facilityId
SORegistryHistory  -->  Participant : ParticipantID
Schedule  -->  Gender : genderId
Schedule  -->  Location : locationId
Schedule  -->  Schedule 
Schedule  -->  Seasons : seasonId
ScheduleParticipant  -->  Location : locationId
ScheduleParticipant  -->  Participant : participantId
ScheduleParticipant  -->  Schedule : scheduleId
ScheduleParticipant  -->  Seasons : seasonId
Support  -->  Human : staffId
Support  -->  Location : locationId
Support  -->  Priority : priority
Support  -->  SupportStatus : statusId
Support  -->  ticketType : ticketTypeId
Suspension  -->  IncidentLocationType : LocationTypeID
Suspension  -->  IncidentLog : incidentLogId
Suspension  -->  Participant : participantId
Suspension  -->  SuspensionType : suspensionTypeId
Tasks  -->  Human : staffId
Tasks  -->  Human : assignerId
Tasks  -->  Human : staffId
Tasks  -->  Location : locationId
Tasks  -->  Participant : participantId
Tasks  -->  Priority : priority
Tasks  -->  Priority : priority
Tasks  -->  Status : statusId
Tasks  -->  Status : statusId
Tasks  -->  taskType : taskTypeId
Tasks  -->  taskType : taskTypeId
Transport  -->  Location : locationId
Transport  -->  TransportType : transportTypeId
Vendor  -->  VendorBusinessDescription : BusinessDescriptionID
VendorContacts  -->  Vendor : vendorId
VendorNotes  -->  Vendor : vendorId
Volunteer  -->  Human : humanId
WaitList  -->  Participant : participantid
WaitList  -->  WaitListPrograms : WaitListProgramId
WaitListPrograms  -->  Program : programId
WaitListPrograms  -->  Provider : providerId
services  -->  Employee : employeeId
services  -->  Participant : participantId
services  -->  Program : programid
services  -->  Service : Serviceid
```

***
## calendar
```mermaid
classDiagram
direction BT
class CalendarEvents {
   int calendarId
   int breezeId
   varchar(200) name
   datetime2 startDate
   datetime2 endDate
   varchar(200) description
   int duration
   int id
}
class CalendarEventsPointCounts {
   varchar(200) name
   int points
   int id
}
class EventAttendance {
   int eventId
   int humanId
   datetime2 checkin
   datetime2 checkout
   varchar(100) autonote
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class calendars {
   int BreezeId
   varchar(200) name
   int id
}

CalendarEvents  -->  calendars : calendarId
EventAttendance  -->  CalendarEvents : eventId
EventAttendance  -->  EventAttendance 
EventAttendance  -->  Human : humanId

```

***

## humans

```mermaid
classDiagram
direction BT
class CommunicationType {
   varchar(30) communicationTypeName
   varchar(200) communicationTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class DisabilityType {
   varchar(30) disabilityTypeName
   varchar(200) disabilityTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class DobQuality {
   varchar(60) dobQualityName
   varchar(200) dobQualityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class EmergencyContactType {
   varchar(30) emergencyContactTypeName
   varchar(200) emergencyContactTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Ethnicity {
   varchar(30) ethnicityName
   varchar(200) ethnicityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Family {
   varchar(100) surname
   datetime timeCreated
   int id
}
class Gender {
   varchar(50) genderName
   varchar(200) genderDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class GroupMembership {
   int human_id
   varchar(25) breezeId
   varchar(50) first_name
   varchar(50) middle_name
   varchar(50) last_name
   varchar(30) suffix
   varchar(50) nick_name
   varchar(11) ssn
   int gender_id
   varchar(50) gender
   date dob
   int race_id
   varchar(60) race
   int disability_id
   varchar(30) disability
   int veteran_id
   varchar(30) veteran
   int participant_id
   datetime participant_retired
   int employee_id
   datetime employee_retired
   int volunteer_id
   datetime volunteer_retired
}
class HohRelationship {
   varchar(30) hohRelationshipName
   varchar(200) hohRelationshipDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class InsuranceType {
   varchar(200) TypeName
   varchar(500) TypeDescription
   datetime timeCreated
   int id
}
class Medications {
   varchar(500) name
   datetime timeRetired
   datetime timeCreated
   varchar(50) actor
   int id
}
class Race {
   varchar(60) raceName
   varchar(200) raceDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class ReferenceRelationType {
   varchar(30) referenceRelationshipTypeName
   varchar(200) referenceRelationshipTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class SSNQuality {
   varchar(60) ssnQualityName
   varchar(200) ssnQualityDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class VeteranStatus {
   varchar(30) veteranStatusName
   varchar(200) veteranStatusDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
```

***

## interaction

```mermaid
classDiagram
direction BT
class Program {
   int ctid
   varchar(50) programName
   varchar(3000) programDescription
   bit autoEnroll
   datetime timeCreated
   datetime timeRetired
   bit isResidential
   bit allowUnder18
   int id
}
class ProgramProviderTypes {
   int programId
   int providerTypeId
   int id
}
class ProgramService {
   int programId
   int serviceId
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Service {
   int ctid
   varchar(250) serviceName
   varchar(3000) serviceDescription
   int serviceTypeId
   datetime timeCreated
   datetime timeRetired
   bit allowUnder18
   int id
}
class ServiceLocation {
   varchar(2000) location
   datetime timeCreated
   datetime timeRetired
   int id
}
class ServiceType {
   varchar(50) serviceTypeName
   varchar(2000) serviceTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}

ProgramProviderTypes  -->  Program : programId
ProgramProviderTypes  -->  ProviderType : providerTypeId
ProgramService  -->  Program : programId
ProgramService  -->  Service : serviceId
```

***

## lodging

```mermaid
classDiagram
direction BT
class AuditLog {
   int reservationId
   int bedLogId
   varchar(250) action
   datetime actionTime
   int employeeId
   varchar(250) userName
   int bedId
   int participantId
   int id
}
class Bed {
   int roomId
   datetime timeCreated
   datetime timeRetired
   nvarchar(50) bedName
   int id
}
class BedLog {
   int bedId
   int participantId
   datetime eventStart
   datetime eventEnd
   int exitDestinationId
   int reservationId
   int exit_ProviderId
   int id
}
class ExitDestination {
   varchar(500) destinationName
   varchar(500) destinationDescription
   int destinationTypeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class ExitDestinationType {
   varchar(100) destinationTypeName
   datetime timeCreated
   datetime timeRetired
   int id
}
class Facility {
   varchar(50) facilityName
   varchar(500) facilityDescription
   int facilityTypeId
   varchar(30) street
   varchar(30) city
   varchar(30) state
   int zipCode
   int beds
   int rooms
   varchar(30) phone
   varchar(30) email
   datetime timeCreated
   datetime timeRetired
   bit allResidential
   int id
}
class FacilityAssociatedPrograms {
   int id
   int facilityId
   int associatedProgramId
   datetime timeCreated
   datetime timeRetired
}
class FacilityLayout {
   int facilityId
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}
class FacilityType {
   varchar(50) facilityTypeName
   datetime timeCreated
   datetime timeRetired
   int id
}
class GlobalLayout {
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Reservation {
   int bedId
   int participantId
   datetime timeCreated
   datetime timeRetired
   datetime reservationStart
   datetime reservationEnd
   nvarchar(500) notes
   datetime reservationExpiration
   nvarchar(100) reservationType
   nvarchar(100) referralStatus
   int providerTypeId
   int providerId
   int programId
   nvarchar(250) waitingListName
   int referralId
   bit prescribedControlledSubstance
   int id
}
class Room {
   int facilityId
   varchar(30) roomName
   int numberBeds
   bit isHandicapAccess
   datetime timeCreated
   datetime timeRetired
   varchar(100) gender
   bit smoking
   int id
}
class RoomLayout {
   int roomId
   int rowSize
   int colSize
   varchar(max) jsonLayout
   datetime timeCreated
   varchar(100) userName
   int id
}

Bed  -->  Room : roomId
BedLog  -->  Bed : bedId
BedLog  -->  ExitDestination : exitDestinationId
BedLog  -->  Participant : participantId
ExitDestination  -->  ExitDestinationType : destinationTypeId
Facility  -->  FacilityType : facilityTypeId
Reservation  -->  Bed : bedId
Reservation  -->  Participant : participantId
Room  -->  Facility : facilityId
```

***

## organization

```mermaid
classDiagram
direction BT
class ApplicantStatus {
   int employerId
   int participantId
   nvarchar(50) position
   datetime appliedDate
   datetime interviewedDate
   datetime hiredDate
   bit hiredState
   nvarchar(500) appliedComment
   nvarchar(500) interviewedComment
   nvarchar(500) hiredComment
   datetime timeCreated
   datetime timeRetired
   int id
}
class BusinessDescription {
   varchar(300) BusinessDescription
   int BusinessDescriptionID
}
class CommunityPartner {
   int providerId
   varchar(2000) services
   datetime timeCreated
   datetime timeRetired
   int id
}
class Congregation {
   int providerId
   int breezeId
   datetime timeCreated
   datetime timeRetired
   varchar(3000) notes
   varchar(300) leader
   varchar(30) username
   varchar(10) hostingSince
   int id
}
class EmployerAction_FV {
   varchar(80) Employer
   varchar(30) Job
   varchar(500) Participant Status
   varchar(2000) notes
   varchar(101) Participant Name
   datetime jobTimeCreated
   datetime jobParticipantTimeCreated
   datetime statusTimeCreated
   int employerID
}
class EmployerContacts {
   int employerId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class EmployerNew {
   varchar(80) Employer Name
   varchar(80) street
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(500) website
   datetime timeCreated
   datetime timeRetired
   int BusinessDescriptionID
   int id
}
class EmployerNewQualifier {
   int EmployerNewId
   int QualifierId
   datetime timeCreated
   int id
}
class EmployerNotes {
   int employerId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}
class Housing {
   int providerId
   varchar(30) facilityName
   varchar(30) street
   varchar(30) city
   varchar(20) state
   int zipCode
   int beds
   int rooms
   datetime timeCreated
   datetime timeRetired
   int id
}
class Insurance {
   int providerId
   varchar(2000) services
   datetime timeCreated
   datetime timeRetired
   int id
}
class Job {
   int employerId
   varchar(30) jobName
   varchar(5000) jobDescription
   bit jobTypeStatus
   bit isHiring
   varchar(3000) jobLocation
   datetime timeCreated
   datetime timeRetired
   datetime expectedStartDate
   datetime expectedEndDate
   int id
}
class JobParticipant {
   int participantId
   int jobId
   datetime timeCreated
   datetime timeRetired
   int id
}
class JobParticipantStatus {
   int jobParticipantId
   varchar(500) status
   datetime timeCreated
   datetime timeRetired
   varchar(2000) notes
   int id
}
class JobQualifier {
   int jobId
   bit requiresDrugScreen
   bit isFelonyFriendly
   bit isSexOffenderFriendly
   bit requiresUniform
   bit requiresExperience
   bit requiresPriorExperience
   bit requiresWorkLicense
   bit requiresDriversLicense
   bit requiresEducation
   bit requiresBackgroundCheck
   bit isSkilledLaborPosition
   bit addressRequired
   bit internetRequired
   varchar(5000) notes
   datetime timeCreated
   datetime timeRetired
   int id
}
class LawEnforcement {
   int providerId
   varchar(2000) services
   varchar(500) areaGoverned
   datetime timeCreated
   datetime timeRetired
   int id
}
class Medical {
   int providerId
   varchar(2000) services
   int physicians
   int nurses
   datetime timeCreated
   datetime timeRetired
   int id
}
class Organization {
   varchar(80) orgName
   datetime timeCreated
   datetime timeRetired
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Provider {
   varchar(500) locationDescription
   varchar(80) providerName
   varchar(500) website
   varchar(80) street
   varchar(80) street2
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(80) contactName
   varchar(80) contactPhone
   varchar(80) contactEmail
   datetime timeCreated
   datetime timeRetired
   int providerTypeId
   int id
}
class ProviderContacts {
   int providerId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class ProviderHuman {
   int providerId
   datetime timeCreated
   datetime timeRetired
   varchar(100) firstname
   varchar(100) lastname
   varchar(12) phone
   varchar(12) altphone
   varchar(100) email
   int id
}
class ProviderNotes {
   int providerId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Qualifier {
   varchar(200) Qualifier_Description
   datetime timeCreated
   int ID
}
class Vendor {
   varchar(80) street
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(500) website
   datetime timeCreated
   datetime timeRetired
   int BusinessDescriptionID
   varchar(80) vendorName
   int id
}
class VendorBusinessDescription {
   varchar(300) BusinessDescription
   int BusinessDescriptionID
}
class VendorContacts {
   int vendorId
   varchar(50) firstName
   varchar(50) lastName
   varchar(40) username
   varchar(30) phone
   varchar(60) email
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class VendorNotes {
   int vendorId
   varchar(5000) note
   datetime timeCreated
   datetime noteDate
   varchar(200) userName
   int id
}

ApplicantStatus  -->  EmployerNew : employerId
ApplicantStatus  -->  Participant : participantId
CommunityPartner  -->  Provider : providerId
Congregation  -->  Provider : providerId
EmployerContacts  -->  EmployerNew : employerId
EmployerNew  -->  BusinessDescription : BusinessDescriptionID
EmployerNewQualifier  -->  EmployerNew : EmployerNewId
EmployerNewQualifier  -->  Qualifier : QualifierId
EmployerNotes  -->  EmployerNew : employerId
Housing  -->  Provider : providerId
Insurance  -->  Provider : providerId
JobParticipant  -->  Job : jobId
JobParticipant  -->  Participant : participantId
JobParticipantStatus  -->  JobParticipant : jobParticipantId
JobQualifier  -->  Job : jobId
LawEnforcement  -->  Provider : providerId
Medical  -->  Provider : providerId
Provider  -->  ProviderType : providerTypeId
ProviderContacts  -->  Provider : providerId
ProviderHuman  -->  Provider : providerId
ProviderNotes  -->  Provider : providerId
Vendor  -->  VendorBusinessDescription : BusinessDescriptionID
VendorContacts  -->  Vendor : vendorId
VendorNotes  -->  Vendor : vendorId
```

***

## participant

```mermaid
classDiagram
direction BT
class AutomatedTaskRules {
   int automatedTaskId
   int RuleNumber
   varchar(500) entryCriterialLabel
   int entryCriteriaTime
   varchar(100) entryCriteriaTimeUnits
   int taskDueDateTime
   varchar(100) taskDueDateTimeUnints
   varchar(500) taskSubject
   int taskType
   varchar(500) taskNotes
   datetime timeCreated
   datetime timeRetired
   int taskPriority
   int id
}
class AutomatedTaskType {
   nvarchar(500) type
   datetime timeCreated
   datetime timeRetired
   bit isActive
   nvarchar(500) description
   int id
}
class CampusStore {
   int ParticipantId
   int Category
   int TransactionPoints
   int TotalPoints
   datetime timeCreated
   varchar(50) Notes
   datetime eventDate
   int id
}
class CampusStoreCategory {
   varchar(200) Name
   bit CanAdd
   bit CanDeduct
   int Id
}
class CaseManager {
   int EmployeeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class CaseNoteType {
   varchar(100) CaseNoteTypeName
   varchar(300) CaseNoteTypeNameDescription
   datetime timeCreated
   int id
}
class CaseNotes {
   int participantId
   int employeeId
   bit HMIS
   varchar(max) Note
   datetime timeCreated
   varchar(60) userName
   datetime noteDate
   datetime startTime
   datetime endTime
   int taskId
   varchar(200) notifyStaffId
   int id
}
class CaseNotesDashboard {
   int noteId
   int participantId
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date noteDate
   bit HMIS
   nvarchar(4000) CaseNoteTypeID
   varchar(8000) CaseNoteTypeName
   varchar(max) Note
   int employeeId
   varchar(152) employeeName
   datetime startTime
   datetime endTime
   varchar(200) notifyStaffId
}
class CaseNotesEditLog {
   int participantId
   datetime actionDate
   int actionBy
   varchar(50) action
   int caseNoteId
   datetime oldStartTime
   datetime oldEndTime
   datetime newStartTime
   datetime newEndTime
   varchar(250) userName
   int id
}
class CaseNotesServices {
   int CaseNotesId
   int ServicesId
   datetime timeCreated
   int id
}
class CaseNotesTypes {
   int CaseNotesId
   int CaseNoteTypeID
   datetime timeCreated
   int id
}
class ChronicHomelssHistory {
   int ParticipantID
   bit chronicHomeless
   date chronicHomelessDate
   datetime timeCreated
   int id
}
class CurrentReservations {
   int participant_id
   varchar(50) facility_name
   int facilty_id
   int room_id
   varchar(30) room_name
   int bed_id
   nvarchar(50) bed_name
   datetime reservation_created
   datetime reservation_completed
   datetime start_date
   datetime end_date
}
class CurrentShelter {
   int participant_id
   varchar(50) facility_name
   int facilty_id
   int room_id
   varchar(30) room_name
   int bed_id
   nvarchar(50) bed_name
   datetime last_check_in
   datetime last_check_out
}
class Dashboard {
   int ID
   bit Suspension
   bit fullRegistration
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date BirthDate
   int Age
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   int VeteranId
   varchar(30) Veteran
   datetime timeCreated
   int isActive
   datetime LastRegistration
   datetime2 LastAction
   int shelterId
   varchar(50) shelter
   int reservation
}
class DrugScreenDashboard {
   int id
   int participantID
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date testDate
   date entryDate
   int drugScreenReasonId
   varchar(60) DrugScreenReasonName
   int drugScreenTypeId
   varchar(30) drugScreenTypeName
   bit passed
   varchar(500) comments
   int enteredById
   varchar(152) enteredByName
   int administerdById
   varchar(152) administeredByName
}
class DrugScreenLog {
   int employeeId
   int participantId
   int drugScreenTypeId
   int providerId
   bit passed
   varchar(30) score
   varchar(30) gradeLevel
   varchar(500) comments
   datetime timeCreated
   datetime TestDate
   int drugscreenreasonid
   varchar(60) userName
   int id
}
class DrugScreenReason {
   varchar(60) DrugScreenReasonName
   varchar(100) DrugScreenReasonDescription
   datetime timeCreated
   int id
}
class DrugScreenType {
   varchar(30) drugScreenTypeName
   varchar(500) drugScreenTypeDescription
   datetime timeCreated
   int id
}
class Employee {
   int humanId
   varchar(10) ctid
   varchar(60) jobTitle
   varchar(60) username
   bit isFacilitator
   datetime timeCreated
   datetime timeRetired
   datetime timeUpdated
   bit assignments
   int id
}
class Enrollments {
   int particpantId
   int programId
   int id
}
class EventAttendance {
   int participantId
   int scheduleId
   datetime2 checkin
   datetime2 checkout
   varchar(100) autonote
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventAttendeeCategories {
   varchar(200) name
   bit isActive
   int id
}
class EventCategories {
   varchar(200) name
   varchar(10) color
   bit isActive
   int id
}
class EventClosedDays {
   date blockedDay
   int id
}
class EventFrequencyType {
   varchar(30) frequencyType
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventLocations {
   varchar(200) name
   int id
}
class EventLocationsAliases {
   varchar(10) locationAlias
   varchar(200) locationName
   int id
}
class EventNotes {
   int eventId
   varchar(5000) note
   datetime timeCreated
   varchar(200) userName
   int id
}
class EventSchedule {
   int eventId
   int day
   int year
   nvarchar(200) month
   varchar(3000) notes
   datetime timeCreated
   datetime timeUpdated
   datetime timeCancelled
   datetime timeRetired
   datetime startsOn
   datetime endsOn
   int duration
   int locationId
   int points
   varchar(400) description
   int id
}
class EventSelectedAttendeeCategories {
   int attendeeCategoryId
   int eventId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventSelectedFacilitators {
   int facilitatorHumanId
   int eventId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventSheduleSelectedFacilitators {
   int facilitatorHumanId
   int scheduleId
   datetime timeCreated
   datetime timeRetired
   int id
}
class EventWeeklyScheduleNote {
   varchar(5000) time
   datetime date
   int locationId
   varchar(5000) note
   datetime timeCreated
   int id
}
class Events {
   int categoryId
   varchar(200) name
   datetime startsOn
   datetime endsOn
   bit allDayEvent
   varchar(200) description
   int repeatFrequencyTypeId
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   datetime timeCreated
   datetime timeRetired
   int points
   int facilitatorEmployeeId
   bit IsEventRepeat
   datetime repeatDateUntil
   tinyint scheduledWeekdays
   int duration_hours
   int locationId
   int id
}
class HistoryDashboard {
   int ID
   bit Suspension
   bit fullRegistration
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date BirthDate
   int Age
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   int VeteranId
   varchar(30) Veteran
   datetime timeCreated
   int isActive
   datetime LastRegistration
   datetime2 LastAction
   int shelterId
   varchar(50) shelter
   int reservation
}
class HopeUDashboard {
   nvarchar(200) month
   int day
   int year
   int generalPopBreakfast
   int generalPopLunch
   int cafeMWF
   int weekendSnackBags
   int snackPacks
   int morningCensus
   int dayCensus
   int showers
   int laundry
   int mailCheckRITI
   int morningNews
   int noOfClasses
   int classAttendance
   int inPersonStore
   int navigationService
   int footClinic
   bit isClosed
   bit isWeekend
   nvarchar(200) notes
   datetime date
   int navigationPhoneAccess
   int showersMissed
   int mailMissed
   int laundryMissed
   int phoneComputerAccessMissed
   bit isRecuperativeCareFull
   int recuperativeCareOccupancy
   int id
}
class HopeUDashboardMonthlyData {
   nvarchar(200) month
   int year
   datetime startDate
   int stateID
   int bithCertificate
   int travlersAid
   int legalClinic
   int vaccineClinic
   int housedESG
   int busPassesTotal
   int day_31
   int day_7
   int all_Day
   int ride_1
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class IncidentAttendeeLog {
   int incidentLogId
   int incidentAttendeeTypeId
   int humanId
   datetime timeCreated
   int id
}
class IncidentAttendeeType {
   varchar(30) incidentAttendeeTypeName
   varchar(500) incidentAttendeeTypeDescription
   datetime timeCreated
   int id
}
class IncidentDashboard {
   int id
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   date incidentDate
   varchar(30) incidentName
   int IncidentLocationTypeID
   varchar(100) incidentLocationTypeName
   varchar(max) incidentDescription
   bit physicalInjury
   bit propertyDamage
   bit suspension
   datetime timeCreated
}
class IncidentLocationType {
   varchar(100) incidentLocationTypeName
   varchar(500) incidentLocationTypeDescription
   datetime timeCreated
   int id
}
class IncidentLog {
   int employeeId
   varchar(30) incidentName
   varchar(max) incidentDescription
   varchar(500) incidentLocationDescription
   bit physicalInjury
   bit propertyDamage
   bit barParticipant
   datetime incidentDate
   datetime timeCreated
   int ParticipantID
   varchar(60) userName
   int IncidentLocationTypeID
   int id
}
class IncidentLogType {
   int IncidentLogId
   int IncidentTypeId
   datetime timeCreated
   int id
}
class IncidentType {
   varchar(70) incidentTypeName
   varchar(500) incidentTypeDescription
   datetime timeCreated
   int id
}
class LastActivity {
   int participant_id
   datetime2 last_activity
}
class MedicationBinsLog {
   varchar(50) location
   int shelterId
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   datetime disposedOn
   int disposedByStaffEmployeeId
   varchar(500) selectedMedications
   int id
}
class MedicationBinsMaster {
   varchar(50) BinLocation
   int BinNumber
   int id
}
class MergeAudit {
   int staffId
   varchar(200) username
   int keepParticipant
   varchar(max) mergeParticipants
   text actions
   datetime timestamp
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Priority {
   nvarchar(50) priority
   int id
}
class Program {
   int ctid
   varchar(50) programName
   varchar(3000) programDescription
   bit autoEnroll
   datetime timeCreated
   datetime timeRetired
   bit isResidential
   bit allowUnder18
   int id
}
class ProgramLog {
   int participantId
   int programId
   varchar(50) action
   datetime actionDate
   varchar(100) userName
   int id
}
class ProgramsHistory {
   int ParticipantID
   int ProgramID
   datetime EntryDate
   datetime ExitDate
   datetime timeCreated
   varchar(200) EnteredBy
   int assignedStaffId
   datetime AssignedDate
   int AssignedBy
   int id
}
class Provider {
   varchar(500) locationDescription
   varchar(80) providerName
   varchar(500) website
   varchar(80) street
   varchar(80) street2
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(80) contactName
   varchar(80) contactPhone
   varchar(80) contactEmail
   datetime timeCreated
   datetime timeRetired
   int providerTypeId
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Referral {
   int ParticipantId
   int ProviderId
   int Type_Id
   int Status_Id
   datetime timeCreated
   int ProgramId
   int employee_id
   int ReasonForEntry_Id
   datetime latestReferralUpdate
   int id
}
class ReferralDashboard {
   int id
   int participantId
   int isActive
   varchar(152) name
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   varchar(50) NickName
   date birthDate
   int age
   date referralDate
   int providerTypeId
   varchar(200) providerType
   int providerId
   varchar(80) providerName
   int referralTypeId
   varchar(200) referralType
   int statusId
   varchar(200) referralStatus
   int programId
   varchar(50) programName
   int ReasonForEntryId
   nvarchar(200) ReasonForEntry
   datetime checkinDate
}
class ReferralLog {
   int ReferralId
   int ReferralType_ID
   int ReferralStatus_ID
   varchar(1000) Comment
   datetime timeCreated
   varchar(100) userName
   int id
}
class ReferralReasonForEntry {
   nvarchar(200) reason
   int id
}
class ReferralStatus {
   varchar(200) ReferralStatusName
   varchar(1000) ReferralStatusDescription
   datetime timeCreated
   int id
}
class ReferralType {
   varchar(200) ReferralTypeName
   varchar(1000) ReferralTypeDescription
   datetime timeCreated
   int id
}
class RegistrationLog {
   int participantId
   datetime actionDate
   int actionBy
   varchar(50) action
   varchar(500) actionFields
   varchar(250) userName
   int id
}
class ReinstatementLog {
   int participantId
   int suspensionId
   varchar(3000) Comment
   datetime timeCreated
   varchar(60) userName
   int suspensionTypeId
   datetime timeBegin
   datetime timeEnd
   int duration
   int id
}
class ResidentialDashboard {
   float july_value
   float aug_value
   float sept_value
   float oct_value
   float nov_value
   float dec_value
   float jan_value
   float feb_value
   float march_value
   float april_value
   float may_value
   float june_value
   varchar(9) fiscal_year
   varchar(255) parameter
   varchar(255) parameter_display_value
   bit is_manual
   int id
}
class SORegistryHistory {
   int ParticipantID
   bit soRegistry
   date soRegistryDate
   datetime timeCreated
   int id
}
class Service {
   int ctid
   varchar(250) serviceName
   varchar(3000) serviceDescription
   int serviceTypeId
   datetime timeCreated
   datetime timeRetired
   bit allowUnder18
   int id
}
class ServicesDashboard {
   int rowId
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int employeeId
   varchar(152) employeeName
   int programid
   varchar(50) programName
   int serviceTypeId
   int serviceId
   varchar(250) serviceName
   datetime serviceDate
   bit HMIS
   int quantity
   varchar(300) comment
   int noteId
   int GenderId
   varchar(50) genderName
   int ServiceLocationId
   varchar(2000) serviceLocation
}
class ServicesDashboard_ADHTemporaryGoLiveDeprecated {
   int rowId
   int participantId
   int isActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int employeeId
   varchar(152) employeeName
   int programid
   varchar(50) programName
   int serviceTypeId
   int serviceId
   varchar(250) serviceName
   date serviceDate
   bit HMIS
   int quantity
   varchar(300) comment
}
class Status {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class StorageBinsLog {
   varchar(2) col
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   datetime expireOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   datetime cancelledOn
   int cancelledByStaffEmployeeId
   int id
}
class StorageBinsXOptions {
   varchar(5) xValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class StorageBinsYOptions {
   varchar(5) yValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class Suspension {
   int incidentLogId
   int participantId
   int suspensionTypeId
   int suspensionTypeIdRevised
   varchar(3000) suspensionNotes
   datetime timeCreated
   datetime dateBegin
   datetime dateEnd
   datetime dateEndRevised
   bit reinstateRequired
   datetime dateReinstated
   varchar(50) userName
   int LocationTypeID
   int Duration
   int DurationRevised
   int id
}
class SuspensionDashboard {
   int id
   int participantId
   int isActive
   bit suspensionActive
   varchar(152) name
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickName
   varchar(11) ssn
   int incidentLogID
   int suspensionTypeId
   int suspensionTypeIdRevised
   varchar(30) suspensionTypeName
   varchar(30) suspensionTypeNameRevised
   varchar(3000) suspensionNotes
   int Duration
   int DurationRevised
   datetime dateBegin
   datetime DateEnd
   datetime DateEndRevised
   bit reinstateRequired
   datetime dateReinstated
}
class SuspensionType {
   varchar(30) suspensionTypeName
   varchar(500) suspensionTypeDescription
   varchar(30) suspensionTypeDuration
   datetime timeCreated
   int id
}
class TaskActivityLog {
   int participantId
   varchar(250) activityType
   varchar(250) activityDescription
   datetime timeCreated
   varchar(250) status
   int id
}
class Tasks {
   int participantId
   int taskTypeId
   nvarchar(50) title
   datetime dueDate
   int staffId
   int assignerId
   int priority
   int statusId
   nvarchar(max) notes
   datetime timeCreated
   datetime timeRetired
   datetime completedDate
   int id
}
class incomeSources {
   varchar(60) source
   datetime timeCreated
   int id
}
class services {
   int participantId
   int employeeId
   int programid
   int Serviceid
   datetime timeCreated
   varchar(60) userName
   bit HMIS
   int quantity
   varchar(300) comment
   int ServiceLocationId
   int id
}
class taskType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}
class vwParticipantDetails {
   int participantId
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime participantTimeCreated
   datetime participantTimeRetired
   bit suspensionActive
   datetime timeRegistered
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime Expr2
   date timeDeceased
   date Expr3
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
}
class vwStorageBinsLogDetails {
   int id
   varchar(2) col
   int bin
   int participantId
   datetime createdOn
   datetime startOn
   datetime expireOn
   int exitAction
   datetime exitedOn
   int exitedByStaffEmployeeId
   varchar(50) exitedByFirstName
   varchar(50) exitedByLastName
   varchar(50) participantFirstName
   varchar(50) participantMiddleName
   varchar(50) participantLastName
   varchar(50) exitedByMiddleName
   varchar(50) cancelledByFirstName
   varchar(50) cancelledByMiddleName
   varchar(50) cancelledByLastName
   int cancelledByStaffEmployeeId
   datetime cancelledOn
}

CampusStore  -->  Participant : ParticipantId
CaseManager  -->  Employee : EmployeeId
CaseNotes  -->  Employee : employeeId
CaseNotes  -->  Participant : participantId
CaseNotesServices  -->  CaseNotes : CaseNotesId
CaseNotesServices  -->  services : ServicesId
CaseNotesTypes  -->  CaseNoteType : CaseNoteTypeID
CaseNotesTypes  -->  CaseNotes : CaseNotesId
ChronicHomelssHistory  -->  Participant : ParticipantID
DrugScreenLog  -->  DrugScreenReason : drugscreenreasonid
DrugScreenLog  -->  DrugScreenType : drugScreenTypeId
DrugScreenLog  -->  Employee : employeeId
DrugScreenLog  -->  Employee : providerId
DrugScreenLog  -->  Participant : participantId
Employee  -->  Human : humanId
Enrollments  -->  Participant : particpantId
Enrollments  -->  Program : programId
EventAttendance  -->  EventSchedule : scheduleId
EventAttendance  -->  Participant : participantId
EventNotes  -->  Events : eventId
EventSchedule  -->  Events : eventId
EventSelectedAttendeeCategories  -->  Events : eventId
EventSelectedFacilitators  -->  Events : eventId
EventSheduleSelectedFacilitators  -->  EventSchedule : scheduleId
EventWeeklyScheduleNote  -->  EventLocations : locationId
Events  -->  EventCategories : categoryId
Events  -->  EventLocations : locationId
IncidentAttendeeLog  -->  Human : humanId
IncidentAttendeeLog  -->  IncidentAttendeeType : incidentAttendeeTypeId
IncidentAttendeeLog  -->  IncidentLog : incidentLogId
IncidentLog  -->  Employee : employeeId
IncidentLog  -->  IncidentLocationType : IncidentLocationTypeID
IncidentLog  -->  Participant : ParticipantID
IncidentLogType  -->  IncidentLog : IncidentLogId
IncidentLogType  -->  IncidentType : IncidentTypeId
Provider  -->  ProviderType : providerTypeId
Referral  -->  Participant : ParticipantId
Referral  -->  Program : ProgramId
Referral  -->  Provider : ProviderId
Referral  -->  ReferralStatus : Status_Id
Referral  -->  ReferralType : Type_Id
ReferralLog  -->  Referral : ReferralId
ReferralLog  -->  ReferralStatus : ReferralStatus_ID
ReferralLog  -->  ReferralType : ReferralType_ID
ReinstatementLog  -->  Participant : participantId
ReinstatementLog  -->  Suspension : suspensionId
ReinstatementLog  -->  SuspensionType : suspensionTypeId
SORegistryHistory  -->  Participant : ParticipantID
Suspension  -->  IncidentLocationType : LocationTypeID
Suspension  -->  IncidentLog : incidentLogId
Suspension  -->  Participant : participantId
Suspension  -->  SuspensionType : suspensionTypeId
Tasks  -->  Human : assignerId
Tasks  -->  Human : staffId
Tasks  -->  Participant : participantId
Tasks  -->  Priority : priority
Tasks  -->  Status : statusId
Tasks  -->  taskType : taskTypeId
services  -->  Employee : employeeId
services  -->  Participant : participantId
services  -->  Program : programid
services  -->  Service : Serviceid
```

***

## shelter

```mermaid
classDiagram
direction BT
class ActivityLog {
   int locationId
   varchar(250) activityType
   varchar(1000) activityDescription
   datetime timeCreated
   int referenceId
   int id
}
class Attendance_KPI_PreviousSeason {
   int seasonId
   int active_Congregations
   int active_Participants
   int totalBeds
   int nov_attendance
   int dec_attendance
   int jan_attendance
   int feb_attendance
   int march_attendance
   int id
}
class ColdWeatherReportData {
   nvarchar(200) month
   int year
   datetime monthDate
   varchar(10) dayOfWeek
   int ghBeds
   int ghUtilization
   int congregationalBeds
   int congregationalBedsUtilization
   int totalBedsCapacityRITI
   int totalBedsUtilizedRITI
   int addedBeds
   int unUtilizedBeds
   varchar(500) notes
   bit isCold
   int overflowShelter
   int id
}
class ColdWeatherReportSettings {
   nvarchar(200) settingName
   int settingValue
   int id
}
class CongregationLog {
   int locationId
   datetime actionDate
   int actionBy
   varchar(50) action
   varchar(500) actionFields
   varchar(250) userName
   int id
}
class Coordinator {
   int humanId
   int locationId
   bit isPrimary
   datetime timeCreated
   datetime timeRetired
   varchar(5000) notes
   int id
}
class Frequency {
   int locationId
   int frequencyTypeId
   datetime timeCreated
   datetime timeRetired
   int id
}
class FrequencyType {
   varchar(30) frequencyType
   datetime timeCreated
   datetime timeRetired
   int id
}
class Gender {
   nvarchar(50) genderAccepted
   int id
}
class HostLocationType {
   varchar(30) HostLocationType
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMore {
   nvarchar(30) HostMoreOption
   datetime timeCreated
   datetime timeRetired
   int id
}
class HostMoreLocation {
   int locationId
   int seasonId
   int hostMoreId
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class Location {
   int congregationId
   bit hostLocal
   varchar(100) locationName
   nvarchar(70) addressLine1
   nvarchar(70) addressLine2
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationNotes {
   int locationId
   varchar(1000) note
   datetime timeCreated
   datetime timeRetired
   int id
}
class LocationRegistrationDetails {
   int locationId
   int seasonId
   int genderId
   int transportTypeId
   int transportCapacity
   int frequencyTypeId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(3000) scheduleDaysOfTheYear
   varchar(80) congregationStreet
   varchar(80) congregationStreet2
   varchar(80) congregationCity
   varchar(80) congregationState
   int congregationZip
   varchar(80) congregationPhone
   int congregationProviderId
   varchar(80) hostLocationStreet
   varchar(80) hostLocationStreet2
   varchar(80) hostLocationCity
   varchar(80) hostLocationState
   int hostLocationZip
   bit hostLocal
   int primaryCoordHumanId
   varchar(5000) primaryCoordNotes
   varchar(40) primaryCoordPrefCommunication
   int secondaryCoordHumanId
   varchar(5000) secondaryCoordNotes
   varchar(40) secondaryCoordPrefCommunication
   varchar(3000) hostMoreIds
   varchar(10) pickupTime
   int id
}
class LocationSeasonal {
   int locationId
   int seasonId
   int genderId
   int transportId
   int frequencyId
   int hostLocationTypeId
   tinyint nights
   int beds
   bit accessible
   bit families
   bit extraShortNotice
   bit stairs
   bit smoking
   bit reminderCall
   bit showers
   bit clothing
   bit laundry
   bit sackLunches
   bit breakfast
   bit dinner
   bit haircuts
   bit hygieneItems
   bit otherService
   varchar(100) otherServiceList
   varchar(3000) serviceNotes
   datetime timeCreated
   datetime timeRetired
   varchar(3000) notes
   varchar(300) partners
   varchar(3000) scheduleComments
   varchar(100) otherHostMore
   int bedsProjected
   int bedsActual
   int dateSelectionPattern
   varchar(20) dateSelectionDays
   varchar(10) pickupTime
   datetime BedsCapacityVsAllotmentEmail
   datetime IncompleteRegistrationEmail
   int id
}
class Participant {
   int humanId
   int caseManagerId
   int intakeLogId
   int trackId
   datetime timeCreated
   datetime timeRetired
   bit suspensionActive
   datetime timeRegistered
   datetime timeUpdated
   int id
}
class Priority {
   nvarchar(50) priority
   int id
}
class Program {
   int ctid
   varchar(50) programName
   varchar(3000) programDescription
   bit autoEnroll
   datetime timeCreated
   datetime timeRetired
   bit isResidential
   bit allowUnder18
   int id
}
class Provider {
   varchar(500) locationDescription
   varchar(80) providerName
   varchar(500) website
   varchar(80) street
   varchar(80) street2
   varchar(80) city
   varchar(80) state
   int zipCode
   varchar(80) phone
   varchar(80) email
   varchar(80) contactName
   varchar(80) contactPhone
   varchar(80) contactEmail
   datetime timeCreated
   datetime timeRetired
   int providerTypeId
   int id
}
class ProviderType {
   varchar(200) providerTypeName
   varchar(500) providerTypeDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Schedule {
   int locationId
   int seasonId
   int genderId
   int totalBeds
   int reservedBeds
   int dayOfYear
   varchar(3000) notes
   datetime timeCreated
   datetime timeUpdated
   datetime timeCancelled
   datetime timeRetired
   varchar(50) HostLocationType
   int id
}
class ScheduleParticipant {
   int participantId
   int scheduleId
   int locationId
   int seasonId
   int dayOfYear
   datetime timeCreated
   datetime timeRetired
   int id
}
class Seasons {
   nvarchar(50) Seasons
   int id
}
class Settings {
   nvarchar(50) settingName
   nvarchar(max) settingValue
   datetime timeCreated
   datetime timeRetired
   int id
}
class ShelterTickets {
   date datePrinted
   int regularTickets
   int plusTickets
   int doublePlusTickets
   int ifRoomTickets
   datetime timeCreated
   datetime timeRetired
   int id
}
class Status {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class Support {
   nvarchar(50) title
   int locationId
   int ticketTypeId
   datetime dueDate
   datetime completedDate
   int statusId
   nvarchar(100) congregationNotes
   nvarchar(100) RITINotes
   int staffId
   int priority
   nvarchar(100) Contact
   datetime timeCreated
   datetime timeRetired
   int id
}
class SupportStatus {
   nvarchar(50) Status
   datetime timeCreated
   datetime timeRetired
   int id
}
class Tasks {
   int locationId
   int taskTypeId
   nvarchar(50) title
   datetime dueDate
   int staffId
   int priority
   int statusId
   nvarchar(max) notes
   datetime timeCreated
   datetime timeRetired
   nvarchar(255) contact
   datetime completedDate
   int assignerId
   int participantId
   int id
}
class TotalBedsPerCongregation {
   varchar(100) locationName
   int seasonId
   int totalBeds
   int id
}
class Transport {
   int locationId
   int transportTypeId
   int capacity
   datetime timeCreated
   datetime timeRetired
   int id
}
class TransportType {
   varchar(100) transportType
   datetime timeCreated
   datetime timeRetired
   int id
}
class WaitList {
   int participantid
   int WaitListProgramId
   text details
   datetime dateadded
   datetime dateremoved
   int id
}
class WaitListPrograms {
   int programId
   datetime timeCreated
   datetime timeRetired
   int providerId
   int id
}
class WaitListSnapshot {
   int totalPeopleOnWaitlist
   date snapshotDate
   int id
}
class WaitListView {
   int waitlist_id
   int waitlist_program_id
   varchar(50) program_name
   datetime date_added
   int participant_id
   varchar(50) FirstName
   varchar(50) MiddleName
   varchar(50) LastName
   date BirthDate
   int RaceId
   varchar(60) Race
   int GenderId
   varchar(50) Gender
   text Notes
}
class taskType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}
class ticketType {
   nvarchar(50) type
   datetime timeCreated
   datetime timeRetired
   int id
}

Coordinator  -->  Human : humanId
Coordinator  -->  Location : locationId
Frequency  -->  FrequencyType : frequencyTypeId
Frequency  -->  Location : locationId
HostMoreLocation  -->  HostMore : hostMoreId
HostMoreLocation  -->  Location : locationId
HostMoreLocation  -->  Seasons : seasonId
LocationNotes  -->  Location : locationId
LocationSeasonal  -->  Frequency : frequencyId
LocationSeasonal  -->  Gender : genderId
LocationSeasonal  -->  HostLocationType : hostLocationTypeId
LocationSeasonal  -->  Location : locationId
LocationSeasonal  -->  Seasons : seasonId
LocationSeasonal  -->  Transport : transportId
Provider  -->  ProviderType : providerTypeId
Schedule  -->  Gender : genderId
Schedule  -->  Location : locationId
Schedule  -->  Schedule 
Schedule  -->  Seasons : seasonId
ScheduleParticipant  -->  Location : locationId
ScheduleParticipant  -->  Participant : participantId
ScheduleParticipant  -->  Schedule : scheduleId
ScheduleParticipant  -->  Seasons : seasonId
Support  -->  Human : staffId
Support  -->  Location : locationId
Support  -->  Priority : priority
Support  -->  SupportStatus : statusId
Support  -->  ticketType : ticketTypeId
Tasks  -->  Human : staffId
Tasks  -->  Location : locationId
Tasks  -->  Priority : priority
Tasks  -->  Status : statusId
Tasks  -->  taskType : taskTypeId
Transport  -->  Location : locationId
Transport  -->  TransportType : transportTypeId
WaitList  -->  Participant : participantid
WaitList  -->  WaitListPrograms : WaitListProgramId
WaitListPrograms  -->  Program : programId
WaitListPrograms  -->  Provider : providerId
```

***

## staff

```mermaid
classDiagram
direction BT
class Employee {
   int humanId
   varchar(10) ctid
   varchar(60) jobTitle
   varchar(60) username
   bit isFacilitator
   datetime timeCreated
   datetime timeRetired
   datetime timeUpdated
   bit assignments
   int id
}
class Human {
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime timeCreated
   date timeDeceased
   date timeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   varchar(25) breezeId
   varchar(3000) notes
   varchar(50) employment_type
   varchar(50) substanceAbuseType
   bit mentalHealth
   bit chronicHealthCoditions
   bit physicalDisability
   bit developmentalDisability
   bit substanceAbuse
   date lastHmisUpdateDate
   varchar(100) lastHmisUpdateBy
   int viSpidatScore
   date viSpidatAssessmentDate
   bit vaHealthcareEligible
   int incomeSourceID
   float incomeAmount
   date incomeStartDate
   int biracialId
   bit viSpidatOnFile
   int additional_incomeSourceID
   float additional_incomeAmount
   bit foodStamps
   int hmis_number
   int id
}
class Location {
   int congregationId
   bit hostLocal
   varchar(100) locationName
   nvarchar(70) addressLine1
   nvarchar(70) addressLine2
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int id
}
class Places {
   int siteId
   varchar(200) placeName
   varchar(5000) placeDescription
   bit isWS
   int locationId
   varchar(70) street
   varchar(30) city
   varchar(20) state
   int zipCode
   datetime timeCreated
   datetime timeRetired
   int facilitatorId
   int id
}
class Sites {
   varchar(200) siteName
   varchar(5000) siteDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Skills {
   varchar(200) skillName
   varchar(5000) skillDescription
   datetime timeCreated
   datetime timeRetired
   int id
}
class Volunteer {
   int humanId
   datetime timeCreated
   datetime timeUpdated
   datetime timeRetired
   varchar(2000) notes
   varchar(30) username
   int id
}
class vwEmployeeDetails {
   int employeeId
   int humanId
   varchar(60) jobTitle
   varchar(50) firstName
   varchar(50) middleName
   varchar(50) lastName
   varchar(50) nickname
   varchar(30) suffix
   date dob
   int familyId
   varchar(30) phone
   varchar(60) email
   varchar(50) emergencyContactName
   varchar(30) emergencyContactPhone
   varchar(60) emergencyContactEmail
   datetime humanTimeCreated
   date timeDeceased
   date humanTimeRetired
   varchar(70) street
   varchar(40) city
   varchar(40) state
   int zipCode
   varchar(40) altPhone
   varchar(40) preferredCommunication
   int pictureId
   int CTID
   char(9) SSN
   smallint dobQuality
   varchar(200) employer
   varchar(200) school
   int congregationId
   int ssnQualityId
   int genderId
   int raceId
   int hohRelationshipId
   int communicationTypeId
   int dobQualityId
   int ethnicityId
   int disabilityTypeId
   int veteranStatusId
   int emergencyContactTypeId
   int InsuranceTypeID
   bit trimorbid
   bit chronicHomeless
   bit sexOffendRegistry
   bit mailService
   bit fullRegistration
   datetime employeeTimeRetired
   datetime employeeTimeCreated
}

Employee  -->  Human : humanId
Places  -->  Location : locationId
Places  -->  Sites : siteId
Volunteer  -->  Human : humanId
```

***
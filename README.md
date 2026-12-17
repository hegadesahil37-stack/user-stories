# user-stories
assignment 2
# Assignment 2: User Stories and Acceptance Criteria

## Project Title
**Student Activity Management System**

## 1. Problem Statement
An educational institution wants to develop a Student Activity Management System to manage cultural and sports events. Students should be able to create accounts, view events, and register for activities. Administrators should manage events and student registrations. Faculty coordinators should monitor participation, while management should review reports.

## 2. Objectives
- Identify the stakeholders and understand their needs.
- Write clear user stories in the standard Agile format.
- Define testable acceptance criteria using Given–When–Then.
- Prepare Definition of Ready (DoR) and Definition of Done (DoD) checklists.
- Organise the requirements using a GitHub Project Board.

## 3. Stakeholder Identification

| No. | Stakeholder | Role / Responsibility | Main Need |
|---:|---|---|---|
| 1 | Student | Registers, views activities, and joins events. | Find interesting events and register easily. |
| 2 | Administrator | Creates, edits, publishes, and cancels events; approves registrations. | Manage activities and control registrations. |
| 3 | Faculty Coordinator | Monitors event participation and attendance. | Track student involvement accurately. |
| 4 | System Tester | Tests the system and verifies acceptance criteria. | Ensure features work correctly and defects are reported. |
| 5 | Management | Reviews event and participation reports. | Make decisions using reliable summaries. |

## 4. User Story Backlog
The following user stories are written using the format: **As a `<role>`, I want `<goal>`, so that `<benefit>`.**

| ID | User Story Summary | Priority | Stakeholder |
|---|---|---|---|
| US-01 | Student registration | High | Student |
| US-02 | Secure student login | High | Student |
| US-03 | View upcoming events | High | Student |
| US-04 | Search and filter events | Medium | Student |
| US-05 | Register for an event | High | Student |
| US-06 | Cancel an event registration | Medium | Student |
| US-07 | Create a new event | High | Administrator |
| US-08 | Update or cancel an event | High | Administrator |
| US-09 | View participation reports | Medium | Faculty Coordinator |
| US-10 | Export event reports | Low | Management |

### US-01: Student Registration
**User story:** As a student, I want to create an account using my student details, so that I can access the Student Activity Management System.

**Acceptance criteria**
1. **Given** the student is on the registration page, **When** the student enters all required valid details and submits the form, **Then** the system creates an account and displays a success message.
2. **Given** an account already exists with the entered email address or student ID, **When** the student submits the registration form, **Then** the system rejects the duplicate account and displays a helpful message.
3. **Given** one or more required fields are missing or invalid, **When** the student submits the form, **Then** the system highlights the invalid fields and does not create the account.

### US-02: Secure Student Login
**User story:** As a registered student, I want to log in securely, so that I can access my personal account and event services.

**Acceptance criteria**
1. **Given** the student has an active registered account, **When** the student enters the correct email/student ID and password, **Then** the system authenticates the student and opens the student dashboard.
2. **Given** the student enters an incorrect password, **When** the student submits the login form, **Then** the system denies access and displays an error message without revealing the password.
3. **Given** the student leaves a required login field empty, **When** the student submits the form, **Then** the system requests the missing information and does not log in the student.

### US-03: View Upcoming Events
**User story:** As a student, I want to view upcoming cultural and sports events, so that I can choose activities in which I am interested.

**Acceptance criteria**
1. **Given** the student is logged in, **When** the student opens the Events page, **Then** the system displays published upcoming events with their title, date, time, venue, and available seats.
2. **Given** no upcoming event is available, **When** the student opens the Events page, **Then** the system displays a clear message that no upcoming events are available.

### US-04: Search and Filter Events
**User story:** As a student, I want to search and filter events by name, category, or date, so that I can find suitable activities quickly.

**Acceptance criteria**
1. **Given** the student is on the Events page, **When** the student enters an event name in the search box, **Then** the system displays events matching the search text.
2. **Given** events from multiple categories are available, **When** the student selects a category or date filter, **Then** the system displays only events matching the selected filter.
3. **Given** no event matches the search or filter, **When** the search is applied, **Then** the system displays a “No matching events found” message.

### US-05: Register for an Event
**User story:** As a student, I want to register for an available event, so that my participation is recorded.

**Acceptance criteria**
1. **Given** the student is logged in and an event has available seats, **When** the student selects Register, **Then** the system saves the registration and displays a confirmation message.
2. **Given** the student has already registered for the same event, **When** the student tries to register again, **Then** the system prevents duplicate registration and displays an appropriate message.
3. **Given** the event has reached its maximum capacity, **When** the student selects Register, **Then** the system does not create a registration and informs the student that the event is full.

### US-06: Cancel an Event Registration
**User story:** As a student, I want to cancel my event registration, so that I can release my seat when I am unable to attend.

**Acceptance criteria**
1. **Given** the student has an active registration for an event and cancellation is allowed, **When** the student confirms cancellation, **Then** the system changes the registration status to Cancelled and updates the available seat count.
2. **Given** the student has no active registration for the selected event, **When** the student opens the registration details, **Then** the system does not show an active cancellation option.

### US-07: Create a New Event
**User story:** As an administrator, I want to create a new cultural or sports event, so that students can view and join the activity.

**Acceptance criteria**
1. **Given** the administrator is logged in and has event-management permission, **When** the administrator enters valid event details and selects Save, **Then** the system creates the event.
2. **Given** required event information such as title, date, time, or venue is missing, **When** the administrator submits the form, **Then** the system displays validation messages and does not save the event.
3. **Given** an event is saved as Draft, **When** the administrator has not published it, **Then** the event is not displayed in the student-facing upcoming-events list.

### US-08: Update or Cancel an Event
**User story:** As an administrator, I want to update or cancel an event, so that students receive accurate event information.

**Acceptance criteria**
1. **Given** an existing event is available and the administrator has permission, **When** the administrator changes the event details and saves them, **Then** the system stores the updated details.
2. **Given** an event must be cancelled, **When** the administrator confirms the cancellation, **Then** the system marks the event as Cancelled and prevents new registrations.
3. **Given** the event details are updated or the event is cancelled, **When** a registered student views the event, **Then** the system displays the latest status and details.

### US-09: View Participation Reports
**User story:** As a faculty coordinator, I want to view event-wise student participation reports, so that I can monitor student involvement.

**Acceptance criteria**
1. **Given** the faculty coordinator is logged in with report-view permission, **When** the coordinator selects an event and opens its report, **Then** the system displays the event name, registered students, registration status, and participation totals.
2. **Given** a date range is selected, **When** the coordinator applies the date filter, **Then** the system displays report data only for events within that date range.
3. **Given** no participation data exists for the selected event or period, **When** the report is opened, **Then** the system displays a clear no-data message.

### US-10: Export Event Reports
**User story:** As a management user, I want to export event participation reports, so that I can review and share activity summaries.

**Acceptance criteria**
1. **Given** the management user is logged in and has report-export permission, **When** the user selects Export CSV, **Then** the system downloads a CSV file containing the currently filtered report data.
2. **Given** the report contains no records, **When** the user selects Export, **Then** the system explains that there is no data to export and does not generate an empty misleading report.
3. **Given** a user does not have export permission, **When** the user attempts to export a report, **Then** the system denies the action and displays an access-denied message.

## 5. Definition of Ready (DoR) and Definition of Done (DoD)
The detailed team checklists are available in [`docs/DoR_DoD.md`](docs/DoR_DoD.md).

### Definition of Ready – summary
A story is Ready when its description is clear, its stakeholder and business value are known, acceptance criteria are testable, dependencies are identified, and the team has estimated and prioritised it.

### Definition of Done – summary
A story is Done only when its implementation is complete, code has been reviewed, acceptance criteria pass, tests pass, no critical defects remain, documentation is updated, and the agreed deployment/release checks are completed.

## 6. Agile Board Mapping
The stories are intended to be tracked in a GitHub Projects Board with these columns:

- **Backlog** – ideas or stories not yet selected for work.
- **To Do** – stories accepted for upcoming work and meeting the DoR.
- **In Progress** – stories currently being developed.
- **Review** – stories awaiting code review, testing, or stakeholder validation.
- **Done** – stories that satisfy the complete DoD.

The board diagram and suggested initial mapping are in [`docs/Agile_Board.md`](docs/Agile_Board.md).

> **Important:** The status values in a real board must reflect the team's actual progress. Do not move a story to Done unless the DoD has genuinely been met. For a newly created documentation-only assignment, it is acceptable to keep the software stories in Backlog until implementation begins.

## 7. Tools Used
- GitHub Repository – to store Agile documentation.
- GitHub Issues – to record individual user stories.
- GitHub Projects (Board view) – to track story status.
- Markdown – to prepare and maintain the assignment documents.

## 8. Conclusion
This assignment identifies the key stakeholders of the Student Activity Management System and converts their needs into ten clear user stories. Given–When–Then acceptance criteria make the expected behaviour measurable and testable. The DoR and DoD checklists provide a common understanding of readiness and completion. A GitHub Project Board helps the team organise and monitor the work transparently.

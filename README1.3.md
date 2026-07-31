# Ollopa AMS — Master and Role-Based ERD Reference

## Purpose

This document contains the Ollopa Attendance Management System master ERD, role-scoped ERDs, entity definitions, relationships, Figma field mappings, permissions, constraints, and derived-field calculations.

A role-scoped ERD is a view of the same shared database. It does not represent a separate database. Entities are included when the role can directly read, create, update, delete, or operationally use their records.

## ERD Scope Definitions

| Scope | Meaning |
|---|---|
| Own | Records belonging to the signed-in user |
| Team | Records connected to the supervisor through `supervisor_id` |
| Organization | Authorized records across all departments and teams |
| Configuration | Shared definitions such as departments, teams, shifts, leave types, and roles |
| Write-only | The role can create a record but cannot directly read the collection |

## Master ERD

The master ERD contains all entities, fields, keys, and relationships used by the system.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name
        number role_level
        string description
    }
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    POSITIONS {
        string id PK
        string position_name
        string department_id FK
        string description
        string status
        timestamp created_at
        timestamp updated_at
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deactivated_at
        string deactivated_by FK
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider
        boolean is_primary
        timestamp created_at
        timestamp updated_at
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status
        timestamp created_at
        timestamp updated_at
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string password_hash
        boolean email_verified
        timestamp last_login_at
        timestamp password_changed_at
        timestamp created_at
        timestamp updated_at
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp revoked_at
        timestamp created_at
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name
        string holiday_date
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK
        timestamp created_at
        timestamp updated_at
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status
        string verification_reason
        string verified_by FK
        timestamp verified_at
        string last_corrected_by FK
        timestamp last_corrected_at
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days
        string leave_duration
        string reason
        string status
        string approved_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    APPEAL_TYPES {
        string id PK
        string type_code
        string type_name
        boolean requires_attendance
        string status
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string reviewed_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
        timestamp created_at
        timestamp updated_at
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at
    }
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ TEAM_MEMBERSHIPS : "joins"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_IMAGES : "has images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "receives"
    USERS ||--o| USER_AUTHENTICATIONS : "has local credentials"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "issues reset tokens"
    USERS ||--o{ USER_SESSIONS : "opens sessions"
    USERS ||--o{ HOLIDAYS : "manages"
    SHIFTS ||--o{ USERS : "is default for"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "receives"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources"
    USERS ||--o{ ATTENDANCE : "records"
    USERS ||--o{ ATTENDANCE : "verifies or corrects"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    APPEAL_TYPES ||--o{ APPEALS : "classifies"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

## Entity Summary

| Entity | ERD Purpose |
|---|---|
| `ROLES` | Defines system roles and their levels |
| `DEPARTMENTS` | Represents organizational departments |
| `POSITIONS` | Defines department-scoped job titles independently from authorization roles |
| `TEAMS` | Groups users under a department and supervisor |
| `TEAM_MEMBERSHIPS` | Preserves current and historical team membership assignments |
| `USERS` | Stores workforce profile, current scope, role, account expiration, lifecycle, and deactivation data |
| `USER_IMAGES` | Stores user image URLs and their source; supports one designated primary image per user |
| `INTERNSHIP_ASSIGNMENTS` | Stores an applicable user's approved internship/OJT dates and daily required-hour rule independently from authorization role |
| `USER_AUTHENTICATIONS` | Stores one local password credential record per user, email-verification state, password-change time, and last successful login |
| `PASSWORD_RESET_TOKENS` | Stores hashed, expiring, single-use password-reset attempts without storing the raw token |
| `USER_SESSIONS` | Stores sign-in, last-seen, sign-out, and session status data used to derive presence |
| `SHIFTS` | Defines reusable work schedules |
| `HOLIDAYS` | Stores organization, department, or team calendar exceptions used by Admin CRUD and hour calculations |
| `USER_SHIFT_ASSIGNMENTS` | Assigns one shift to a user for a specific schedule date |
| `ATTENDANCE` | Stores daily time-in/out, credited hours, sources, verification decision/reason, and last-correction data |
| `LEAVE_TYPES` | Defines available leave categories |
| `LEAVE_REQUESTS` | Stores user leave requests, decision reason, and review timeline |
| `LEAVE_REQUEST_ATTACHMENTS` | Stores uploaded supporting files for leave requests |
| `APPEAL_TYPES` | Defines controlled appeal types and whether they require an attendance record |
| `APPEALS` | Stores typed attendance correction/dispute requests, summary, decision reason, and review timeline |
| `APPEAL_ATTACHMENTS` | Stores uploaded supporting files for attendance appeals |
| `TIME_MOTION_ENTRIES` | Stores hourly work activities and notes linked to an attendance record |
| `NOTIFICATIONS` | Stores user-facing request, approval, attendance, and system notifications |
| `LOGS` | Stores operational activity records |

## Figma-to-ERD Field Mapping

| Figma field or component | ERD source | Mapping type |
|---|---|---|
| Full Name | `USERS.first_name`, `USERS.last_name` | Stored |
| Work Email / Login Identifier | `USERS.email` | Stored, unique |
| Password | Verified against `USER_AUTHENTICATIONS.password_hash` | Security-sensitive relationship; plain text is never stored |
| Forgot Password Link / Link Expired / Link Used | `PASSWORD_RESET_TOKENS.token_hash`, `expires_at`, `used_at` | Stored recovery state |
| Role | `USERS.role_id -> ROLES.role_name` | Relationship |
| Department | `USERS.department_id -> DEPARTMENTS.department_name` | Relationship |
| Team | `USERS.current_team_id -> TEAMS.team_name` | Relationship |
| Team Member List | `TEAM_MEMBERSHIPS` | Stored history |
| Supervisor | `USERS.supervisor_id` or `TEAMS.supervisor_id` | Relationship |
| Position / Job Title | `USERS.position_id -> POSITIONS.position_name` | Relationship |
| Account Valid Until | `USERS.access_expires_at` | Stored |
| Active / Inactive / Expired | `USERS.status` | Stored |
| Online / Offline | `USER_SESSIONS.status`, `USER_SESSIONS.last_seen_at` | Derived |
| Profile Image | Primary `USER_IMAGES` row | Relationship |
| Required Internship Period | `INTERNSHIP_ASSIGNMENTS.start_date`, `end_date`, `daily_required_hours` | Stored |
| Weekly Shift Cell | `USER_SHIFT_ASSIGNMENTS.schedule_date`, `shift_id` | Stored |
| Normal / Half Day AM / Half Day PM | `SHIFTS.shift_name`, `start_time`, `end_time` | Relationship |
| Shift Applied to Attendance | `ATTENDANCE.shift_assignment_id`, with `ATTENDANCE.shift_id` as the applied shift | Optional dated-assignment relationship plus stored applied shift |
| Holiday Name and Date | `HOLIDAYS.holiday_name`, `holiday_date` | Stored |
| Attendance Date / Time In / Time Out | `ATTENDANCE.attendance_date`, `time_in`, `time_out` | Stored |
| Hours Rendered | `ATTENDANCE.work_hours` | Stored |
| Verified By | `ATTENDANCE.verified_by`, `verified_at`, `verification_status` | Stored |
| Verification Denial Reason | `ATTENDANCE.verification_reason` | Stored; required when verification is denied |
| Attendance Correction Actor | `ATTENDANCE.last_corrected_by`, `last_corrected_at` | Stored |
| Appeal Type | `APPEALS.appeal_type_id -> APPEAL_TYPES.type_name` | Relationship |
| Appeal Summary / Details | `APPEALS.summary`, `reason` | Stored |
| Rejection Reason | `APPEALS.decision_reason` or `LEAVE_REQUESTS.decision_reason` | Stored |
| Submitted / Review / Decision Time | `submitted_at`, `review_started_at`, `decided_at` | Stored |
| Supporting Document | `APPEAL_ATTACHMENTS` or `LEAVE_REQUEST_ATTACHMENTS` | Relationship |
| Notification Bell Data | `NOTIFICATIONS` | Stored |
| Time and Motion Hour / Entry / Notes | `TIME_MOTION_ENTRIES.start_time`, `end_time`, `entry_type`, `notes` | Stored |
| Planned Required Hours | Eligible assignment dates × `daily_required_hours` | Derived |
| Remaining Hours | `max(0, planned_required_hours - sum(ATTENDANCE.work_hours))` | Derived |
| Completion Percentage | `credited_attendance_hours / planned_required_hours × 100` | Derived |
| Attendance Rate | `qualifying_present_dates / eligible_scheduled_dates × 100` | Derived |
| Employee, Team, Attendance, and Request Counts | Aggregate queries over their source entities | Derived |

## Supervisor Page Figma-to-ERD Mapping

| Supervisor UI element, field, or action | ERD source or rule | Classification |
|---|---|---|
| Sidebar profile image, name, and email | Primary `USER_IMAGES` row; `USERS.first_name`, `last_name`, `email` | Relationship / stored |
| Header search, sidebar collapse, and menu controls | Client-side navigation and query controls | UI-only |
| Notification bell | `NOTIFICATIONS` for the signed-in supervisor | Stored |
| Dashboard Team Size | Count of active direct reports in `USERS` or active members of teams where `TEAMS.supervisor_id` is the supervisor | Derived |
| Dashboard Present Today / Absent Today | Current-date aggregate of scoped `ATTENDANCE.status` | Derived |
| Dashboard Average On-Time Rate | On-time scoped attendance rows divided by qualifying present rows for the selected date range | Derived |
| Dashboard Pending Approvals | Count of scoped `APPEALS` and `LEAVE_REQUESTS` where `status = pending` | Derived |
| Today at a Glance name, department, time in, and Details | `USERS`, `DEPARTMENTS`, and current-date `ATTENDANCE.time_in`; details query the same user/date record | Relationship / stored |
| Today status: Present | Current-date attendance has a qualifying time-in and is not superseded by approved leave | Derived |
| Today status: In Training | Current-date attendance is clocked in and has an active/current `TIME_MOTION_ENTRIES` activity | Derived |
| Today status: On Leave | An approved `LEAVE_REQUESTS` row covers the current date | Derived |
| Dashboard Department filter | `USERS.department_id -> DEPARTMENTS`; results remain restricted to the supervisor's authorized scope | Query filter |
| Live clock and greeting | Application clock and signed-in user profile | UI-only / relationship |
| Shift Window / Current Shift | Dated `USER_SHIFT_ASSIGNMENTS -> SHIFTS`, otherwise `USERS.default_shift_id -> SHIFTS` | Relationship |
| Awaiting Sign In / Signed In / Active | Derived from current-date `ATTENDANCE.time_in`, `time_out`, and status | Derived |
| Time In / Time Out buttons | Create/update the signed-in supervisor's current-date `ATTENDANCE` row and clock source | Write action |
| Recent Time In/Out Activities | Recent `ATTENDANCE.time_in` and `time_out` values ordered by date/time | Query |
| Appeal Pending / Accepted / Rejected cards | Scoped aggregate of `APPEALS.status`; Accepted is the UI label for canonical `approved` | Derived |
| Appeals / Today tabs | All scoped appeals versus `APPEALS.submitted_at` within the current local day | Query filter |
| Appeal list Name, Submitted Date, Type, Status, Reviewed By | `USERS`; `APPEALS.submitted_at`, `appeal_type_id`, `status`, `reviewed_by` | Relationship / stored |
| New Appeal Type | `APPEALS.appeal_type_id -> APPEAL_TYPES`; active UI options include Absent, Leave, Late, and Others | Relationship |
| New Appeal Attendance Date | Resolve the signed-in user and selected date to `APPEALS.attendance_id -> ATTENDANCE.id` when the selected type requires attendance | Relationship |
| Appeal Reason | `APPEALS.reason` | Stored |
| Supporting Document | `APPEAL_ATTACHMENTS` metadata plus controlled file storage | Relationship |
| Appeal filters: Date, Department, Status | `APPEALS.submitted_at`; appellant `USERS.department_id`; canonical `APPEALS.status` | Query filter |
| My Appeal History | `APPEALS` restricted to `user_id = signed-in user` | Query |
| Appeal detail profile, letter/reason, documents, reviewer, rejection reason | `USERS`, `ROLES`, `APPEALS`, `APPEAL_ATTACHMENTS`, and `APPEALS.decision_reason` | Relationship / stored |
| Accept Appeal | Set canonical `APPEALS.status = approved`, `reviewed_by`, and `decided_at` | Write action |
| Reject Appeal and Reason for Rejection | Set `APPEALS.status = rejected`, `reviewed_by`, `decision_reason`, and `decided_at` | Write action |
| Time and Motion Hour, Entry, and Notes | `TIME_MOTION_ENTRIES.start_time`, `end_time`, `entry_type`, and `notes` | Stored |
| Weekly Attendance chart, Total Hours, and Absences | Date-range aggregates of `ATTENDANCE` | Derived |
| Personal Attendance Total, Required, Remaining Hours, and Completion | `ATTENDANCE.work_hours` plus the approved `INTERNSHIP_ASSIGNMENTS` calculation rules; OJT metrics show N/A when the signed-in supervisor has no applicable assignment | Derived |
| Attendance date-range fields and CSV export | Query parameters over `ATTENDANCE`; CSV is generated from the filtered result | Query / generated output |
| Attendance Report search by name | Case-insensitive query over `USERS.first_name` and `last_name` within supervisor scope | Query filter |
| Attendance Report Name, Role, Team | `USERS -> ROLES` and `USERS.current_team_id -> TEAMS` | Relationship |
| Attendance Report Days Present and Total Hours | Count qualifying attendance dates and sum `ATTENDANCE.work_hours` | Derived |
| Attendance Report Team and Role filters | `USERS.current_team_id` and `USERS.role_id`; values do not expand authorization scope | Query filter |
| User Attendance Report profile | Primary `USER_IMAGES`; `USERS`, `ROLES`, `TEAMS`, and `DEPARTMENTS` | Relationship |
| Present, Absent, Late, and Half-day totals | Aggregates over canonical `ATTENDANCE.status` and `leave_duration` | Derived |
| Attendance row Date, Time In, Time Out, Hours, Status | `ATTENDANCE.attendance_date`, `time_in`, `time_out`, `work_hours`, `status` | Stored |
| Attendance Verification status | `ATTENDANCE.verification_status` | Stored |
| Verification filters: Pending, Verified, Denied | Canonical `ATTENDANCE.verification_status` values | Query filter |
| Verify Attendance | Set `verification_status = verified`, `verified_by`, `verified_at`, and clear `verification_reason` | Write action |
| Deny Attendance | Set `verification_status = denied`, `verified_by`, `verified_at`, and require `verification_reason` | Write action; reason input is missing from the reviewed Figma state |
| Daily / Weekly / Monthly / Yearly / Custom period | Date boundaries applied to `ATTENDANCE.attendance_date` | Query filter |

## Selected Workflow Rules

### Login and Password Recovery

1. The AMS uses local work-email and password authentication. `provider` and `provider_user_id` are not retained because the submitted Login and Forgot Password designs do not use SSO.
2. Login looks up `USERS.email`, verifies the submitted password against `USER_AUTHENTICATIONS.password_hash`, checks `USERS.status` and `access_expires_at`, resolves authorization through `USERS.role_id -> ROLES`, and updates `last_login_at` after success.
3. Password recovery always returns a generic response to the submitted email. For an eligible account, the system revokes earlier unused tokens and creates a `PASSWORD_RESET_TOKENS` row containing only a token hash, expiry, and creation time.
4. A reset is accepted only when the token hash matches, `expires_at` is in the future, and both `used_at` and `revoked_at` are null. Success updates `password_hash`, `password_changed_at`, and `used_at`.
5. A successful password reset sets `signed_out_at` and an inactive status on all active `USER_SESSIONS` rows for the user. The user must sign in again with the new password.

### Intern and Attendance Workflows

1. `LEAVE_REQUESTS.leave_type_id` requires an explicit active leave-type selection. It must not default to the first database row.
2. `LEAVE_REQUESTS.leave_duration` defaults to `full_day`, while the form must expose the approved full-day and half-day choices whenever they affect attendance credit.
3. When attendance is corrected, the system creates a `NOTIFICATIONS` row for the affected user with `notification_type = attendance_correction`, `related_record_type = attendance`, and `related_record_id = ATTENDANCE.id`.
4. `ATTENDANCE.shift_assignment_id` records the dated assignment that sourced the attendance row when one exists. `ATTENDANCE.shift_id` remains the applied shift, including when `USERS.default_shift_id` is used as the fallback.

### Supervisor Review and Reporting Workflows

1. Supervisor queries are always restricted to the signed-in user's own records and authorized direct reports. Selecting “All Departments,” “All Teams,” or “All Roles” never expands that scope.
2. Canonical `ATTENDANCE.status` values used by Supervisor filters are `present`, `absent`, `excused`, `half_day`, and `late`.
3. Canonical `ATTENDANCE.verification_status` values are `pending`, `verified`, and `denied`. A verification decision stores the actor in `verified_by` and the decision time in `verified_at`; `verification_reason` is required for `denied` and null for `verified`.
4. Canonical `APPEALS.status` values remain `pending`, `approved`, and `rejected`; the Supervisor UI label “Accepted” maps to `approved`.
5. The Supervisor New Appeal date resolves to the user's attendance row for that date when `APPEAL_TYPES.requires_attendance = true`. Types that do not require attendance may leave `attendance_id` null.
6. The appeal type displayed as “Leave” in the Supervisor Appeals module is an attendance appeal category, not a substitute for `LEAVE_REQUESTS`. Actual leave applications remain in `LEAVE_REQUESTS`.
7. CSV exports are generated from the authorized filtered query and do not require a persistent export entity unless asynchronous or retained exports are later approved.
8. Supervisor authorization does not imply an OJT requirement. Required, remaining, and completion metrics are calculated only when the signed-in supervisor has an applicable `INTERNSHIP_ASSIGNMENTS` row; otherwise those cards display N/A.

## Key Relationship Summary

| Parent Entity | Child Entity | Relationship |
|---|---|---|
| `ROLES` | `USERS` | A role classifies many users |
| `DEPARTMENTS` | `TEAMS` | A department contains many teams |
| `DEPARTMENTS` | `USERS` | A department contains many users |
| `DEPARTMENTS` | `SHIFTS` | A department owns many shifts |
| `DEPARTMENTS` | `POSITIONS` | A department defines many job positions |
| `DEPARTMENTS` | `HOLIDAYS` | A department may scope many holidays |
| `TEAMS` | `USERS` | A team is the current team for many users |
| `TEAMS` | `TEAM_MEMBERSHIPS` | A team has many current and historical memberships |
| `TEAMS` | `HOLIDAYS` | A team may scope many holidays |
| `POSITIONS` | `USERS` | A position may be assigned to many users |
| `USERS` | `TEAMS` | A user may supervise many teams |
| `USERS` | `TEAM_MEMBERSHIPS` | A user may have many historical team memberships |
| `USERS` | `USERS` | A supervisor may supervise many users |
| `USERS` | `USER_IMAGES` | A user may have multiple image records but at most one primary image |
| `USERS` | `INTERNSHIP_ASSIGNMENTS` | A user may have multiple historical internship assignments but only one active assignment for the same period |
| `USERS` | `USER_AUTHENTICATIONS` | A user has at most one local credential record; every active password-login account must have one |
| `USER_AUTHENTICATIONS` | `PASSWORD_RESET_TOKENS` | A local credential record may issue many reset attempts; each attempt expires and can be used at most once |
| `USERS` | `USER_SESSIONS` | A user may open many authentication sessions; presence is derived from active/last-seen sessions |
| `USERS` | `USER_SHIFT_ASSIGNMENTS` | A user may receive many date-specific shift assignments |
| `SHIFTS` | `USER_SHIFT_ASSIGNMENTS` | A shift definition may be used by many dated assignments |
| `USER_SHIFT_ASSIGNMENTS` | `ATTENDANCE` | A dated assignment may source at most one daily attendance row; the link is optional when the user's default shift is used |
| `SHIFTS` | `USERS` | A shift may be the default shift for many users |
| `USERS` | `ATTENDANCE` | A user may own, verify, or correct many attendance entries according to role scope |
| `SHIFTS` | `ATTENDANCE` | A shift may apply to many attendance entries |
| `USERS` | `LEAVE_REQUESTS` | A user may submit and approve leave requests |
| `LEAVE_TYPES` | `LEAVE_REQUESTS` | A leave type categorizes many requests |
| `LEAVE_REQUESTS` | `ATTENDANCE` | An approved half-day leave may cap attendance credit |
| `LEAVE_REQUESTS` | `LEAVE_REQUEST_ATTACHMENTS` | A leave request may have many supporting files |
| `USERS` | `LEAVE_REQUEST_ATTACHMENTS` | A user may upload many leave-request files |
| `APPEAL_TYPES` | `APPEALS` | An appeal type classifies many appeals |
| `USERS` | `APPEALS` | A user may submit and review appeals |
| `ATTENDANCE` | `APPEALS` | An attendance record may be disputed by appeals |
| `APPEALS` | `APPEAL_ATTACHMENTS` | An appeal may have many supporting files |
| `USERS` | `APPEAL_ATTACHMENTS` | A user may upload many appeal files |
| `USERS` | `TIME_MOTION_ENTRIES` | A user may record many time-and-motion entries |
| `ATTENDANCE` | `TIME_MOTION_ENTRIES` | An attendance record may contain many time-and-motion entries |
| `USERS` | `NOTIFICATIONS` | A user may receive many notifications |
| `USERS` | `LOGS` | A user may generate many log records |

---

# Role-Based ERDs

## Intern ERD

**Scope:** Own records and assigned configuration.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name
        number role_level
        string description
    }
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    POSITIONS {
        string id PK
        string position_name
        string department_id FK
        string description
        string status
        timestamp created_at
        timestamp updated_at
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deactivated_at
        string deactivated_by FK
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider
        boolean is_primary
        timestamp created_at
        timestamp updated_at
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status
        timestamp created_at
        timestamp updated_at
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string password_hash
        boolean email_verified
        timestamp last_login_at
        timestamp password_changed_at
        timestamp created_at
        timestamp updated_at
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp revoked_at
        timestamp created_at
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name
        string holiday_date
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK
        timestamp created_at
        timestamp updated_at
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status
        string verification_reason
        string verified_by FK
        timestamp verified_at
        string last_corrected_by FK
        timestamp last_corrected_at
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days
        string leave_duration
        string reason
        string status
        string approved_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    APPEAL_TYPES {
        string id PK
        string type_code
        string type_name
        boolean requires_attendance
        string status
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string reviewed_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
        timestamp created_at
        timestamp updated_at
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at
    }
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ TEAM_MEMBERSHIPS : "joins"
    USERS ||--o{ USER_IMAGES : "has images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "receives"
    USERS ||--o| USER_AUTHENTICATIONS : "has local credentials"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "issues reset tokens"
    USERS ||--o{ USER_SESSIONS : "opens sessions"
    USERS ||--o{ HOLIDAYS : "manages"
    SHIFTS ||--o{ USERS : "is default for"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "receives"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources"
    USERS ||--o{ ATTENDANCE : "records"
    USERS ||--o{ ATTENDANCE : "verifies or corrects"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    APPEAL_TYPES ||--o{ APPEALS : "classifies"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

### Intern ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Own role definition | — | ✓ | — | — |
| `POSITIONS` | Assigned position | — | ✓ | — | — |
| `USERS` | Own profile | — | ✓ | Safe profile fields | — |
| `TEAM_MEMBERSHIPS` | Own membership history | — | ✓ | — | — |
| `USER_IMAGES` | Own images | ✓ | ✓ | ✓ | Own images |
| `INTERNSHIP_ASSIGNMENTS` | Own assignment | — | ✓ | — | — |
| `USER_AUTHENTICATIONS` | Own credentials | System | — | Password change/reset workflow | — |
| `PASSWORD_RESET_TOKENS` | Own recovery requests | Request reset | — | System consumes | — |
| `USER_SESSIONS` | Own sessions | Sign in | Own metadata | Heartbeat/sign-out | — |
| `DEPARTMENTS` | Assigned department | — | ✓ | — | — |
| `TEAMS` | Assigned team | — | ✓ | — | — |
| `SHIFTS` | Assigned shift | — | ✓ | — | — |
| `HOLIDAYS` | Applicable calendar | — | ✓ | — | — |
| `USER_SHIFT_ASSIGNMENTS` | Own dated assignments | — | ✓ | — | — |
| `ATTENDANCE` | Own records | Clock in | ✓ | Clock out | — |
| `LEAVE_TYPES` | Configuration | — | ✓ | — | — |
| `LEAVE_REQUESTS` | Own requests | ✓ | ✓ | — | Pending only |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own leave requests | ✓ | ✓ | — | Own files |
| `APPEAL_TYPES` | Configuration | — | ✓ | — | — |
| `APPEALS` | Own appeals | ✓ | ✓ | — | Pending only |
| `APPEAL_ATTACHMENTS` | Files on own appeals | ✓ | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Own attendance activities | ✓ | ✓ | ✓ | Own entries |
| `NOTIFICATIONS` | Own notifications | — | ✓ | Mark read | — |
| `LOGS` | Own operational events | ✓ | — | — | — |

## Supervisor ERD

**Scope:** Own records, assigned configuration, and direct-report team records.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name
        number role_level
        string description
    }
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    POSITIONS {
        string id PK
        string position_name
        string department_id FK
        string description
        string status
        timestamp created_at
        timestamp updated_at
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deactivated_at
        string deactivated_by FK
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider
        boolean is_primary
        timestamp created_at
        timestamp updated_at
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status
        timestamp created_at
        timestamp updated_at
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string password_hash
        boolean email_verified
        timestamp last_login_at
        timestamp password_changed_at
        timestamp created_at
        timestamp updated_at
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp revoked_at
        timestamp created_at
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name
        string holiday_date
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK
        timestamp created_at
        timestamp updated_at
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status
        string verification_reason
        string verified_by FK
        timestamp verified_at
        string last_corrected_by FK
        timestamp last_corrected_at
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days
        string leave_duration
        string reason
        string status
        string approved_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    APPEAL_TYPES {
        string id PK
        string type_code
        string type_name
        boolean requires_attendance
        string status
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string reviewed_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
        timestamp created_at
        timestamp updated_at
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at
    }
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ TEAM_MEMBERSHIPS : "joins"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_IMAGES : "has images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "receives"
    USERS ||--o| USER_AUTHENTICATIONS : "has local credentials"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "issues reset tokens"
    USERS ||--o{ USER_SESSIONS : "opens sessions"
    USERS ||--o{ HOLIDAYS : "manages"
    SHIFTS ||--o{ USERS : "is default for"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "receives"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources"
    USERS ||--o{ ATTENDANCE : "records"
    USERS ||--o{ ATTENDANCE : "verifies or corrects"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    APPEAL_TYPES ||--o{ APPEALS : "classifies"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

### Supervisor ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Own/team role definitions | — | ✓ | — | — |
| `POSITIONS` | Assigned/team positions | — | ✓ | — | — |
| `USERS` | Own profile and direct reports | — | ✓ | Own safe fields | — |
| `TEAM_MEMBERSHIPS` | Own and team history | Team assignments | ✓ | End team assignment | — |
| `USER_IMAGES` | Own and direct-report images | Own | ✓ | Own | Own |
| `INTERNSHIP_ASSIGNMENTS` | Own and team assignments | Team | ✓ | Team | Team |
| `USER_AUTHENTICATIONS` | Own credentials | System | — | Password change/reset workflow | — |
| `PASSWORD_RESET_TOKENS` | Own recovery requests | Request reset | — | System consumes | — |
| `USER_SESSIONS` | Own sessions | Sign in | Own metadata | Heartbeat/sign-out | — |
| `DEPARTMENTS` | Assigned configuration | — | ✓ | — | — |
| `TEAMS` | Own and supervised teams | — | ✓ | — | — |
| `SHIFTS` | Assigned/team configuration | — | ✓ | — | — |
| `HOLIDAYS` | Applicable calendar | — | ✓ | — | — |
| `USER_SHIFT_ASSIGNMENTS` | Own and team dated assignments | Team | ✓ | Team | Team future assignments |
| `ATTENDANCE` | Own and authorized direct-report records | Own clock in | ✓ | Own clock out; team verification decisions with denial reason | — |
| `LEAVE_TYPES` | Configuration | — | ✓ | — | — |
| `LEAVE_REQUESTS` | Own and team requests | Own | ✓ | Team decisions | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own and team leave requests | Own | ✓ | — | Own files |
| `APPEAL_TYPES` | Configuration | — | ✓ | — | — |
| `APPEALS` | Own and team appeals | Own | ✓ | Team decisions | Own pending |
| `APPEAL_ATTACHMENTS` | Files on own and team appeals | Own | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Own and team attendance activities | Own | ✓ | Own | Own |
| `NOTIFICATIONS` | Own notifications | — | ✓ | Mark read | — |
| `LOGS` | Own operational events | ✓ | — | — | — |

## Admin ERD

**Scope:** Organization-wide data, except protected Super Admin account changes. Role definitions are read-only.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name
        number role_level
        string description
    }
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    POSITIONS {
        string id PK
        string position_name
        string department_id FK
        string description
        string status
        timestamp created_at
        timestamp updated_at
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deactivated_at
        string deactivated_by FK
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider
        boolean is_primary
        timestamp created_at
        timestamp updated_at
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status
        timestamp created_at
        timestamp updated_at
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string password_hash
        boolean email_verified
        timestamp last_login_at
        timestamp password_changed_at
        timestamp created_at
        timestamp updated_at
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp revoked_at
        timestamp created_at
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name
        string holiday_date
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK
        timestamp created_at
        timestamp updated_at
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status
        string verification_reason
        string verified_by FK
        timestamp verified_at
        string last_corrected_by FK
        timestamp last_corrected_at
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days
        string leave_duration
        string reason
        string status
        string approved_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    APPEAL_TYPES {
        string id PK
        string type_code
        string type_name
        boolean requires_attendance
        string status
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string reviewed_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
        timestamp created_at
        timestamp updated_at
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at
    }
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ TEAM_MEMBERSHIPS : "joins"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_IMAGES : "has images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "receives"
    USERS ||--o| USER_AUTHENTICATIONS : "has local credentials"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "issues reset tokens"
    USERS ||--o{ USER_SESSIONS : "opens sessions"
    USERS ||--o{ HOLIDAYS : "manages"
    SHIFTS ||--o{ USERS : "is default for"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "receives"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources"
    USERS ||--o{ ATTENDANCE : "records"
    USERS ||--o{ ATTENDANCE : "verifies or corrects"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    APPEAL_TYPES ||--o{ APPEALS : "classifies"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

### Admin ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Configuration | — | ✓ | — | — |
| `POSITIONS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `USERS` | Organization except protected Super Admin changes | ✓ | ✓ | ✓ | — |
| `TEAM_MEMBERSHIPS` | Organization | ✓ | ✓ | End/reassign | — |
| `USER_IMAGES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `INTERNSHIP_ASSIGNMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `USER_AUTHENTICATIONS` | Organization account metadata; own credentials | System | Metadata only; no hashes | Own password change/reset | — |
| `PASSWORD_RESET_TOKENS` | Own recovery requests | Request reset | — | System consumes | — |
| `USER_SESSIONS` | Organization read; own writes | Own | ✓ | Own | — |
| `DEPARTMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `TEAMS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `SHIFTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `HOLIDAYS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `USER_SHIFT_ASSIGNMENTS` | Organization | ✓ | ✓ | ✓ | Future assignments |
| `ATTENDANCE` | Organization | Own clock in | ✓ | Own clock out; authorized corrections and verification | — |
| `LEAVE_TYPES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `LEAVE_REQUESTS` | Organization | Own | ✓ | Decision fields | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization | Own | ✓ | — | Own files |
| `APPEAL_TYPES` | Configuration | — | ✓ | — | — |
| `APPEALS` | Organization | Own | ✓ | Decision fields | Own pending |
| `APPEAL_ATTACHMENTS` | Organization | Own | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Organization | Own | ✓ | Own | Own |
| `NOTIFICATIONS` | Organization delivery; own inbox | System | ✓ | Mark own read | — |
| `LOGS` | Organization | Own events | ✓ | — | — |

## Super Admin ERD

**Scope:** Complete organization-wide model and role configuration.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name
        number role_level
        string description
    }
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    POSITIONS {
        string id PK
        string position_name
        string department_id FK
        string description
        string status
        timestamp created_at
        timestamp updated_at
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status
        timestamp created_at
        timestamp updated_at
        timestamp deactivated_at
        string deactivated_by FK
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider
        boolean is_primary
        timestamp created_at
        timestamp updated_at
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status
        timestamp created_at
        timestamp updated_at
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string password_hash
        boolean email_verified
        timestamp last_login_at
        timestamp password_changed_at
        timestamp created_at
        timestamp updated_at
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        string token_hash
        timestamp expires_at
        timestamp used_at
        timestamp revoked_at
        timestamp created_at
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name
        string holiday_date
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK
        timestamp created_at
        timestamp updated_at
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status
        string verification_reason
        string verified_by FK
        timestamp verified_at
        string last_corrected_by FK
        timestamp last_corrected_at
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days
        string leave_duration
        string reason
        string status
        string approved_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    APPEAL_TYPES {
        string id PK
        string type_code
        string type_name
        boolean requires_attendance
        string status
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string reviewed_by FK
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at
        timestamp review_started_at
        timestamp decided_at
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url
        string file_type
        number file_size_bytes
        timestamp uploaded_at
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
        timestamp created_at
        timestamp updated_at
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at
    }
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ TEAM_MEMBERSHIPS : "joins"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_IMAGES : "has images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "receives"
    USERS ||--o| USER_AUTHENTICATIONS : "has local credentials"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "issues reset tokens"
    USERS ||--o{ USER_SESSIONS : "opens sessions"
    USERS ||--o{ HOLIDAYS : "manages"
    SHIFTS ||--o{ USERS : "is default for"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "receives"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources"
    USERS ||--o{ ATTENDANCE : "records"
    USERS ||--o{ ATTENDANCE : "verifies or corrects"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    APPEAL_TYPES ||--o{ APPEALS : "classifies"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

### Super Admin ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Configuration | ✓ | ✓ | ✓ | ✓ |
| `POSITIONS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `USERS` | Organization | ✓ | ✓ | ✓ | — |
| `TEAM_MEMBERSHIPS` | Organization | ✓ | ✓ | End/reassign | — |
| `USER_IMAGES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `INTERNSHIP_ASSIGNMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `USER_AUTHENTICATIONS` | Organization account metadata | System | Metadata only; no hashes | Force reset or lock | — |
| `PASSWORD_RESET_TOKENS` | Organization recovery metadata | System | Metadata only; no token hashes | System consumes | Retention policy |
| `USER_SESSIONS` | Organization | ✓ | ✓ | ✓ | Expired sessions |
| `DEPARTMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `TEAMS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `SHIFTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `HOLIDAYS` | Organization | ✓ | ✓ | ✓ | Archive only |
| `USER_SHIFT_ASSIGNMENTS` | Organization | ✓ | ✓ | ✓ | Future assignments |
| `ATTENDANCE` | Organization | Own clock in | ✓ | Authorized corrections and verification | — |
| `LEAVE_TYPES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `LEAVE_REQUESTS` | Organization | Own | ✓ | Decision fields | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization | ✓ | ✓ | — | ✓ |
| `APPEAL_TYPES` | Configuration | ✓ | ✓ | ✓ | Archive only |
| `APPEALS` | Organization | Own | ✓ | Decision fields | Own pending |
| `APPEAL_ATTACHMENTS` | Organization | ✓ | ✓ | — | ✓ |
| `TIME_MOTION_ENTRIES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `NOTIFICATIONS` | Organization | System | ✓ | ✓ | Retention policy |
| `LOGS` | Organization | Own events | ✓ | — | — |

## ERD Constraints

| Entity or relationship | Constraint |
|---|---|
| All role ERDs | Entity and field names match the Master ERD. |
| `USERS.uid` | Primary user identifier. |
| `USERS.role_id` | Foreign key to `ROLES.id`. |
| `USERS.email` | Unique. |
| `USERS.employee_number` | Unique. |
| `USERS.current_team_id` | Current team reference; membership history is stored in `TEAM_MEMBERSHIPS`. |
| `TEAM_MEMBERSHIPS` | One active row per user when the user has one current team. |
| `USER_IMAGES` | At most one `is_primary = true` row per user. |
| `USER_AUTHENTICATIONS.user_id` | Unique; an active local password-login account has exactly one credential row. |
| `USER_AUTHENTICATIONS.password_hash` | Stores only an adaptive password hash; password hashes are not exposed through role-level reads. |
| `PASSWORD_RESET_TOKENS.token_hash` | Unique; stores only a hash of the raw reset token. |
| `PASSWORD_RESET_TOKENS` | A reset is valid only while unexpired, unused, and not revoked. Issuing a replacement revokes earlier unused tokens; successful use populates `used_at`, updates the credential, and invalidates the user's active sessions. |
| `USER_SESSIONS` | Source for derived Online/Offline presence. |
| `USERS.status` | Account lifecycle status, separate from session presence. |
| `USERS.deactivated_at`, `deactivated_by` | Account deactivation fields. |
| `INTERNSHIP_ASSIGNMENTS` | Non-overlapping active date ranges per user. |
| `USER_SHIFT_ASSIGNMENTS` | Unique `(user_id, schedule_date)`. |
| `USERS.default_shift_id` | Fallback shift when no dated assignment exists. |
| `ATTENDANCE.shift_assignment_id` | Nullable FK to the dated assignment used for the attendance row; null only when the applied `shift_id` came from an approved fallback or override. |
| `ATTENDANCE` | Unique `(user_id, attendance_date)`; one daily attendance row may be sourced by at most one dated shift assignment. |
| `HOLIDAYS` | Unique holiday date and scope combination. |
| `ATTENDANCE.verification_status`, `verified_by`, `verified_at` | Attendance verification fields. |
| `ATTENDANCE.status` | Canonical Supervisor-filter values: `present`, `absent`, `excused`, `half_day`, `late`. |
| `ATTENDANCE.verification_status` | Canonical values: `pending`, `verified`, `denied`. |
| `ATTENDANCE.verification_reason` | Required when `verification_status = denied`; null when `verification_status = verified`. |
| `ATTENDANCE.last_corrected_by`, `last_corrected_at` | Latest correction actor and timestamp. |
| `ATTENDANCE.clock_in_source`, `clock_out_source` | Attendance input source fields. |
| `LEAVE_REQUESTS.status`, `APPEALS.status` | Canonical values: `pending`, `approved`, `rejected`. |
| Supervisor Appeals “Accepted” label | Presentation alias for canonical `APPEALS.status = approved`; do not store a separate `accepted` value. |
| `LEAVE_REQUESTS.leave_type_id` | Required explicit selection of an active `LEAVE_TYPES` record; no arbitrary first-row default. |
| `LEAVE_REQUESTS.leave_duration` | Defaults to `full_day`; half-day values must come from the approved controlled list. |
| `APPEAL_TYPES.type_code` | Unique. |
| Rejected requests | `decision_reason` populated. |
| `APPEALS.submitted_at` | Canonical appeal submission timestamp. |
| Leave requests | Stored in `LEAVE_REQUESTS`. |
| Attendance disputes | Stored in `APPEALS`. |
| Request attachments | Parent request and uploader foreign keys. |
| `TIME_MOTION_ENTRIES` | User and attendance foreign keys. |
| Supervisor report filters | “All” filter selections remain restricted to users linked by `USERS.supervisor_id` or teams linked by `TEAMS.supervisor_id`; filters cannot expand authorization scope. |
| `NOTIFICATIONS.read_at` | Notification read-state timestamp. |
| Attendance correction notification | Populating `ATTENDANCE.last_corrected_by` and `last_corrected_at` creates an `attendance_correction` notification linked through `related_record_type` and `related_record_id`. |
| `LOGS` | Append-only activity records. |
| Derived Figma values | No duplicate stored columns. |

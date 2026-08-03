# Ollopa AMS — Master ERD and Role-Specific Data Access Reference

## Purpose

This document contains the Ollopa Attendance Management System Master ERD, role-specific entity and field access views, entity definitions, relationships, Figma field mappings, permissions, constraints, and derived-field calculations.

A role-specific data access view is derived from the same shared database. It does not represent a separate database. An entity or field is included only when the role can directly read it or cause an authorized workflow to create, update, or delete it.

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
    ORGANIZATIONAL_UNITS {
        string id PK
        string unit_name
        string unit_type
        string parent_unit_id FK
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    DEPARTMENTS {
        string id PK
        string organizational_unit_id FK
        string department_name
        string description
        string supervisor_id FK
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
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
        string parent_team_id FK
        string supervisor_id FK
        string description
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    DEPARTMENT_MEMBERSHIPS {
        string id PK
        string department_id FK
        string user_id FK
        string membership_role
        string start_date
        string end_date
        string status
        string assigned_by FK
        timestamp created_at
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
        string holiday_type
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
        timestamp deleted_at
        string deleted_by FK
        string deletion_reason
    }
    APPEAL_DECISIONS {
        string id PK
        string appeal_id FK
        string decision
        string reason
        string decided_by FK
        timestamp decided_at
        string supersedes_decision_id FK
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
        string actor_user_id FK
        string action
        string entity_type
        string entity_id
        string details
        json before_data
        json after_data
        string request_id
        timestamp created_at
    }

    ROLES ||--o{ USERS : "classifies"
    ORGANIZATIONAL_UNITS o|--o{ ORGANIZATIONAL_UNITS : "contains child units"
    ORGANIZATIONAL_UNITS ||--o{ DEPARTMENTS : "contains"
    USERS ||--o{ ORGANIZATIONAL_UNITS : "audits changes"
    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ DEPARTMENT_MEMBERSHIPS : "has membership history"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    DEPARTMENTS ||--o{ POSITIONS : "defines"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes"
    TEAMS ||--o{ USERS : "groups"
    TEAMS o|--o{ TEAMS : "contains child teams"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "has membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes"
    POSITIONS ||--o{ USERS : "assigns job titles"
    USERS ||--o{ TEAMS : "supervises"
    USERS ||--o{ DEPARTMENTS : "supervises or audits"
    USERS ||--o{ DEPARTMENT_MEMBERSHIPS : "joins or assigns"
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
    APPEALS ||--o{ APPEAL_DECISIONS : "has decision history"
    APPEAL_DECISIONS o|--o| APPEAL_DECISIONS : "supersedes"
    USERS ||--o{ APPEAL_DECISIONS : "decides"
    USERS ||--o{ APPEALS : "soft deletes"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "performs audited actions"
    USERS ||--o{ NOTIFICATIONS : "receives"
```

## Entity Summary

| Entity | ERD Purpose |
|---|---|
| `ROLES` | Defines system roles and their levels |
| `ORGANIZATIONAL_UNITS` | Defines the hierarchical organization structure, including divisions and other parent units above departments |
| `DEPARTMENTS` | Represents departments within an organizational unit, including the current supervisor and lifecycle data |
| `POSITIONS` | Defines department-scoped job titles independently from authorization roles |
| `TEAMS` | Groups users under a department and supervisor; supports nested parent and child teams |
| `DEPARTMENT_MEMBERSHIPS` | Preserves current and historical department membership, including department-level responsibility |
| `TEAM_MEMBERSHIPS` | Preserves current and historical team membership assignments |
| `USERS` | Stores workforce profile, current scope, role, account expiration, lifecycle, and deactivation data |
| `USER_IMAGES` | Stores user image URLs and their source; supports one designated primary image per user |
| `INTERNSHIP_ASSIGNMENTS` | Stores an applicable user's approved internship/OJT dates and daily required-hour rule independently from authorization role |
| `USER_AUTHENTICATIONS` | Stores one local password credential record per user, email-verification state, password-change time, and last successful login |
| `PASSWORD_RESET_TOKENS` | Stores hashed, expiring, single-use password-reset attempts without storing the raw token |
| `USER_SESSIONS` | Stores sign-in, last-seen, sign-out, and session status data used to derive presence |
| `SHIFTS` | Defines reusable work schedules |
| `HOLIDAYS` | Stores typed organization, department, or team calendar exceptions used by Admin CRUD and hour calculations |
| `USER_SHIFT_ASSIGNMENTS` | Assigns one shift to a user for a specific schedule date |
| `ATTENDANCE` | Stores daily time-in/out, credited hours, sources, verification decision/reason, and last-correction data |
| `LEAVE_TYPES` | Defines available leave categories |
| `LEAVE_REQUESTS` | Stores user leave requests, decision reason, and review timeline |
| `LEAVE_REQUEST_ATTACHMENTS` | Stores uploaded supporting files for leave requests |
| `APPEAL_TYPES` | Defines controlled appeal types and whether they require an attendance record |
| `APPEALS` | Stores typed attendance correction/dispute requests, their current decision snapshot, review timeline, and controlled soft-deletion state |
| `APPEAL_DECISIONS` | Preserves every Supervisor, Admin, and Super Admin appeal decision and any decision that it supersedes |
| `APPEAL_ATTACHMENTS` | Stores uploaded supporting files for attendance appeals |
| `TIME_MOTION_ENTRIES` | Stores hourly work activities and notes linked to an attendance record |
| `NOTIFICATIONS` | Stores user-facing request, approval, attendance, and system notifications |
| `LOGS` | Stores immutable structured audit events with actor, target, human-readable details, and before/after state |

## Figma-to-ERD Field Mapping

| Figma field or component | ERD source | Mapping type |
|---|---|---|
| Full Name | `USERS.first_name`, `USERS.last_name` | Stored |
| Work Email / Login Identifier | `USERS.email` | Stored, unique |
| Password | Verified against `USER_AUTHENTICATIONS.password_hash` | Security-sensitive relationship; plain text is never stored |
| Forgot Password Link / Link Expired / Link Used | `PASSWORD_RESET_TOKENS.token_hash`, `expires_at`, `used_at` | Stored recovery state |
| Role | `USERS.role_id -> ROLES.role_name` | Relationship |
| Division / Organizational Unit | `DEPARTMENTS.organizational_unit_id -> ORGANIZATIONAL_UNITS`, recursively through `parent_unit_id` | Hierarchical relationship |
| Department | `USERS.department_id -> DEPARTMENTS.department_name`; history in `DEPARTMENT_MEMBERSHIPS` | Relationship / stored history |
| Department Supervisor | `DEPARTMENTS.supervisor_id -> USERS.uid` | Relationship |
| Team | `USERS.current_team_id -> TEAMS.team_name` | Relationship |
| Parent Team | `TEAMS.parent_team_id -> TEAMS.id` | Hierarchical relationship |
| Team Description | `TEAMS.description` | Stored |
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
| Holiday Name, Date, and Type | `HOLIDAYS.holiday_name`, `holiday_date`, `holiday_type` | Stored |
| Attendance Date / Time In / Time Out | `ATTENDANCE.attendance_date`, `time_in`, `time_out` | Stored |
| Hours Rendered | `ATTENDANCE.work_hours` | Stored |
| Verified By | `ATTENDANCE.verified_by`, `verified_at`, `verification_status` | Stored |
| Verification Denial Reason | `ATTENDANCE.verification_reason` | Stored; required when verification is denied |
| Attendance Correction Actor | `ATTENDANCE.last_corrected_by`, `last_corrected_at` | Stored |
| Appeal Type | `APPEALS.appeal_type_id -> APPEAL_TYPES.type_name` | Relationship |
| Appeal Summary / Details | `APPEALS.summary`, `reason` | Stored |
| Rejection Reason | `APPEALS.decision_reason` or `LEAVE_REQUESTS.decision_reason` | Stored |
| Appeal Decision / Override History | `APPEAL_DECISIONS` ordered by `decided_at`; `supersedes_decision_id` identifies an overridden decision | Stored history |
| Submitted / Review / Decision Time | `submitted_at`, `review_started_at`, `decided_at` | Stored |
| Supporting Document | `APPEAL_ATTACHMENTS` or `LEAVE_REQUEST_ATTACHMENTS` | Relationship |
| Notification Bell Data | `NOTIFICATIONS` | Stored |
| Time and Motion Hour / Entry / Notes | `TIME_MOTION_ENTRIES.start_time`, `end_time`, `entry_type`, `notes` | Stored |
| Planned Required Hours | Eligible assignment dates × `daily_required_hours` | Derived |
| Remaining Hours | `max(0, planned_required_hours - sum(ATTENDANCE.work_hours))` | Derived |
| Completion Percentage | `credited_attendance_hours / planned_required_hours × 100` | Derived |
| Attendance Rate | `qualifying_present_dates / eligible_scheduled_dates × 100` | Derived |
| Employee, Team, Attendance, and Request Counts | Aggregate queries over their source entities | Derived |
| Audit Date, Action, Details, and Modified By | `LOGS.created_at`, `action`, `details`, and `actor_user_id -> USERS` | Stored immutable event |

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

## Super Admin Page Figma-to-ERD Mapping

| Super Admin UI element, field, or action | ERD source or rule | Classification |
|---|---|---|
| Account Name, Email, Role, Department, Team, Supervisor, and Valid Until | `USERS` joined to `ROLES`, `DEPARTMENTS`, and `TEAMS` | Relationship / stored |
| Account Status shown as Online or Offline | Derived from `USER_SESSIONS.status` and `last_seen_at`; the UI label remains **Status** and is not stored in `USERS.status` | Derived |
| Delete Account | Deactivate the user through `USERS.status`, `deactivated_at`, and `deactivated_by`; do not physically delete referenced history | Controlled write action |
| Department Name, Supervisor, Members, Active Departments, and Date Created | `DEPARTMENTS`; active `DEPARTMENT_MEMBERSHIPS`; aggregate counts | Stored / relationship / derived |
| Department member assignment | Open or close dated `DEPARTMENT_MEMBERSHIPS` rows and synchronize the current `USERS.department_id` pointer | Stored history |
| Team Name, Parent Team, Department, Supervisor, Description, and Members | `TEAMS`; active `TEAM_MEMBERSHIPS` | Stored / relationship |
| Delete Department or Team | Archive by updating lifecycle fields when references exist; physical deletion is allowed only for an unused record | Controlled write action |
| Organization Structure division and nested unit hierarchy | Recursive `ORGANIZATIONAL_UNITS.parent_unit_id`; departments join through `organizational_unit_id` | Hierarchical relationship |
| Organization Structure reporting tree | `USERS.supervisor_id`, with team leadership from `TEAMS.supervisor_id` | Relationship |
| Weekly Shift cell: Normal, Half Day AM, Half Day PM | `USER_SHIFT_ASSIGNMENTS.schedule_date -> SHIFTS` | Stored dated assignment |
| Holiday Name, Date, and Type | `HOLIDAYS.holiday_name`, `holiday_date`, and `holiday_type` | Stored |
| Holiday Type options | Canonical values `regular_holiday`, `special_non_working_day`, and `company_observance` | Controlled value |
| Appeal cards and table | Aggregates and rows from `APPEALS`; UI label Accepted maps to canonical `approved` | Derived / stored |
| Appeal current reviewer and reason | Current snapshot in `APPEALS.reviewed_by`, `decision_reason`, and `decided_at` | Stored current state |
| Super Admin appeal override | Insert `APPEAL_DECISIONS`, set `supersedes_decision_id` to the prior decision, and refresh the current snapshot on `APPEALS` | Stored history / transaction |
| Delete Appeal | Populate `deleted_at`, `deleted_by`, and `deletion_reason`; exclude it from normal queries while retaining audit history | Soft deletion |
| Attendance Report and Personal Attendance metrics | Authorized aggregates of `ATTENDANCE` and, when applicable, `INTERNSHIP_ASSIGNMENTS` | Derived |
| Attendance and Time-and-Motion details | `ATTENDANCE` and `TIME_MOTION_ENTRIES` | Stored / relationship |
| Dashboard employee, clock-in/out, department, attendance, and appeal cards | Aggregate queries over their source entities | Derived |
| Audit Log Date, Action, Details, and Modified By | `LOGS.created_at`, `action`, `details`, and `actor_user_id -> USERS` | Immutable stored event |
| Audit filters and export | Query parameters over `LOGS`; CSV/PDF is generated from the authorized result | Query / generated output |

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

### Super Admin Organization and Audit Workflows

1. `ORGANIZATIONAL_UNITS` is the source of truth for divisions and other organization levels above departments. `parent_unit_id` must not create a cycle.
2. The Team form's separate **Team** selection is the parent team. It writes nullable `TEAMS.parent_team_id`; the selected parent must belong to the same department and must not be the team itself or one of its descendants.
3. A department member toggle opens or closes a `DEPARTMENT_MEMBERSHIPS` row. The application synchronizes `USERS.department_id` with the single active membership used as the current department.
4. The Account Management UI retains the label **Status** for Online/Offline. That displayed value is derived from sessions and remains distinct from the account-lifecycle value stored in `USERS.status`.
5. Department, team, holiday, account, and appeal write actions append immutable `LOGS` rows. Update events retain sufficient before/after state to render the Audit Log Details column even after the target record changes.
6. Every appeal approval or rejection inserts an `APPEAL_DECISIONS` row. A Super Admin override references the previous decision through `supersedes_decision_id`; the current snapshot on `APPEALS` is updated in the same transaction.
7. The Super Admin Delete Appeal action is implemented as soft deletion. A retention-controlled purge is a separate privileged workflow and must not silently remove decision or audit history.
8. Super Admin CSV/PDF exports are generated from authorized filtered queries. They do not require persistent export tables unless retained or asynchronous exports are later approved.

## Key Relationship Summary

| Parent Entity | Child Entity | Relationship |
|---|---|---|
| `ROLES` | `USERS` | A role classifies many users |
| `ORGANIZATIONAL_UNITS` | `ORGANIZATIONAL_UNITS` | An organizational unit may contain many child units |
| `ORGANIZATIONAL_UNITS` | `DEPARTMENTS` | An organizational unit contains many departments |
| `USERS` | `ORGANIZATIONAL_UNITS` | A user may create or update many organizational units |
| `DEPARTMENTS` | `TEAMS` | A department contains many teams |
| `DEPARTMENTS` | `DEPARTMENT_MEMBERSHIPS` | A department has many current and historical memberships |
| `DEPARTMENTS` | `USERS` | A department contains many users |
| `DEPARTMENTS` | `SHIFTS` | A department owns many shifts |
| `DEPARTMENTS` | `POSITIONS` | A department defines many job positions |
| `DEPARTMENTS` | `HOLIDAYS` | A department may scope many holidays |
| `TEAMS` | `USERS` | A team is the current team for many users |
| `TEAMS` | `TEAMS` | A team may contain many child teams through `parent_team_id` |
| `TEAMS` | `TEAM_MEMBERSHIPS` | A team has many current and historical memberships |
| `TEAMS` | `HOLIDAYS` | A team may scope many holidays |
| `POSITIONS` | `USERS` | A position may be assigned to many users |
| `USERS` | `TEAMS` | A user may supervise many teams |
| `USERS` | `DEPARTMENTS` | A user may supervise, create, or update many departments |
| `USERS` | `DEPARTMENT_MEMBERSHIPS` | A user may belong to departments or assign department memberships |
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
| `APPEALS` | `APPEAL_DECISIONS` | An appeal has an immutable sequence of review decisions |
| `APPEAL_DECISIONS` | `APPEAL_DECISIONS` | A later decision may supersede one earlier decision, and an earlier decision may have at most one direct superseder |
| `USERS` | `APPEAL_DECISIONS` | A user may decide many appeals |
| `APPEALS` | `APPEAL_ATTACHMENTS` | An appeal may have many supporting files |
| `USERS` | `APPEAL_ATTACHMENTS` | A user may upload many appeal files |
| `USERS` | `TIME_MOTION_ENTRIES` | A user may record many time-and-motion entries |
| `ATTENDANCE` | `TIME_MOTION_ENTRIES` | An attendance record may contain many time-and-motion entries |
| `USERS` | `NOTIFICATIONS` | A user may receive many notifications |
| `USERS` | `LOGS` | A user may generate many log records |

---

# Role-Specific Data Access Views

These Markdown views are derived from the Master ERD. They describe one shared database; they do not create separate role databases. Field notation is `field:type`. Primary-key and foreign-key definitions remain canonical in the Master ERD.

Access rules apply in addition to record ownership, team authorization, account status, and retention policies. “Workflow” means the role initiates an action, while the server validates the request and writes protected timestamps, actor IDs, hashes, calculated values, and status transitions.

Each role ERD is an access-path view, not a separate database. Intern and Supervisor use focused workflow views; Admin and Super Admin show their complete accessible entity sets with every role-visible field. The field table after each diagram remains the complete access contract.

## Intern Role

**Access level:** Limited access. Read assigned configuration and the Intern’s own records; create or update only the explicitly listed self-service fields and workflows.

### Intern Access ERD

The Intern is the owner of every user-scoped row in this view. Configuration tables and other users are intentionally omitted because the Intern only receives their approved display values through assigned records.

```mermaid
erDiagram
    USERS {
        string uid PK "signed-in Intern"
        string first_name "own profile"
        string last_name "own profile"
        string email "own profile"
        string supervisor_id FK "assigned Supervisor"
        string default_shift_id FK "fallback shift"
        string status "own account state"
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK "own user only"
        string start_date
        string end_date
        number daily_required_hours
        string status
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK "own user only"
        string shift_id FK
        string schedule_date
    }
    ATTENDANCE {
        string id PK
        string user_id FK "own user only"
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in "clock-in workflow"
        timestamp time_out "clock-out workflow"
        string status
        number work_hours
        string verification_status
        string verification_reason
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK "own user only"
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK "own user only"
        string leave_type_id FK
        string start_date
        string end_date
        string leave_duration
        string reason
        string status
        string decision_reason "read result"
    }
    APPEALS {
        string id PK
        string user_id FK "own user only"
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status
        string decision_reason "read result"
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK "own inbox only"
        string notification_type
        string title
        string message
        string related_record_type
        string related_record_id
        timestamp read_at "Intern may mark read"
    }

    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "reads own OJT requirement"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "reads own schedule"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "defines assigned shift"
    USER_SHIFT_ASSIGNMENTS o|--o| ATTENDANCE : "sources own workday"
    USERS ||--o{ ATTENDANCE : "clocks and reads own"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "owns editable activities"
    USERS ||--o{ LEAVE_REQUESTS : "submits own requests"
    USERS ||--o{ APPEALS : "submits own disputes"
    ATTENDANCE ||--o{ APPEALS : "is disputed by owner"
    USERS ||--o{ NOTIFICATIONS : "reads own inbox"
```

### Role-specific entities and fields

| Entity | Record scope and readable fields | Fields the Intern may create or update |
|---|---|---|
| `ROLES` | Own role: `id:string`, `role_name:string`, `description:string` | None |
| `DEPARTMENTS` | Assigned department: `id:string`, `department_name:string`, `description:string` | None |
| `POSITIONS` | Assigned position: `id:string`, `position_name:string`, `department_id:string`, `description:string`, `status:string` | None |
| `TEAMS` | Assigned team: `id:string`, `team_name:string`, `department_id:string`, `supervisor_id:string` | None |
| `TEAM_MEMBERSHIPS` | Own membership history: `id:string`, `team_id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `status:string` | None |
| `USERS` | Own profile: `uid:string`, `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, `status:string`. Assigned-supervisor projection: `uid:string`, `first_name:string`, `last_name:string`, `email:string`, `position_id:string` | Own `first_name:string` and `last_name:string` through the profile workflow |
| `USER_IMAGES` | Own images: `id:string`, `user_id:string`, `image_url:string`, `is_primary:boolean`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove own image; set `image_url:string` and `is_primary:boolean` through the upload workflow |
| `INTERNSHIP_ASSIGNMENTS` | Own assignments: `id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | None |
| `USER_SESSIONS` | Own sessions: `id:string`, `user_id:string`, `signed_in_at:timestamp`, `last_seen_at:timestamp`, `signed_out_at:timestamp`, `status:string` | Sign-in, heartbeat, and sign-out workflows may update `last_seen_at:timestamp`, `signed_out_at:timestamp`, and `status:string` |
| `SHIFTS` | Assigned shift: `id:string`, `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, `department_id:string` | None |
| `HOLIDAYS` | Applicable calendar: `id:string`, `holiday_name:string`, `holiday_date:string`, `holiday_type:string`, `scope_type:string`, `department_id:string`, `team_id:string`, `is_working_day:boolean`, `status:string` | None |
| `USER_SHIFT_ASSIGNMENTS` | Own dated assignments: `id:string`, `user_id:string`, `shift_id:string`, `schedule_date:string`, `created_at:timestamp`, `updated_at:timestamp` | None |
| `ATTENDANCE` | Own records: `id:string`, `user_id:string`, `shift_id:string`, `shift_assignment_id:string`, `attendance_date:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `work_hours:number`, `maximum_work_hours:number`, `approved_leave_id:string`, `leave_duration:string`, `supervisor_id:string`, `verification_status:string`, `verification_reason:string`, `verified_by:string`, `verified_at:timestamp`, `last_corrected_by:string`, `last_corrected_at:timestamp` | Clock-in and clock-out workflows populate `time_in:timestamp` and `time_out:timestamp`; the Intern cannot enter arbitrary timestamps or directly correct an attendance row |
| `LEAVE_TYPES` | Active configuration: `id:string`, `leave_type_name:string`, `max_days_per_year:number` | None |
| `LEAVE_REQUESTS` | Own requests: `id:string`, `user_id:string`, `leave_type_id:string`, `start_date:string`, `end_date:string`, `total_days:number`, `leave_duration:string`, `reason:string`, `status:string`, `approved_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create a request with `leave_type_id:string`, `start_date:string`, `end_date:string`, `leave_duration:string`, and `reason:string`; a pending request may be withdrawn but not edited in place |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own requests: `id:string`, `leave_request_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove own pending-request files; storage workflow populates file metadata and `file_url:string` |
| `APPEAL_TYPES` | Active configuration: `id:string`, `type_code:string`, `type_name:string`, `requires_attendance:boolean`, `status:string` | None |
| `APPEALS` | Own appeals: `id:string`, `user_id:string`, `attendance_id:string`, `appeal_type_id:string`, `summary:string`, `reason:string`, `status:string`, `reviewed_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create an appeal with `attendance_id:string`, `appeal_type_id:string`, `summary:string`, and `reason:string`; a pending appeal may be withdrawn but not edited in place |
| `APPEAL_ATTACHMENTS` | Files on own appeals: `id:string`, `appeal_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove own pending-appeal files; storage workflow populates file metadata and `file_url:string` |
| `TIME_MOTION_ENTRIES` | Own entries: `id:string`, `user_id:string`, `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, `notes:string`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove own entries using `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, and `notes:string` |
| `NOTIFICATIONS` | Own inbox: `id:string`, `user_id:string`, `notification_type:string`, `title:string`, `message:string`, `related_record_type:string`, `related_record_id:string`, `read_at:timestamp`, `created_at:timestamp` | Mark own notification as read through `read_at:timestamp` |

### Hidden, masked, and backend-managed fields

- No direct access to `USER_AUTHENTICATIONS`, `PASSWORD_RESET_TOKENS`, or `LOGS`. Sign-in, password change, password reset, and audit logging are server-controlled workflows.
- `USER_AUTHENTICATIONS.password_hash` and `PASSWORD_RESET_TOKENS.token_hash` are never returned. Raw passwords and raw reset tokens are not database fields.
- `ROLES.role_level`, user lifecycle audit fields, organization audit actors, shift assignment actors, `USER_IMAGES.source_provider`, and attendance clock-source fields are hidden from the Intern projection.
- Primary keys, foreign-key ownership fields, totals, statuses, actor IDs, and audit timestamps not listed as writable are backend-managed even when readable.
- Attachment URLs must be returned only after an ownership check, preferably as short-lived signed URLs.

### Entity relationships

- `ROLES 1:N USERS`; `DEPARTMENTS 1:N USERS`; `POSITIONS 1:N USERS`; `TEAMS 1:N USERS`.
- `TEAMS 1:N TEAM_MEMBERSHIPS`; `USERS 1:N TEAM_MEMBERSHIPS`.
- `USERS 1:N USER_IMAGES`; `USERS 1:N INTERNSHIP_ASSIGNMENTS`; `USERS 1:N USER_SESSIONS`.
- `SHIFTS 1:N USERS`; `USERS 1:N USER_SHIFT_ASSIGNMENTS`; `SHIFTS 1:N USER_SHIFT_ASSIGNMENTS`.
- `USER_SHIFT_ASSIGNMENTS 0..1:0..1 ATTENDANCE`; `USERS 1:N ATTENDANCE`; `SHIFTS 1:N ATTENDANCE`.
- `LEAVE_TYPES 1:N LEAVE_REQUESTS`; `USERS 1:N LEAVE_REQUESTS`; `LEAVE_REQUESTS 1:N LEAVE_REQUEST_ATTACHMENTS`; `LEAVE_REQUESTS 1:0..1 ATTENDANCE`.
- `APPEAL_TYPES 1:N APPEALS`; `USERS 1:N APPEALS`; `ATTENDANCE 1:N APPEALS`; `APPEALS 1:N APPEAL_ATTACHMENTS`.
- `USERS 1:N TIME_MOTION_ENTRIES`; `ATTENDANCE 1:N TIME_MOTION_ENTRIES`; `USERS 1:N NOTIFICATIONS`.

## Supervisor Role

**Access level:** Limited team access. Read own records and authorized direct-report records; manage selected team assignments and review workflows without gaining organization-wide access.

Selecting “All Departments,” “All Teams,” or “All Roles” in the UI changes the filter only. It never expands the Supervisor’s authorized direct-report scope.

### Supervisor Access ERD

This view starts from the Supervisor’s assigned teams and direct-report relationship. It shows team records the Supervisor may schedule, inspect, verify, or decide; unrelated users and teams are outside the relationship boundary.

```mermaid
erDiagram
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string parent_team_id FK
        string supervisor_id FK "signed-in Supervisor"
        string description
        string status
    }
    USERS {
        string uid PK
        string first_name "self or direct report"
        string last_name "self or direct report"
        string email "self or direct report"
        string role_id FK
        string department_id FK
        string current_team_id FK
        string supervisor_id FK "authorization boundary"
        string position_id FK
        string status
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK "supervised team only"
        string user_id FK "direct report only"
        string start_date
        string end_date
        string status
        string assigned_by FK "Supervisor actor"
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK "direct report only"
        string shift_id FK
        string schedule_date
        string assigned_by FK "Supervisor actor"
    }
    ATTENDANCE {
        string id PK
        string user_id FK "self or direct report"
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        string verification_status "Supervisor decision"
        string verification_reason "required when denied"
        string verified_by FK "Supervisor actor"
        timestamp verified_at
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK "self or direct report"
        string leave_type_id FK
        string start_date
        string end_date
        string reason
        string status "Supervisor decision"
        string approved_by FK "Supervisor actor"
        string decision_reason
        timestamp decided_at
    }
    APPEALS {
        string id PK
        string user_id FK "self or direct report"
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status "Supervisor decision"
        string reviewed_by FK "Supervisor actor"
        string decision_reason
        timestamp decided_at
    }
    APPEAL_DECISIONS {
        string id PK
        string appeal_id FK
        string decision "Supervisor decision"
        string reason
        string decided_by FK "Supervisor actor"
        timestamp decided_at
        string supersedes_decision_id FK
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK "self or direct report"
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes
    }

    USERS ||--o{ USERS : "supervises direct reports"
    USERS ||--o{ TEAMS : "manages assigned teams"
    TEAMS o|--o{ TEAMS : "groups child teams"
    TEAMS ||--o{ USERS : "limits team visibility"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "manages scoped membership"
    USERS ||--o{ TEAM_MEMBERSHIPS : "assigns direct reports"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "schedules direct reports"
    USERS ||--o{ ATTENDANCE : "verifies scoped records"
    USERS ||--o{ LEAVE_REQUESTS : "decides scoped requests"
    USERS ||--o{ APPEALS : "decides scoped appeals"
    ATTENDANCE ||--o{ APPEALS : "supports scoped dispute"
    APPEALS ||--o{ APPEAL_DECISIONS : "records decisions"
    APPEAL_DECISIONS o|--o| APPEAL_DECISIONS : "supersedes a prior decision"
    USERS ||--o{ APPEAL_DECISIONS : "makes decisions"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "exposes team activities"
```

### Role-specific entities and fields

| Entity | Record scope and readable fields | Fields the Supervisor may create or update |
|---|---|---|
| `ROLES` | Own and direct-report roles: `id:string`, `role_name:string`, `description:string` | None |
| `DEPARTMENTS` | Assigned configuration: `id:string`, `department_name:string`, `description:string` | None |
| `POSITIONS` | Own and direct-report positions: `id:string`, `position_name:string`, `department_id:string`, `description:string`, `status:string` | None |
| `TEAMS` | Own and supervised teams: `id:string`, `team_name:string`, `department_id:string`, `parent_team_id:string`, `supervisor_id:string`, `description:string`, `status:string` | None |
| `TEAM_MEMBERSHIPS` | Own and supervised-team history: `id:string`, `team_id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `status:string`, `assigned_by:string`, `created_at:timestamp` | Create a team assignment using `team_id:string`, `user_id:string`, `start_date:string`, and `status:string`; end or reassign it using `end_date:string` and `status:string`; `assigned_by:string` is set from the authenticated actor |
| `USERS` | Own profile and authorized direct reports: `uid:string`, `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, `status:string` | Own `first_name:string` and `last_name:string` through the profile workflow; no direct-report account or lifecycle edits |
| `USER_IMAGES` | Own and direct-report images: `id:string`, `user_id:string`, `image_url:string`, `is_primary:boolean`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove own image only; set `image_url:string` and `is_primary:boolean` through the upload workflow |
| `INTERNSHIP_ASSIGNMENTS` | Own and direct-report assignments: `id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | For authorized direct reports, create or update `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, and `status:string`; removal follows retention rules |
| `USER_SESSIONS` | Own sessions only: `id:string`, `user_id:string`, `signed_in_at:timestamp`, `last_seen_at:timestamp`, `signed_out_at:timestamp`, `status:string` | Sign-in, heartbeat, and sign-out workflows may update `last_seen_at:timestamp`, `signed_out_at:timestamp`, and `status:string` |
| `SHIFTS` | Assigned and team configuration: `id:string`, `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, `department_id:string` | None |
| `HOLIDAYS` | Applicable calendar: `id:string`, `holiday_name:string`, `holiday_date:string`, `holiday_type:string`, `scope_type:string`, `department_id:string`, `team_id:string`, `is_working_day:boolean`, `status:string` | None |
| `USER_SHIFT_ASSIGNMENTS` | Own and authorized direct-report assignments: `id:string`, `user_id:string`, `shift_id:string`, `schedule_date:string`, `assigned_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update future team assignments using `user_id:string`, `shift_id:string`, and `schedule_date:string`; remove future assignments; `assigned_by:string` is set from the authenticated actor |
| `ATTENDANCE` | Own and authorized direct-report records: all Master fields — `id:string`, `user_id:string`, `shift_id:string`, `shift_assignment_id:string`, `attendance_date:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `work_hours:number`, `maximum_work_hours:number`, `approved_leave_id:string`, `leave_duration:string`, `supervisor_id:string`, `clock_in_source:string`, `clock_out_source:string`, `verification_status:string`, `verification_reason:string`, `verified_by:string`, `verified_at:timestamp`, `last_corrected_by:string`, `last_corrected_at:timestamp` | Own clock-in/out workflow; for direct reports, set `verification_status:string` and `verification_reason:string`. Denial requires a reason; verification requires `verification_reason` to be null. The server sets `verified_by:string` and `verified_at:timestamp` |
| `LEAVE_TYPES` | Active configuration: `id:string`, `leave_type_name:string`, `max_days_per_year:number` | None |
| `LEAVE_REQUESTS` | Own and authorized direct-report requests: all Master fields — `id:string`, `user_id:string`, `leave_type_id:string`, `start_date:string`, `end_date:string`, `total_days:number`, `leave_duration:string`, `reason:string`, `status:string`, `approved_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create or withdraw own pending request using the Intern input fields; for direct reports, set decision `status:string` and `decision_reason:string`. The server sets reviewer and decision timestamps |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own and direct-report requests: `id:string`, `leave_request_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove files on own pending requests only |
| `APPEAL_TYPES` | Active configuration: `id:string`, `type_code:string`, `type_name:string`, `requires_attendance:boolean`, `status:string` | None |
| `APPEALS` | Own and authorized direct-report appeals: current non-deletion Master fields — `id:string`, `user_id:string`, `attendance_id:string`, `appeal_type_id:string`, `summary:string`, `reason:string`, `status:string`, `reviewed_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create or withdraw an own pending appeal; deciding a direct-report appeal inserts `APPEAL_DECISIONS` and updates the current snapshot in one server transaction |
| `APPEAL_DECISIONS` | Decision history for own and authorized direct-report appeals: `id:string`, `appeal_id:string`, `decision:string`, `reason:string`, `decided_by:string`, `decided_at:timestamp`, `supersedes_decision_id:string` | Create one decision through the approve/reject workflow; a Supervisor may not supersede a later Admin or Super Admin decision |
| `APPEAL_ATTACHMENTS` | Files on own and direct-report appeals: `id:string`, `appeal_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove files on own pending appeals only |
| `TIME_MOTION_ENTRIES` | Own and authorized direct-report entries: `id:string`, `user_id:string`, `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, `notes:string`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove own entries only using `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, and `notes:string` |
| `NOTIFICATIONS` | Own inbox: `id:string`, `user_id:string`, `notification_type:string`, `title:string`, `message:string`, `related_record_type:string`, `related_record_id:string`, `read_at:timestamp`, `created_at:timestamp` | Mark own notification as read through `read_at:timestamp` |

### Hidden, masked, and backend-managed fields

- No direct access to `USER_AUTHENTICATIONS`, `PASSWORD_RESET_TOKENS`, or `LOGS`; authentication and audit actions remain server-controlled.
- `USER_AUTHENTICATIONS.password_hash` and `PASSWORD_RESET_TOKENS.token_hash` are never returned.
- `ROLES.role_level`, `USERS.created_at`, `USERS.updated_at`, `USERS.deactivated_at`, `USERS.deactivated_by`, and `USER_IMAGES.source_provider` are hidden from the Supervisor projection.
- Users outside the Supervisor’s direct-report scope, including unrelated Supervisors, Admins, and Super Admins, are not returned.
- Reviewer IDs and timestamps may be read for accountability but are backend-managed. Attachment URLs require an authorization check.

### Entity relationships

- `ROLES 1:N USERS`; `DEPARTMENTS 1:N USERS`; `DEPARTMENTS 1:N TEAMS`; `POSITIONS 1:N USERS`.
- `USERS 1:N TEAMS` for teams supervised by the user; `USERS 1:N USERS` for the direct-report hierarchy.
- `TEAMS 0..1:N TEAMS`; `TEAMS 1:N TEAM_MEMBERSHIPS`; `USERS 1:N TEAM_MEMBERSHIPS`.
- `USERS 1:N USER_IMAGES`; `USERS 1:N INTERNSHIP_ASSIGNMENTS`; `USERS 1:N USER_SESSIONS`.
- `USERS 1:N USER_SHIFT_ASSIGNMENTS`; `SHIFTS 1:N USER_SHIFT_ASSIGNMENTS`; `USER_SHIFT_ASSIGNMENTS 0..1:0..1 ATTENDANCE`.
- `USERS 1:N ATTENDANCE`; `SHIFTS 1:N ATTENDANCE`; `USERS 1:N ATTENDANCE` for verification or correction actions.
- `LEAVE_TYPES 1:N LEAVE_REQUESTS`; `USERS 1:N LEAVE_REQUESTS`; `LEAVE_REQUESTS 1:N LEAVE_REQUEST_ATTACHMENTS`; `LEAVE_REQUESTS 1:0..1 ATTENDANCE`.
- `APPEAL_TYPES 1:N APPEALS`; `USERS 1:N APPEALS`; `ATTENDANCE 1:N APPEALS`; `APPEALS 1:N APPEAL_DECISIONS`; `APPEAL_DECISIONS 0..1:0..1 APPEAL_DECISIONS`; `USERS 1:N APPEAL_DECISIONS`; `APPEALS 1:N APPEAL_ATTACHMENTS`.
- `USERS 1:N TIME_MOTION_ENTRIES`; `ATTENDANCE 1:N TIME_MOTION_ENTRIES`; `USERS 1:N NOTIFICATIONS`.

## Admin Role

**Access level:** Organization-wide administration with full CRUD on approved operational configuration, limited self-service on personal records, and no authority to modify protected Super Admin accounts or role definitions.

### Admin ERD

This is the complete Admin access ERD. It shows all 26 entities directly accessible to an Admin, every role-visible field, and how each connection supports an authorized Admin workflow. `PASSWORD_RESET_TOKENS` is intentionally excluded because an Admin has no direct access to that entity. Protected Super Admin rows remain outside the Admin update boundary.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name "read only"
        number role_level "read only"
        string description "read only"
    }
    ORGANIZATIONAL_UNITS {
        string id PK
        string unit_name "read only"
        string unit_type "read only"
        string parent_unit_id FK
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    DEPARTMENTS {
        string id PK
        string organizational_unit_id FK
        string department_name "Admin CRUD"
        string description
        string supervisor_id FK
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    POSITIONS {
        string id PK
        string position_name "Admin CRUD"
        string department_id FK
        string description
        string status "archive control"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    TEAMS {
        string id PK
        string team_name "Admin CRUD"
        string department_id FK
        string parent_team_id FK
        string supervisor_id FK "Admin assignment"
        string description
        string status
        string created_by FK
        string updated_by FK
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    DEPARTMENT_MEMBERSHIPS {
        string id PK
        string department_id FK
        string user_id FK
        string membership_role
        string start_date
        string end_date
        string status
        string assigned_by FK "Admin actor"
        timestamp created_at "backend managed"
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status
        string assigned_by FK "Admin actor"
        timestamp created_at "backend managed"
    }
    USERS {
        string uid PK
        string employee_number "managed business field"
        string first_name
        string last_name
        string email
        string role_id FK "except protected account"
        string department_id FK
        string current_team_id FK
        string supervisor_id FK
        string position_id FK
        string default_shift_id FK
        timestamp access_expires_at
        string status "lifecycle control"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
        timestamp deactivated_at "workflow managed"
        string deactivated_by FK "Admin actor"
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url "authorized upload"
        string source_provider "backend managed"
        boolean is_primary
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours
        string status "Admin managed"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        boolean email_verified "metadata only"
        timestamp last_login_at "metadata only"
        timestamp password_changed_at "metadata only"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at "own workflow"
        string status "own workflow"
    }
    SHIFTS {
        string id PK
        string shift_name "Admin CRUD"
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name "Admin CRUD"
        string holiday_date
        string holiday_type
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status "archive control"
        string created_by FK "Admin actor"
        string updated_by FK "Admin actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date
        string assigned_by FK "Admin actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date
        timestamp time_in "authorized correction"
        timestamp time_out "authorized correction"
        string status "authorized correction"
        number work_hours "server calculated"
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status "Admin decision"
        string verification_reason
        string verified_by FK "Admin actor"
        timestamp verified_at "backend managed"
        string last_corrected_by FK "Admin actor"
        timestamp last_corrected_at "backend managed"
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name "Admin CRUD"
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days "server calculated"
        string leave_duration
        string reason
        string status "Admin decision"
        string approved_by FK "Admin actor"
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at "backend managed"
        timestamp review_started_at "backend managed"
        timestamp decided_at "backend managed"
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url "authorized record"
        string file_type
        number file_size_bytes
        timestamp uploaded_at "backend managed"
    }
    APPEAL_TYPES {
        string id PK
        string type_code "read only"
        string type_name "read only"
        boolean requires_attendance "read only"
        string status "read only"
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary
        string reason
        string status "Admin decision"
        string reviewed_by FK "Admin actor"
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at "backend managed"
        timestamp review_started_at "backend managed"
        timestamp decided_at "backend managed"
        timestamp deleted_at "Super Admin workflow"
        string deleted_by FK "Super Admin actor"
        string deletion_reason
    }
    APPEAL_DECISIONS {
        string id PK
        string appeal_id FK
        string decision "Admin decision"
        string reason
        string decided_by FK "Admin actor"
        timestamp decided_at "backend managed"
        string supersedes_decision_id FK
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url "authorized record"
        string file_type
        number file_size_bytes
        timestamp uploaded_at "backend managed"
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time
        string end_time
        string entry_type
        string notes "organization read"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title "own or authorized"
        string message "own or authorized"
        string related_record_type
        string related_record_id
        timestamp read_at "own inbox"
        timestamp created_at "backend managed"
    }
    LOGS {
        string id PK
        string actor_user_id FK
        string action "organization read"
        string entity_type "organization read"
        string entity_id
        string details "organization read"
        json before_data "authorized read"
        json after_data "authorized read"
        string request_id
        timestamp created_at "immutable"
    }

    ROLES ||--o{ USERS : "reads role for managed accounts"
    ORGANIZATIONAL_UNITS o|--o{ ORGANIZATIONAL_UNITS : "contains child units"
    ORGANIZATIONAL_UNITS ||--o{ DEPARTMENTS : "contains departments"
    USERS ||--o{ ORGANIZATIONAL_UNITS : "reads unit audit actors"
    DEPARTMENTS ||--o{ TEAMS : "configures organization teams"
    DEPARTMENTS ||--o{ DEPARTMENT_MEMBERSHIPS : "manages department history"
    DEPARTMENTS ||--o{ USERS : "assigns account department"
    DEPARTMENTS ||--o{ SHIFTS : "configures shift catalog"
    DEPARTMENTS ||--o{ POSITIONS : "configures department positions"
    DEPARTMENTS ||--o{ HOLIDAYS : "scopes department holidays"
    TEAMS ||--o{ USERS : "assigns current team"
    TEAMS o|--o{ TEAMS : "contains child teams"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "manages membership history"
    TEAMS ||--o{ HOLIDAYS : "scopes team holidays"
    POSITIONS ||--o{ USERS : "assigns managed position"
    USERS ||--o{ TEAMS : "assigns team Supervisor"
    USERS ||--o{ DEPARTMENTS : "assigns department Supervisor"
    USERS ||--o{ DEPARTMENT_MEMBERSHIPS : "tracks department membership actors"
    USERS ||--o{ TEAM_MEMBERSHIPS : "tracks managed memberships"
    USERS ||--o{ USERS : "assigns reporting line"
    USERS ||--o{ USER_IMAGES : "manages authorized images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "manages internship terms"
    USERS ||--o| USER_AUTHENTICATIONS : "reads credential metadata"
    USERS ||--o{ USER_SESSIONS : "reads org and manages own sessions"
    USERS ||--o{ HOLIDAYS : "records holiday actors"
    SHIFTS ||--o{ USERS : "assigns default shift"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "schedules organization users"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "applies managed shifts"
    USER_SHIFT_ASSIGNMENTS |o--o| ATTENDANCE : "links scheduled attendance"
    USERS ||--o{ ATTENDANCE : "reads and corrects attendance"
    SHIFTS ||--o{ ATTENDANCE : "evaluates scheduled attendance"
    USERS ||--o{ LEAVE_REQUESTS : "reviews organization leave"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "configures leave categories"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "records approved absence"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "reads authorized leave evidence"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "identifies leave uploader"
    APPEAL_TYPES ||--o{ APPEALS : "reads appeal categories"
    USERS ||--o{ APPEALS : "reviews organization appeals"
    ATTENDANCE ||--o{ APPEALS : "supports correction review"
    APPEALS ||--o{ APPEAL_DECISIONS : "records decision history"
    APPEAL_DECISIONS o|--o| APPEAL_DECISIONS : "supersedes a prior decision"
    USERS ||--o{ APPEAL_DECISIONS : "makes decisions"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "reads authorized appeal evidence"
    USERS ||--o{ APPEAL_ATTACHMENTS : "identifies appeal uploader"
    USERS ||--o{ TIME_MOTION_ENTRIES : "reads organization activities"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "links daily activities"
    USERS ||--o{ LOGS : "performs audited actions"
    USERS ||--o{ NOTIFICATIONS : "reads delivery metadata"
```

### Role-specific entities and fields

| Entity | Record scope and readable fields | Fields the Admin may create or update |
|---|---|---|
| `ROLES` | Organization configuration: `id:string`, `role_name:string`, `role_level:number`, `description:string` | None; role definitions are read-only |
| `ORGANIZATIONAL_UNITS` | Organization hierarchy: `id:string`, `unit_name:string`, `unit_type:string`, `parent_unit_id:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | None; organizational-unit configuration is reserved for Super Admin |
| `DEPARTMENTS` | Organization: `id:string`, `organizational_unit_id:string`, `department_name:string`, `description:string`, `supervisor_id:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update business fields within delegated scope; archive referenced departments rather than hard-delete |
| `POSITIONS` | Organization: `id:string`, `position_name:string`, `department_id:string`, `description:string`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `position_name:string`, `department_id:string`, `description:string`, and `status:string`; use `status:string` for archival |
| `TEAMS` | Organization: `id:string`, `team_name:string`, `department_id:string`, `parent_team_id:string`, `supervisor_id:string`, `description:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update team business fields within delegated scope; a parent team must belong to the same department; archive referenced teams |
| `DEPARTMENT_MEMBERSHIPS` | Organization: `id:string`, `department_id:string`, `user_id:string`, `membership_role:string`, `start_date:string`, `end_date:string`, `status:string`, `assigned_by:string`, `created_at:timestamp` | Create, end, or reassign authorized department memberships; actor and timestamps are backend-managed |
| `TEAM_MEMBERSHIPS` | Organization: `id:string`, `team_id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `status:string`, `assigned_by:string`, `created_at:timestamp` | Create assignments using `team_id:string`, `user_id:string`, `start_date:string`, and `status:string`; end or reassign using `end_date:string` and `status:string`; actor and timestamp are backend-managed |
| `USERS` | Organization: all Master fields — `uid:string`, `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, `status:string`, `created_at:timestamp`, `updated_at:timestamp`, `deactivated_at:timestamp`, `deactivated_by:string` | Except on protected Super Admin rows, create or update `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, and `status:string`; deactivation workflow sets audit fields |
| `USER_IMAGES` | Organization: `id:string`, `user_id:string`, `image_url:string`, `source_provider:string`, `is_primary:boolean`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove organization images through the upload workflow; set `image_url:string` and `is_primary:boolean`; provider and timestamps are backend-managed |
| `INTERNSHIP_ASSIGNMENTS` | Organization: `id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, and `status:string`; removal follows retention rules |
| `USER_AUTHENTICATIONS` | Organization metadata only: `id:string`, `user_id:string`, `email_verified:boolean`, `last_login_at:timestamp`, `password_changed_at:timestamp`, `created_at:timestamp`, `updated_at:timestamp` | Own password-change/reset workflow only; no direct credential field edit |
| `USER_SESSIONS` | Organization session metadata: `id:string`, `user_id:string`, `signed_in_at:timestamp`, `last_seen_at:timestamp`, `signed_out_at:timestamp`, `status:string` | Own sign-in, heartbeat, and sign-out workflow only |
| `SHIFTS` | Organization: `id:string`, `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, `department_id:string` | Create, update, or delete `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, and `department_id:string`, subject to reference checks |
| `HOLIDAYS` | Organization: `id:string`, `holiday_name:string`, `holiday_date:string`, `holiday_type:string`, `scope_type:string`, `department_id:string`, `team_id:string`, `is_working_day:boolean`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update holiday business fields, including `holiday_type:string`; actors and timestamps are backend-managed; archive referenced records |
| `USER_SHIFT_ASSIGNMENTS` | Organization: `id:string`, `user_id:string`, `shift_id:string`, `schedule_date:string`, `assigned_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `user_id:string`, `shift_id:string`, and `schedule_date:string`; delete future assignments; actor and timestamps are backend-managed |
| `ATTENDANCE` | Organization: all Master fields — `id:string`, `user_id:string`, `shift_id:string`, `shift_assignment_id:string`, `attendance_date:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `work_hours:number`, `maximum_work_hours:number`, `approved_leave_id:string`, `leave_duration:string`, `supervisor_id:string`, `clock_in_source:string`, `clock_out_source:string`, `verification_status:string`, `verification_reason:string`, `verified_by:string`, `verified_at:timestamp`, `last_corrected_by:string`, `last_corrected_at:timestamp` | Own clock-in/out; authorized correction workflow may change `shift_id:string`, `shift_assignment_id:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `maximum_work_hours:number`, `approved_leave_id:string`, and `leave_duration:string`; verification workflow sets `verification_status:string` and `verification_reason:string`; hours and audit fields are recalculated or stamped by the server |
| `LEAVE_TYPES` | Organization: `id:string`, `leave_type_name:string`, `max_days_per_year:number` | Create, update, or delete `leave_type_name:string` and `max_days_per_year:number`, subject to reference checks |
| `LEAVE_REQUESTS` | Organization: all Master fields — `id:string`, `user_id:string`, `leave_type_id:string`, `start_date:string`, `end_date:string`, `total_days:number`, `leave_duration:string`, `reason:string`, `status:string`, `approved_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create or withdraw own pending request; for authorized organization reviews, set `status:string` and `decision_reason:string`; reviewer and timestamps are backend-managed |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization: `id:string`, `leave_request_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove files on own pending requests; organization-wide read requires request authorization |
| `APPEAL_TYPES` | Configuration: `id:string`, `type_code:string`, `type_name:string`, `requires_attendance:boolean`, `status:string` | None; Admin access is read-only |
| `APPEALS` | Organization: all Master fields, including current-decision and soft-deletion metadata | Create or withdraw own pending appeal; an authorized decision inserts `APPEAL_DECISIONS` and updates the current snapshot; soft deletion is reserved for Super Admin |
| `APPEAL_DECISIONS` | Organization decision history: `id:string`, `appeal_id:string`, `decision:string`, `reason:string`, `decided_by:string`, `decided_at:timestamp`, `supersedes_decision_id:string` | Insert an authorized decision through the review workflow; an Admin may not supersede a later Super Admin decision |
| `APPEAL_ATTACHMENTS` | Organization: `id:string`, `appeal_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove files on own pending appeals; organization-wide read requires appeal authorization |
| `TIME_MOTION_ENTRIES` | Organization: `id:string`, `user_id:string`, `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, `notes:string`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove own entries only |
| `NOTIFICATIONS` | Organization delivery metadata: `id:string`, `user_id:string`, `notification_type:string`, `related_record_type:string`, `related_record_id:string`, `read_at:timestamp`, `created_at:timestamp`. Own inbox also exposes `title:string` and `message:string` | System creates notifications; Admin may update `read_at:timestamp` on own notifications |
| `LOGS` | Organization audit records: `id:string`, `actor_user_id:string`, `action:string`, `entity_type:string`, `entity_id:string`, `details:string`, `before_data:json`, `after_data:json`, `request_id:string`, `created_at:timestamp` | No direct write. Authorized actions append logs through the server; logs are immutable |

### Hidden, masked, and backend-managed fields

- `USER_AUTHENTICATIONS.password_hash` is masked from every Admin read. `PASSWORD_RESET_TOKENS` has no direct Admin field access; only the Admin’s own reset workflow may use it.
- Raw passwords and reset tokens are never stored. The Admin cannot retrieve, set, export, or compare credential hashes.
- Protected Super Admin account rows are readable only as required for administration and cannot be updated, deactivated, reassigned, or reset by an Admin.
- Primary keys, `created_at`, `updated_at`, actor fields, calculated totals/hours, and review timestamps are backend-managed unless explicitly listed as writable.
- Notification message bodies and attachment URLs require record-level authorization; audit logs are read-only and append-only.

### Entity relationships

- `ROLES 1:N USERS`; `ORGANIZATIONAL_UNITS 0..1:N ORGANIZATIONAL_UNITS`; `ORGANIZATIONAL_UNITS 1:N DEPARTMENTS`.
- `DEPARTMENTS 1:N USERS`; `DEPARTMENTS 1:N DEPARTMENT_MEMBERSHIPS`; `DEPARTMENTS 1:N TEAMS`; `DEPARTMENTS 1:N SHIFTS`; `DEPARTMENTS 1:N POSITIONS`; `DEPARTMENTS 1:N HOLIDAYS`.
- `TEAMS 0..1:N TEAMS`; `TEAMS 1:N USERS`; `TEAMS 1:N TEAM_MEMBERSHIPS`; `TEAMS 1:N HOLIDAYS`; `POSITIONS 1:N USERS`.
- `USERS 1:N ORGANIZATIONAL_UNITS`; `USERS 1:N DEPARTMENTS`; `USERS 1:N DEPARTMENT_MEMBERSHIPS`; `USERS 1:N TEAMS`; `USERS 1:N USERS`; `USERS 1:N TEAM_MEMBERSHIPS`; `USERS 1:N USER_IMAGES`; `USERS 1:N INTERNSHIP_ASSIGNMENTS`.
- `USERS 1:0..1 USER_AUTHENTICATIONS`; `USERS 1:N USER_SESSIONS`. Password-reset-token storage is intentionally outside direct Admin access.
- `SHIFTS 1:N USERS`; `USERS 1:N USER_SHIFT_ASSIGNMENTS`; `SHIFTS 1:N USER_SHIFT_ASSIGNMENTS`; `USER_SHIFT_ASSIGNMENTS 0..1:0..1 ATTENDANCE`.
- `USERS 1:N ATTENDANCE`; `SHIFTS 1:N ATTENDANCE`; reviewer/corrector `USERS 1:N ATTENDANCE`.
- `LEAVE_TYPES 1:N LEAVE_REQUESTS`; `USERS 1:N LEAVE_REQUESTS`; `LEAVE_REQUESTS 1:N LEAVE_REQUEST_ATTACHMENTS`; `LEAVE_REQUESTS 1:0..1 ATTENDANCE`.
- `APPEAL_TYPES 1:N APPEALS`; `USERS 1:N APPEALS`; `ATTENDANCE 1:N APPEALS`; `APPEALS 1:N APPEAL_DECISIONS`; `APPEAL_DECISIONS 0..1:0..1 APPEAL_DECISIONS`; `USERS 1:N APPEAL_DECISIONS`; `APPEALS 1:N APPEAL_ATTACHMENTS`.
- `USERS 1:N TIME_MOTION_ENTRIES`; `ATTENDANCE 1:N TIME_MOTION_ENTRIES`; `USERS 1:N NOTIFICATIONS`; `USERS 1:N LOGS`.

## Super Admin Role

**Access level:** Full organization-wide administration and role configuration. “Full CRUD” applies to business fields, while credentials, audit history, generated values, and retention-protected records remain controlled.

### Super Admin ERD

This is the complete Super Admin access ERD, validated against the Dashboard, Time In/Out, Account Management, Department Management, Team Management, Appeals Management, Shift Management, Manage Holidays, Personal Attendance, Attendance Reports, Organization Structure, and Audit Log designs in the `Super Admin` image folder. It shows all 27 Master entities, every role-visible field, and the privileged workflow represented by each connection. It does not rely on the Admin diagram as an inheritance shortcut. Credential hashes remain hidden even though recovery and session governance metadata is visible.

```mermaid
erDiagram
    ROLES {
        string id PK
        string role_name "Super Admin CRUD"
        number role_level "authority order"
        string description
    }
    ORGANIZATIONAL_UNITS {
        string id PK
        string unit_name "Division or unit label"
        string unit_type "division or configured unit type"
        string parent_unit_id FK "nested organization structure"
        string status "archive control"
        string created_by FK "privileged actor"
        string updated_by FK "privileged actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    DEPARTMENTS {
        string id PK
        string organizational_unit_id FK "division or parent unit"
        string department_name "Department Name"
        string description
        string supervisor_id FK "Department Supervisor"
        string status "Active Departments source"
        string created_by FK "privileged actor"
        string updated_by FK "privileged actor"
        timestamp created_at "Date Created"
        timestamp updated_at "backend managed"
    }
    POSITIONS {
        string id PK
        string position_name "Super Admin CRUD"
        string department_id FK
        string description
        string status "archive control"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    TEAMS {
        string id PK
        string team_name "Team Name"
        string department_id FK "Department selection"
        string parent_team_id FK "Parent Team selection"
        string supervisor_id FK "Supervisor selection"
        string description "Team card description"
        string status "archive control"
        string created_by FK "privileged actor"
        string updated_by FK "privileged actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    DEPARTMENT_MEMBERSHIPS {
        string id PK
        string department_id FK
        string user_id FK
        string membership_role "member admin or supervisor"
        string start_date
        string end_date
        string status "active or ended"
        string assigned_by FK "privileged actor"
        timestamp created_at "backend managed"
    }
    TEAM_MEMBERSHIPS {
        string id PK
        string team_id FK
        string user_id FK
        string start_date
        string end_date
        string status "Members dialog selection"
        string assigned_by FK "privileged actor"
        timestamp created_at "backend managed"
    }
    USERS {
        string uid PK
        string employee_number "searchable employee ID"
        string first_name "Account first name"
        string last_name "Account last name"
        string email "Account email"
        string role_id FK "Role selection"
        string department_id FK "Department selection"
        string current_team_id FK "Team selection"
        string supervisor_id FK "Supervisor and reporting line"
        string position_id FK "Organization Structure title"
        string default_shift_id FK
        timestamp access_expires_at "Valid Until"
        string status "account lifecycle not UI Online Offline"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
        timestamp deactivated_at "workflow managed"
        string deactivated_by FK "privileged actor"
    }
    USER_IMAGES {
        string id PK
        string user_id FK
        string image_url
        string source_provider "backend managed"
        boolean is_primary
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    INTERNSHIP_ASSIGNMENTS {
        string id PK
        string user_id FK
        string start_date
        string end_date
        number daily_required_hours "Required OJT calculation"
        string status "Super Admin CRUD"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        boolean email_verified "metadata and workflow"
        timestamp last_login_at "metadata only"
        timestamp password_changed_at "server managed"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    PASSWORD_RESET_TOKENS {
        string id PK
        string user_authentication_id FK
        timestamp expires_at "metadata only"
        timestamp used_at "metadata only"
        timestamp revoked_at "revoke workflow"
        timestamp created_at "backend managed"
    }
    USER_SESSIONS {
        string id PK
        string user_id FK
        timestamp signed_in_at
        timestamp last_seen_at
        timestamp signed_out_at "revoke workflow"
        string status "Account UI Status source"
    }
    SHIFTS {
        string id PK
        string shift_name "Normal Half Day AM or Half Day PM"
        string start_time "weekly schedule legend"
        string end_time "weekly schedule legend"
        number grace_period_minutes
        string department_id FK
    }
    HOLIDAYS {
        string id PK
        string holiday_name "Holiday Name"
        string holiday_date "calendar date"
        string holiday_type "Regular Special or Company Observance"
        string scope_type
        string department_id FK
        string team_id FK
        boolean is_working_day
        string status "archive control"
        string created_by FK "privileged actor"
        string updated_by FK "privileged actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    USER_SHIFT_ASSIGNMENTS {
        string id PK
        string user_id FK
        string shift_id FK
        string schedule_date "weekly grid date"
        string assigned_by FK "privileged actor"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string shift_assignment_id FK
        string attendance_date "report and history date"
        timestamp time_in "Time In and report value"
        timestamp time_out "Time Out and report value"
        string status "Present Late Absent Half Day or Excused"
        number work_hours "Hours Rendered and Total Hours"
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id FK
        string clock_in_source
        string clock_out_source
        string verification_status "privileged decision"
        string verification_reason
        string verified_by FK "privileged actor"
        timestamp verified_at "backend managed"
        string last_corrected_by FK "privileged actor"
        timestamp last_corrected_at "backend managed"
    }
    LEAVE_TYPES {
        string id PK
        string leave_type_name "Super Admin CRUD"
        number max_days_per_year
    }
    LEAVE_REQUESTS {
        string id PK
        string user_id FK
        string leave_type_id FK
        string start_date
        string end_date
        number total_days "server calculated"
        string leave_duration
        string reason
        string status "privileged decision"
        string approved_by FK "privileged actor"
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at "backend managed"
        timestamp review_started_at "backend managed"
        timestamp decided_at "backend managed"
    }
    LEAVE_REQUEST_ATTACHMENTS {
        string id PK
        string leave_request_id FK
        string uploaded_by FK
        string file_name
        string file_url "authorized record"
        string file_type
        number file_size_bytes
        timestamp uploaded_at "backend managed"
    }
    APPEAL_TYPES {
        string id PK
        string type_code "Super Admin CRUD"
        string type_name
        boolean requires_attendance
        string status "archive control"
    }
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type_id FK
        string summary "Appeal Summary"
        string reason "Appeal Letter or Reason"
        string status "Pending Approved or Rejected"
        string reviewed_by FK "Reviewed By current snapshot"
        string supervisor_id FK
        string decision_reason
        timestamp submitted_at "backend managed"
        timestamp review_started_at "backend managed"
        timestamp decided_at "backend managed"
        timestamp deleted_at "soft-delete workflow"
        string deleted_by FK "privileged actor"
        string deletion_reason
    }
    APPEAL_DECISIONS {
        string id PK
        string appeal_id FK
        string decision "approval rejection or override"
        string reason "decision reason"
        string decided_by FK "privileged actor"
        timestamp decided_at "backend managed"
        string supersedes_decision_id FK
    }
    APPEAL_ATTACHMENTS {
        string id PK
        string appeal_id FK
        string uploaded_by FK
        string file_name
        string file_url "authorized record"
        string file_type
        number file_size_bytes
        timestamp uploaded_at "backend managed"
    }
    TIME_MOTION_ENTRIES {
        string id PK
        string user_id FK
        string attendance_id FK
        string entry_date
        string start_time "Hour range start"
        string end_time "Hour range end"
        string entry_type "Entry"
        string notes "Notes"
        timestamp created_at "backend managed"
        timestamp updated_at "backend managed"
    }
    NOTIFICATIONS {
        string id PK
        string user_id FK
        string notification_type
        string title "authorized purpose"
        string message "authorized purpose"
        string related_record_type
        string related_record_id
        timestamp read_at
        timestamp created_at "backend managed"
    }
    LOGS {
        string id PK
        string actor_user_id FK "Modified By"
        string action "Create Update or Delete filter"
        string entity_type "audited record type"
        string entity_id "audited record ID"
        string details "Audit Log Details"
        json before_data "authorized audit"
        json after_data "authorized audit"
        string request_id
        timestamp created_at "Audit Log Date"
    }

    ROLES ||--o{ USERS : "configures user authority"
    ORGANIZATIONAL_UNITS o|--o{ ORGANIZATIONAL_UNITS : "configures unit hierarchy"
    ORGANIZATIONAL_UNITS ||--o{ DEPARTMENTS : "contains departments"
    USERS ||--o{ ORGANIZATIONAL_UNITS : "audits unit changes"
    DEPARTMENTS ||--o{ TEAMS : "configures organization teams"
    DEPARTMENTS ||--o{ DEPARTMENT_MEMBERSHIPS : "governs membership history"
    DEPARTMENTS ||--o{ USERS : "governs account department"
    DEPARTMENTS ||--o{ SHIFTS : "configures shift catalog"
    DEPARTMENTS ||--o{ POSITIONS : "configures department positions"
    DEPARTMENTS ||--o{ HOLIDAYS : "configures department holidays"
    TEAMS ||--o{ USERS : "governs current team"
    TEAMS o|--o{ TEAMS : "configures child teams"
    TEAMS ||--o{ TEAM_MEMBERSHIPS : "governs membership history"
    TEAMS ||--o{ HOLIDAYS : "configures team holidays"
    POSITIONS ||--o{ USERS : "governs assigned position"
    USERS ||--o{ TEAMS : "assigns team Supervisor"
    USERS ||--o{ DEPARTMENTS : "assigns department Supervisor"
    USERS ||--o{ DEPARTMENT_MEMBERSHIPS : "governs department membership"
    USERS ||--o{ TEAM_MEMBERSHIPS : "governs user memberships"
    USERS ||--o{ USERS : "governs reporting line"
    USERS ||--o{ USER_IMAGES : "governs profile images"
    USERS ||--o{ INTERNSHIP_ASSIGNMENTS : "governs internship terms"
    USERS ||--o| USER_AUTHENTICATIONS : "governs credential metadata"
    USER_AUTHENTICATIONS ||--o{ PASSWORD_RESET_TOKENS : "governs recovery metadata"
    USERS ||--o{ USER_SESSIONS : "revokes organization sessions"
    USERS ||--o{ HOLIDAYS : "audits holiday actors"
    SHIFTS ||--o{ USERS : "governs default shift"
    USERS ||--o{ USER_SHIFT_ASSIGNMENTS : "governs user schedules"
    SHIFTS ||--o{ USER_SHIFT_ASSIGNMENTS : "configures assigned shift"
    USER_SHIFT_ASSIGNMENTS |o--o| ATTENDANCE : "links scheduled attendance"
    USERS ||--o{ ATTENDANCE : "reads verifies and corrects"
    SHIFTS ||--o{ ATTENDANCE : "governs attendance shift"
    USERS ||--o{ LEAVE_REQUESTS : "reviews organization leave"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "configures leave categories"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "records approved absence"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "governs leave evidence"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "audits leave uploader"
    APPEAL_TYPES ||--o{ APPEALS : "configures appeal categories"
    USERS ||--o{ APPEALS : "reviews organization appeals"
    ATTENDANCE ||--o{ APPEALS : "governs correction review"
    APPEALS ||--o{ APPEAL_DECISIONS : "preserves decision history"
    APPEAL_DECISIONS o|--o| APPEAL_DECISIONS : "supersedes prior decision"
    USERS ||--o{ APPEAL_DECISIONS : "makes privileged decisions"
    USERS ||--o{ APPEALS : "soft deletes"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "governs appeal evidence"
    USERS ||--o{ APPEAL_ATTACHMENTS : "audits appeal uploader"
    USERS ||--o{ TIME_MOTION_ENTRIES : "governs time motion records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "links attendance activities"
    USERS ||--o{ LOGS : "performs audited activity"
    USERS ||--o{ NOTIFICATIONS : "governs notification delivery"
```

### Role-specific entities and fields

| Entity | Record scope and readable fields | Fields the Super Admin may create or update |
|---|---|---|
| `ROLES` | Organization: `id:string`, `role_name:string`, `role_level:number`, `description:string` | Create or update `role_name:string`, `role_level:number`, and `description:string`; delete only an unassigned role |
| `ORGANIZATIONAL_UNITS` | Organization: `id:string`, `unit_name:string`, `unit_type:string`, `parent_unit_id:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `unit_name:string`, `unit_type:string`, `parent_unit_id:string`, and `status:string`; parent changes must remain cycle-free; archive referenced units |
| `DEPARTMENTS` | Organization: `id:string`, `organizational_unit_id:string`, `department_name:string`, `description:string`, `supervisor_id:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update business fields, including organizational unit and supervisor; actor/timestamp fields are backend-managed; archive referenced departments |
| `POSITIONS` | Organization: `id:string`, `position_name:string`, `department_id:string`, `description:string`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `position_name:string`, `department_id:string`, `description:string`, and `status:string`; use archival for referenced positions |
| `TEAMS` | Organization: `id:string`, `team_name:string`, `department_id:string`, `parent_team_id:string`, `supervisor_id:string`, `description:string`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update team business fields; `parent_team_id:string` is the Team dropdown in the New Team UI and must reference the same department; archive referenced teams |
| `DEPARTMENT_MEMBERSHIPS` | Organization: `id:string`, `department_id:string`, `user_id:string`, `membership_role:string`, `start_date:string`, `end_date:string`, `status:string`, `assigned_by:string`, `created_at:timestamp` | Create assignments from the Department member list; close or reassign them by setting `end_date:string` and `status:string`; actor and timestamp are backend-managed |
| `TEAM_MEMBERSHIPS` | Organization: `id:string`, `team_id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `status:string`, `assigned_by:string`, `created_at:timestamp` | Create assignments using `team_id:string`, `user_id:string`, `start_date:string`, and `status:string`; end or reassign using `end_date:string` and `status:string`; actor and timestamp are backend-managed |
| `USERS` | Organization: all Master fields — `uid:string`, `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, `status:string`, `created_at:timestamp`, `updated_at:timestamp`, `deactivated_at:timestamp`, `deactivated_by:string` | Create or update all business fields: `employee_number:string`, `first_name:string`, `last_name:string`, `email:string`, `role_id:string`, `department_id:string`, `current_team_id:string`, `supervisor_id:string`, `position_id:string`, `default_shift_id:string`, `access_expires_at:timestamp`, and `status:string`; deactivation workflow sets audit fields |
| `USER_IMAGES` | Organization: `id:string`, `user_id:string`, `image_url:string`, `source_provider:string`, `is_primary:boolean`, `created_at:timestamp`, `updated_at:timestamp` | Create, update, or remove images through the upload workflow; set `user_id:string`, `image_url:string`, and `is_primary:boolean`; provider and timestamps are backend-managed |
| `INTERNSHIP_ASSIGNMENTS` | Organization: `id:string`, `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, `status:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `user_id:string`, `start_date:string`, `end_date:string`, `daily_required_hours:number`, and `status:string`; removal follows retention rules |
| `USER_AUTHENTICATIONS` | Organization metadata only: `id:string`, `user_id:string`, `email_verified:boolean`, `last_login_at:timestamp`, `password_changed_at:timestamp`, `created_at:timestamp`, `updated_at:timestamp` | Create local-credential enrollment and force-reset workflows; the server alone writes `password_hash:string`, login timestamps, and password-change timestamps |
| `PASSWORD_RESET_TOKENS` | Organization recovery metadata: `id:string`, `user_authentication_id:string`, `expires_at:timestamp`, `used_at:timestamp`, `revoked_at:timestamp`, `created_at:timestamp` | Issue, consume, or revoke through the reset workflow; the server writes token metadata and the hidden `token_hash:string` |
| `USER_SESSIONS` | Organization: `id:string`, `user_id:string`, `signed_in_at:timestamp`, `last_seen_at:timestamp`, `signed_out_at:timestamp`, `status:string` | Create through sign-in; update heartbeat, sign-out, or revocation state; delete only expired sessions under retention policy |
| `SHIFTS` | Organization: `id:string`, `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, `department_id:string` | Create, update, or delete `shift_name:string`, `start_time:string`, `end_time:string`, `grace_period_minutes:number`, and `department_id:string`, subject to reference checks |
| `HOLIDAYS` | Organization: `id:string`, `holiday_name:string`, `holiday_date:string`, `holiday_type:string`, `scope_type:string`, `department_id:string`, `team_id:string`, `is_working_day:boolean`, `status:string`, `created_by:string`, `updated_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update holiday business fields, including `holiday_type:string`; actors and timestamps are backend-managed; archive referenced records |
| `USER_SHIFT_ASSIGNMENTS` | Organization: `id:string`, `user_id:string`, `shift_id:string`, `schedule_date:string`, `assigned_by:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `user_id:string`, `shift_id:string`, and `schedule_date:string`; delete future assignments; actor and timestamps are backend-managed |
| `ATTENDANCE` | Organization: all Master fields — `id:string`, `user_id:string`, `shift_id:string`, `shift_assignment_id:string`, `attendance_date:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `work_hours:number`, `maximum_work_hours:number`, `approved_leave_id:string`, `leave_duration:string`, `supervisor_id:string`, `clock_in_source:string`, `clock_out_source:string`, `verification_status:string`, `verification_reason:string`, `verified_by:string`, `verified_at:timestamp`, `last_corrected_by:string`, `last_corrected_at:timestamp` | Own clock-in/out workflow only creates attendance; authorized correction may change `shift_id:string`, `shift_assignment_id:string`, `attendance_date:string`, `time_in:timestamp`, `time_out:timestamp`, `status:string`, `maximum_work_hours:number`, `approved_leave_id:string`, and `leave_duration:string`; verification sets `verification_status:string` and `verification_reason:string`; derived hours and audit fields are backend-managed |
| `LEAVE_TYPES` | Organization: `id:string`, `leave_type_name:string`, `max_days_per_year:number` | Create, update, or delete `leave_type_name:string` and `max_days_per_year:number`, subject to reference checks |
| `LEAVE_REQUESTS` | Organization: all Master fields — `id:string`, `user_id:string`, `leave_type_id:string`, `start_date:string`, `end_date:string`, `total_days:number`, `leave_duration:string`, `reason:string`, `status:string`, `approved_by:string`, `supervisor_id:string`, `decision_reason:string`, `submitted_at:timestamp`, `review_started_at:timestamp`, `decided_at:timestamp` | Create or withdraw only the Super Admin’s own pending request using `leave_type_id:string`, `start_date:string`, `end_date:string`, `leave_duration:string`, and `reason:string`; organization review decisions set `status:string` and `decision_reason:string`; the server calculates totals and stamps actors/timestamps |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization: `id:string`, `leave_request_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove authorized files; storage workflow populates file metadata, URL, actor, and timestamp |
| `APPEAL_TYPES` | Organization: `id:string`, `type_code:string`, `type_name:string`, `requires_attendance:boolean`, `status:string` | Create or update `type_code:string`, `type_name:string`, `requires_attendance:boolean`, and `status:string`; archive referenced types |
| `APPEALS` | Organization: all Master fields, including current-decision and soft-deletion metadata | Create or withdraw only the Super Admin's own pending appeal; an organization review inserts `APPEAL_DECISIONS` and updates the current snapshot; Delete Appeal populates `deleted_at`, `deleted_by`, and `deletion_reason` |
| `APPEAL_DECISIONS` | Organization: `id:string`, `appeal_id:string`, `decision:string`, `reason:string`, `decided_by:string`, `decided_at:timestamp`, `supersedes_decision_id:string` | Insert decisions and override an earlier decision by referencing it in `supersedes_decision_id`; records are immutable |
| `APPEAL_ATTACHMENTS` | Organization: `id:string`, `appeal_id:string`, `uploaded_by:string`, `file_name:string`, `file_url:string`, `file_type:string`, `file_size_bytes:number`, `uploaded_at:timestamp` | Upload or remove authorized files; storage workflow populates file metadata, URL, actor, and timestamp |
| `TIME_MOTION_ENTRIES` | Organization: `id:string`, `user_id:string`, `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, `notes:string`, `created_at:timestamp`, `updated_at:timestamp` | Create or update `user_id:string`, `attendance_id:string`, `entry_date:string`, `start_time:string`, `end_time:string`, `entry_type:string`, and `notes:string`; deletion follows retention policy |
| `NOTIFICATIONS` | Organization: `id:string`, `user_id:string`, `notification_type:string`, `title:string`, `message:string`, `related_record_type:string`, `related_record_id:string`, `read_at:timestamp`, `created_at:timestamp` | Create delivery requests using `user_id:string`, `notification_type:string`, `title:string`, `message:string`, `related_record_type:string`, and `related_record_id:string`; recipient or system updates `read_at:timestamp`; deletion follows retention policy |
| `LOGS` | Organization: `id:string`, `actor_user_id:string`, `action:string`, `entity_type:string`, `entity_id:string`, `details:string`, `before_data:json`, `after_data:json`, `request_id:string`, `created_at:timestamp` | No direct update or delete. Authorized actions append immutable logs through the server |

### Super Admin UI-derived values and query projections

The following values visible in the reviewed Super Admin designs are intentionally derived and are not additional physical columns:

- Account Management **Status** (`Online` or `Offline`) comes from the latest effective `USER_SESSIONS` state; `USERS.status` remains the account lifecycle value.
- Total Employees, Department Admins, Active Departments, department member counts, dashboard clock-in/out counts, and appeal summary cards are aggregate queries.
- Team member avatars and counts come from active `TEAM_MEMBERSHIPS`; department member lists and counts come from active `DEPARTMENT_MEMBERSHIPS`.
- The Organization Structure tree combines recursive `ORGANIZATIONAL_UNITS`, `DEPARTMENTS`, `TEAMS.parent_team_id`, `USERS.supervisor_id`, and `POSITIONS`.
- Time In/Out state is derived from the current attendance row: no `time_in` means awaiting sign-in, `time_in` without `time_out` means timed in, and both timestamps mean timed out.
- Total Hours, Required OJT Hours, Remaining Hours, Completion, Days Present, Attendance Rate, and weekly attendance chart values are calculated from `ATTENDANCE`, applicable `INTERNSHIP_ASSIGNMENTS`, shifts, holidays, and approved leave.
- Accepted in the UI is the display label for canonical `APPEALS.status = approved`; no separate `accepted` value is stored.
- CSV and PDF exports for Accounts, Attendance Reports, and Audit Logs are generated from the authorized filtered query and do not require export tables.

### Hidden, masked, and backend-managed fields

- `USER_AUTHENTICATIONS.password_hash` and `PASSWORD_RESET_TOKENS.token_hash` are never readable, including by a Super Admin. Raw passwords and reset tokens are never stored.
- Credential creation, password reset, token issue/consumption, and session invalidation must run through server workflows; direct hash edits are prohibited.
- Primary keys, audit timestamps, actor IDs, calculated values, and automatic status transitions are backend-managed unless explicitly listed as business inputs.
- `LOGS` is append-only. Historical attendance, decisions, and assignments follow retention or archival rules even when the role otherwise has full CRUD.
- Attachment URLs and notification contents still require an authorized business purpose; Super Admin access must be audited.

### Entity relationships

- `ROLES 1:N USERS`; `ORGANIZATIONAL_UNITS 0..1:N ORGANIZATIONAL_UNITS`; `ORGANIZATIONAL_UNITS 1:N DEPARTMENTS`.
- `DEPARTMENTS 1:N USERS`; `DEPARTMENTS 1:N DEPARTMENT_MEMBERSHIPS`; `DEPARTMENTS 1:N TEAMS`; `DEPARTMENTS 1:N SHIFTS`; `DEPARTMENTS 1:N POSITIONS`; `DEPARTMENTS 1:N HOLIDAYS`.
- `TEAMS 0..1:N TEAMS`; `TEAMS 1:N USERS`; `TEAMS 1:N TEAM_MEMBERSHIPS`; `TEAMS 1:N HOLIDAYS`; `POSITIONS 1:N USERS`.
- `USERS 1:N ORGANIZATIONAL_UNITS`; `USERS 1:N DEPARTMENTS`; `USERS 1:N DEPARTMENT_MEMBERSHIPS`; `USERS 1:N TEAMS`; `USERS 1:N USERS`; `USERS 1:N TEAM_MEMBERSHIPS`; `USERS 1:N USER_IMAGES`; `USERS 1:N INTERNSHIP_ASSIGNMENTS`.
- `USERS 1:0..1 USER_AUTHENTICATIONS`; `USER_AUTHENTICATIONS 1:N PASSWORD_RESET_TOKENS`; `USERS 1:N USER_SESSIONS`.
- `USERS 1:N HOLIDAYS`; `SHIFTS 1:N USERS`; `USERS 1:N USER_SHIFT_ASSIGNMENTS`; `SHIFTS 1:N USER_SHIFT_ASSIGNMENTS`.
- `USER_SHIFT_ASSIGNMENTS 0..1:0..1 ATTENDANCE`; `USERS 1:N ATTENDANCE`; `SHIFTS 1:N ATTENDANCE`; reviewer/corrector `USERS 1:N ATTENDANCE`.
- `LEAVE_TYPES 1:N LEAVE_REQUESTS`; `USERS 1:N LEAVE_REQUESTS`; `LEAVE_REQUESTS 1:N LEAVE_REQUEST_ATTACHMENTS`; `USERS 1:N LEAVE_REQUEST_ATTACHMENTS`; `LEAVE_REQUESTS 1:0..1 ATTENDANCE`.
- `APPEAL_TYPES 1:N APPEALS`; `USERS 1:N APPEALS`; `ATTENDANCE 1:N APPEALS`; `APPEALS 1:N APPEAL_DECISIONS`; `APPEAL_DECISIONS 0..1:0..1 APPEAL_DECISIONS`; `USERS 1:N APPEAL_DECISIONS`; `APPEALS 1:N APPEAL_ATTACHMENTS`; `USERS 1:N APPEAL_ATTACHMENTS`.
- `USERS 1:N TIME_MOTION_ENTRIES`; `ATTENDANCE 1:N TIME_MOTION_ENTRIES`; `USERS 1:N NOTIFICATIONS`; `USERS 1:N LOGS`.

## ERD Constraints

| Entity or relationship | Constraint |
|---|---|
| All role access views | Entity and field names and data types match the Master ERD. |
| `USERS.uid` | Primary user identifier. |
| `USERS.role_id` | Foreign key to `ROLES.id`. |
| `USERS.email` | Unique. |
| `USERS.employee_number` | Unique. |
| `ORGANIZATIONAL_UNITS.parent_unit_id` | Nullable self-reference. A unit cannot parent itself or create a hierarchy cycle. Referenced units are archived rather than physically deleted. |
| `ORGANIZATIONAL_UNITS` | Unit names are unique within the same parent and unit type. Canonical `unit_type` values must be controlled by configuration or an approved enum. |
| `DEPARTMENTS.organizational_unit_id` | Required FK to the organization unit that contains the department. |
| `DEPARTMENTS.supervisor_id` | Nullable FK to the current department supervisor. The selected user must have an active department membership and an eligible role. |
| `DEPARTMENTS` | Department names are case-insensitively unique within an organizational unit. Referenced departments are archived through `status`. |
| `DEPARTMENT_MEMBERSHIPS` | One active department membership per user when the business rule permits only one current department. Only one active `membership_role = supervisor` row may exist per department when the UI supports one supervisor. |
| `USERS.department_id` | Current department pointer; it must match the user's active `DEPARTMENT_MEMBERSHIPS` row. |
| `USERS.current_team_id` | Current team reference; membership history is stored in `TEAM_MEMBERSHIPS`, and the team must belong to the user's current department. |
| `TEAMS.parent_team_id` | Nullable same-department self-reference. A team cannot parent itself or create a hierarchy cycle. |
| `TEAMS` | Team names are case-insensitively unique within a department and parent team. Referenced teams are archived through `status`. |
| `TEAM_MEMBERSHIPS` | One active row per user when the user has one current team. |
| `USER_IMAGES` | At most one `is_primary = true` row per user. |
| `USER_AUTHENTICATIONS.user_id` | Unique; an active local password-login account has exactly one credential row. |
| `USER_AUTHENTICATIONS.password_hash` | Stores only an adaptive password hash; password hashes are not exposed through role-level reads. |
| `PASSWORD_RESET_TOKENS.token_hash` | Unique; stores only a hash of the raw reset token. |
| `PASSWORD_RESET_TOKENS` | A reset is valid only while unexpired, unused, and not revoked. Issuing a replacement revokes earlier unused tokens; successful use populates `used_at`, updates the credential, and invalidates the user's active sessions. |
| `USER_SESSIONS` | Source for the Account Management UI's derived Online/Offline **Status** value. |
| `USERS.status` | Account lifecycle status, separate from session presence. |
| `USERS.deactivated_at`, `deactivated_by` | Account deactivation fields. |
| `INTERNSHIP_ASSIGNMENTS` | Non-overlapping active date ranges per user. |
| `USER_SHIFT_ASSIGNMENTS` | Unique `(user_id, schedule_date)`. |
| `USERS.default_shift_id` | Fallback shift when no dated assignment exists. |
| `ATTENDANCE.shift_assignment_id` | Nullable FK to the dated assignment used for the attendance row; null only when the applied `shift_id` came from an approved fallback or override. |
| `ATTENDANCE` | Unique `(user_id, attendance_date)`; one daily attendance row may be sourced by at most one dated shift assignment. |
| `HOLIDAYS.holiday_type` | Canonical values: `regular_holiday`, `special_non_working_day`, `company_observance`. It is independent from `scope_type`. |
| `HOLIDAYS` | Unique holiday date and null-safe scope combination. |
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
| `APPEAL_DECISIONS` | Append-only. Every approval or rejection inserts one row; existing decisions are never updated or deleted. |
| `APPEAL_DECISIONS.decision`, `reason` | Canonical decisions are `approved` and `rejected`; `reason` is required for `rejected`. |
| `APPEAL_DECISIONS.supersedes_decision_id` | Nullable unique self-reference to an earlier decision for the same appeal. It is required for a Super Admin override and cannot create a cycle. |
| `APPEALS.status`, `reviewed_by`, `decision_reason`, `decided_at` | Current-decision snapshot; it must match the latest effective `APPEAL_DECISIONS` row. |
| `APPEALS.deleted_at`, `deleted_by`, `deletion_reason` | Soft-deletion metadata written together; the reason is required. Normal queries exclude deleted appeals while decision and audit history remains retained. |
| Leave requests | Stored in `LEAVE_REQUESTS`. |
| Attendance disputes | Stored in `APPEALS`. |
| Request attachments | Parent request and uploader foreign keys. |
| `TIME_MOTION_ENTRIES` | User and attendance foreign keys. |
| Supervisor report filters | “All” filter selections remain restricted to users linked by `USERS.supervisor_id` or teams linked by `TEAMS.supervisor_id`; filters cannot expand authorization scope. |
| `NOTIFICATIONS.read_at` | Notification read-state timestamp. |
| Attendance correction notification | Populating `ATTENDANCE.last_corrected_by` and `last_corrected_at` creates an `attendance_correction` notification linked through `related_record_type` and `related_record_id`. |
| `LOGS` | Append-only immutable audit events. Updates and deletes are prohibited; `actor_user_id` may be null only for an identified system process. |
| `LOGS.entity_type`, `entity_id` | Identify the affected record. `details` and before/after snapshots must be sufficient to render the Audit Log after the target record changes. |
| `LOGS` indexes | Index `created_at`, `(actor_user_id, created_at)`, `(action, created_at)`, and `(entity_type, entity_id)` for the Super Admin filters and detail lookup. |
| Derived Figma values | No duplicate stored columns. |

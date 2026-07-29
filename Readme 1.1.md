# Ollopa AMS — Master and Role-Based ERD Reference

## Purpose

This document is the team's ERD-only reference for the Ollopa Attendance Management System. It contains the master data model and the role-scoped ERDs for Intern, Supervisor, Admin, and Super Admin.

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
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_name
        string department_id FK
        string team_id FK
        string supervisor_id FK
        string shift_id FK
        string status
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string provider
        string provider_user_id
        boolean email_verified
        timestamp last_login_at
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    SHIFT_SCHEDULES {
        string id PK
        string user_id FK
        string shift_id FK
        string effective_date
        string end_date
        string supervisor_id
        string department_id
        string team_id
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id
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
        string supervisor_id
        timestamp submitted_at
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
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type
        string reason
        string status
        string reviewed_by FK
        string supervisor_id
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
    TEAMS ||--o{ USERS : "groups"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_AUTHENTICATIONS : "authenticates through"
    USERS ||--o{ SHIFT_SCHEDULES : "receives"
    SHIFTS ||--o{ SHIFT_SCHEDULES : "defines"
    USERS ||--o{ ATTENDANCE : "records"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
```

## Entity Summary

| Entity | ERD Purpose |
|---|---|
| `ROLES` | Defines system roles and their levels |
| `DEPARTMENTS` | Represents organizational departments |
| `TEAMS` | Groups users under a department and supervisor |
| `USERS` | Stores workforce profile, assignment, role, and account status data |
| `USER_AUTHENTICATIONS` | Stores authentication-provider metadata linked to a user |
| `SHIFTS` | Defines reusable work schedules |
| `SHIFT_SCHEDULES` | Assigns shifts to users for an effective date range |
| `ATTENDANCE` | Stores daily time-in, time-out, status, and credited work hours |
| `LEAVE_TYPES` | Defines available leave categories |
| `LEAVE_REQUESTS` | Stores user leave requests and approval details |
| `LEAVE_REQUEST_ATTACHMENTS` | Stores uploaded supporting files for leave requests |
| `APPEALS` | Stores attendance correction or dispute requests |
| `APPEAL_ATTACHMENTS` | Stores uploaded supporting files for attendance appeals |
| `TIME_MOTION_ENTRIES` | Stores hourly work activities and notes linked to an attendance record |
| `LOGS` | Stores operational activity records |

## Key Relationship Summary

| Parent Entity | Child Entity | Relationship |
|---|---|---|
| `ROLES` | `USERS` | A role classifies many users |
| `DEPARTMENTS` | `TEAMS` | A department contains many teams |
| `DEPARTMENTS` | `USERS` | A department contains many users |
| `DEPARTMENTS` | `SHIFTS` | A department owns many shifts |
| `TEAMS` | `USERS` | A team groups many users |
| `USERS` | `USERS` | A supervisor may supervise many users |
| `USERS` | `USER_AUTHENTICATIONS` | A user authenticates through one or more providers |
| `USERS` | `SHIFT_SCHEDULES` | A user may receive many shift assignments |
| `SHIFTS` | `SHIFT_SCHEDULES` | A shift may define many assignments |
| `USERS` | `ATTENDANCE` | A user may record many attendance entries |
| `SHIFTS` | `ATTENDANCE` | A shift may apply to many attendance entries |
| `USERS` | `LEAVE_REQUESTS` | A user may submit and approve leave requests |
| `LEAVE_TYPES` | `LEAVE_REQUESTS` | A leave type categorizes many requests |
| `LEAVE_REQUESTS` | `ATTENDANCE` | An approved half-day leave may cap attendance credit |
| `LEAVE_REQUESTS` | `LEAVE_REQUEST_ATTACHMENTS` | A leave request may have many supporting files |
| `USERS` | `LEAVE_REQUEST_ATTACHMENTS` | A user may upload many leave-request files |
| `USERS` | `APPEALS` | A user may submit and review appeals |
| `ATTENDANCE` | `APPEALS` | An attendance record may be disputed by appeals |
| `APPEALS` | `APPEAL_ATTACHMENTS` | An appeal may have many supporting files |
| `USERS` | `APPEAL_ATTACHMENTS` | A user may upload many appeal files |
| `USERS` | `TIME_MOTION_ENTRIES` | A user may record many time-and-motion entries |
| `ATTENDANCE` | `TIME_MOTION_ENTRIES` | An attendance record may contain many time-and-motion entries |
| `USERS` | `LOGS` | A user may generate many log records |

---

# Role-Based ERDs

## Intern ERD

**Scope:** Own records and assigned configuration.

```mermaid
erDiagram
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_name
        string department_id FK
        string team_id FK
        string supervisor_id FK
        string shift_id FK
        string status
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string provider
        string provider_user_id
        boolean email_verified
        timestamp last_login_at
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    SHIFT_SCHEDULES {
        string id PK
        string user_id FK
        string shift_id FK
        string effective_date
        string end_date
        string supervisor_id
        string department_id
        string team_id
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id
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
        string supervisor_id
        timestamp submitted_at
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
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type
        string reason
        string status
        string reviewed_by FK
        string supervisor_id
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
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    TEAMS ||--o{ USERS : "groups"
    USERS ||--o{ USER_AUTHENTICATIONS : "authenticates through"
    USERS ||--o{ SHIFT_SCHEDULES : "receives"
    SHIFTS ||--o{ SHIFT_SCHEDULES : "defines"
    USERS ||--o{ ATTENDANCE : "records"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
```

### Intern ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `USERS` | Own profile | — | ✓ | Safe profile fields | — |
| `USER_AUTHENTICATIONS` | Own authentication records | ✓ | ✓ | ✓ | ✓ |
| `DEPARTMENTS` | Assigned department | — | ✓ | — | — |
| `TEAMS` | Assigned team | — | ✓ | — | — |
| `SHIFTS` | Assigned shift | — | ✓ | — | — |
| `SHIFT_SCHEDULES` | Own assignments | — | ✓ | — | — |
| `ATTENDANCE` | Own records | Clock in | ✓ | Clock out | — |
| `LEAVE_TYPES` | Configuration | — | ✓ | — | — |
| `LEAVE_REQUESTS` | Own requests | ✓ | ✓ | — | Pending only |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own leave requests | ✓ | ✓ | — | Own files |
| `APPEALS` | Own appeals | ✓ | ✓ | — | Pending only |
| `APPEAL_ATTACHMENTS` | Files on own appeals | ✓ | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Own attendance activities | ✓ | ✓ | ✓ | Own entries |
| `LOGS` | Own operational events | ✓ | — | — | — |

## Supervisor ERD

**Scope:** Own records, assigned configuration, and direct-report team records.

```mermaid
erDiagram
    DEPARTMENTS {
        string id PK
        string department_name
        string description
    }
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_name
        string department_id FK
        string team_id FK
        string supervisor_id FK
        string shift_id FK
        string status
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string provider
        string provider_user_id
        boolean email_verified
        timestamp last_login_at
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    SHIFT_SCHEDULES {
        string id PK
        string user_id FK
        string shift_id FK
        string effective_date
        string end_date
        string supervisor_id
        string department_id
        string team_id
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id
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
        string supervisor_id
        timestamp submitted_at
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
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type
        string reason
        string status
        string reviewed_by FK
        string supervisor_id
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
    LOGS {
        string id PK
        string user_id FK
        string action
        string module
        string record_id
        timestamp created_at
    }

    DEPARTMENTS ||--o{ TEAMS : "contains"
    DEPARTMENTS ||--o{ USERS : "contains"
    DEPARTMENTS ||--o{ SHIFTS : "owns"
    TEAMS ||--o{ USERS : "groups"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_AUTHENTICATIONS : "authenticates through"
    USERS ||--o{ SHIFT_SCHEDULES : "receives"
    SHIFTS ||--o{ SHIFT_SCHEDULES : "defines"
    USERS ||--o{ ATTENDANCE : "records"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
```

### Supervisor ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `USERS` | Own profile and direct reports | — | ✓ | Own safe fields | — |
| `USER_AUTHENTICATIONS` | Own authentication records | ✓ | ✓ | ✓ | ✓ |
| `DEPARTMENTS` | Assigned configuration | — | ✓ | — | — |
| `TEAMS` | Own and supervised teams | — | ✓ | — | — |
| `SHIFTS` | Assigned/team configuration | — | ✓ | — | — |
| `SHIFT_SCHEDULES` | Own and team assignments | Team | ✓ | Team | Team |
| `ATTENDANCE` | Own and team records | Own clock in | ✓ | Own clock out | — |
| `LEAVE_TYPES` | Configuration | — | ✓ | — | — |
| `LEAVE_REQUESTS` | Own and team requests | Own | ✓ | Team decisions | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Files on own and team leave requests | Own | ✓ | — | Own files |
| `APPEALS` | Own and team appeals | Own | ✓ | Team decisions | Own pending |
| `APPEAL_ATTACHMENTS` | Files on own and team appeals | Own | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Own and team attendance activities | Own | ✓ | Own | Own |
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
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_name
        string department_id FK
        string team_id FK
        string supervisor_id FK
        string shift_id FK
        string status
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string provider
        string provider_user_id
        boolean email_verified
        timestamp last_login_at
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    SHIFT_SCHEDULES {
        string id PK
        string user_id FK
        string shift_id FK
        string effective_date
        string end_date
        string supervisor_id
        string department_id
        string team_id
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id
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
        string supervisor_id
        timestamp submitted_at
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
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type
        string reason
        string status
        string reviewed_by FK
        string supervisor_id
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
    TEAMS ||--o{ USERS : "groups"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_AUTHENTICATIONS : "authenticates through"
    USERS ||--o{ SHIFT_SCHEDULES : "receives"
    SHIFTS ||--o{ SHIFT_SCHEDULES : "defines"
    USERS ||--o{ ATTENDANCE : "records"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
```

### Admin ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Configuration | — | ✓ | — | — |
| `USERS` | Organization except protected Super Admin changes | ✓ | ✓ | ✓ | — |
| `USER_AUTHENTICATIONS` | Organization read; own writes | Own | ✓ | Own | Own |
| `DEPARTMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `TEAMS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `SHIFTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `SHIFT_SCHEDULES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `ATTENDANCE` | Organization | Own clock in | ✓ | Own clock out and corrections | — |
| `LEAVE_TYPES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `LEAVE_REQUESTS` | Organization | Own | ✓ | Decision fields | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization | Own | ✓ | — | Own files |
| `APPEALS` | Organization | Own | ✓ | Decision fields | Own pending |
| `APPEAL_ATTACHMENTS` | Organization | Own | ✓ | — | Own files |
| `TIME_MOTION_ENTRIES` | Organization | Own | ✓ | Own | Own |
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
    TEAMS {
        string id PK
        string team_name
        string department_id FK
        string supervisor_id FK
    }
    USERS {
        string uid PK
        string employee_number
        string first_name
        string last_name
        string email
        string role_name
        string department_id FK
        string team_id FK
        string supervisor_id FK
        string shift_id FK
        string status
    }
    USER_AUTHENTICATIONS {
        string id PK
        string user_id FK
        string provider
        string provider_user_id
        boolean email_verified
        timestamp last_login_at
    }
    SHIFTS {
        string id PK
        string shift_name
        string start_time
        string end_time
        number grace_period_minutes
        string department_id FK
    }
    SHIFT_SCHEDULES {
        string id PK
        string user_id FK
        string shift_id FK
        string effective_date
        string end_date
        string supervisor_id
        string department_id
        string team_id
    }
    ATTENDANCE {
        string id PK
        string user_id FK
        string shift_id FK
        string attendance_date
        timestamp time_in
        timestamp time_out
        string status
        number work_hours
        number maximum_work_hours
        string approved_leave_id FK
        string leave_duration
        string supervisor_id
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
        string supervisor_id
        timestamp submitted_at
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
    APPEALS {
        string id PK
        string user_id FK
        string attendance_id FK
        string appeal_type
        string reason
        string status
        string reviewed_by FK
        string supervisor_id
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
    TEAMS ||--o{ USERS : "groups"
    USERS ||--o{ USERS : "supervises"
    USERS ||--o{ USER_AUTHENTICATIONS : "authenticates through"
    USERS ||--o{ SHIFT_SCHEDULES : "receives"
    SHIFTS ||--o{ SHIFT_SCHEDULES : "defines"
    USERS ||--o{ ATTENDANCE : "records"
    SHIFTS ||--o{ ATTENDANCE : "applies to"
    USERS ||--o{ LEAVE_REQUESTS : "submits"
    LEAVE_TYPES ||--o{ LEAVE_REQUESTS : "categorizes"
    LEAVE_REQUESTS ||--o| ATTENDANCE : "caps half-day credit"
    LEAVE_REQUESTS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "has"
    USERS ||--o{ LEAVE_REQUEST_ATTACHMENTS : "uploads"
    USERS ||--o{ LEAVE_REQUESTS : "approves"
    USERS ||--o{ APPEALS : "submits"
    ATTENDANCE ||--o{ APPEALS : "is disputed by"
    USERS ||--o{ APPEALS : "reviews"
    APPEALS ||--o{ APPEAL_ATTACHMENTS : "has"
    USERS ||--o{ APPEAL_ATTACHMENTS : "uploads"
    USERS ||--o{ TIME_MOTION_ENTRIES : "records"
    ATTENDANCE ||--o{ TIME_MOTION_ENTRIES : "contains"
    USERS ||--o{ LOGS : "generates"
```

### Super Admin ERD Permissions

| Entity | Scope | Create | Read | Update | Delete |
|---|---|:---:|:---:|:---:|:---:|
| `ROLES` | Configuration | ✓ | ✓ | ✓ | ✓ |
| `USERS` | Organization | ✓ | ✓ | ✓ | — |
| `USER_AUTHENTICATIONS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `DEPARTMENTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `TEAMS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `SHIFTS` | Organization | ✓ | ✓ | ✓ | ✓ |
| `SHIFT_SCHEDULES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `ATTENDANCE` | Organization | Own clock in | ✓ | Own clock out and corrections | — |
| `LEAVE_TYPES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `LEAVE_REQUESTS` | Organization | Own | ✓ | Decision fields | Own pending |
| `LEAVE_REQUEST_ATTACHMENTS` | Organization | ✓ | ✓ | — | ✓ |
| `APPEALS` | Organization | Own | ✓ | Decision fields | Own pending |
| `APPEAL_ATTACHMENTS` | Organization | ✓ | ✓ | — | ✓ |
| `TIME_MOTION_ENTRIES` | Organization | ✓ | ✓ | ✓ | ✓ |
| `LOGS` | Organization | Own events | ✓ | — | — |

## ERD Consistency Rules

1. All role-based ERDs use the exact entity names and fields defined in the master ERD.
2. Foreign-key fields retain the same names across every diagram.
3. A role-based diagram may omit inaccessible entities or relationships, but it must not create a different data model.
4. `USERS.uid` is the primary identifier for a user.
5. `supervisor_id`, `department_id`, and `team_id` provide role and scope connections.
6. `LOGS` remains append-only for operational history.
7. User, attendance, and log records should follow a retention-first approach rather than hard deletion.
8. Pending leave requests and appeals may be deleted only by their owner, according to the role permission rules.
9. `TIME_MOTION_ENTRIES` must belong to both a user and the attendance record for the active work session.
10. `LEAVE_REQUEST_ATTACHMENTS` must belong to a leave request, and `uploaded_by` must identify the user who uploaded the file.
11. Deleting a leave request must also remove or archive its attachment metadata and stored files according to the system retention policy.
12. `APPEALS.submitted_at` is the single canonical submission timestamp; do not store separate appeal-date, appeal-time, or submitted-date fields.
13. `APPEALS.review_started_at` and `APPEALS.decided_at` record the review timeline; they remain empty until those workflow stages occur.
14. `APPEAL_ATTACHMENTS` must belong to an appeal, and `uploaded_by` must identify the user who uploaded the file.
15. Deleting a pending appeal must also remove or archive its attachment metadata and stored files according to the system retention policy.
16. Selecting `Leave` in the shared appeal dialog creates a `LEAVE_REQUESTS` record; attendance-related selections such as `Absent`, `Late`, and `Other` create an `APPEALS` record linked through `attendance_id`.

# FieldOne Database Design

Version: 1.0

Status: Under Development
# Database Design

## Database Overview

FieldOne uses a relational database to manage employees, organizations, tasks, attendance, leave requests, work reports and system settings.

The database is designed to be scalable, secure and suitable for multiple organizations.

---

# Table 01 : Organization

| Field Name | Data Type | Required |
|------------|-----------|----------|
| organization_id | UUID | Yes |
| organization_name | Text | Yes |
| organization_code | Text | Yes |
| address | Text | No |
| mobile_number | Text | No |
| email | Text | No |
| website | Text | No |
| status | Boolean | Yes |
| created_at | DateTime | Yes |
| updated_at | DateTime | Yes |

---

# Table 02 : Employee

| Field Name | Data Type | Required |
|------------|-----------|----------|
| employee_id | UUID | Yes |
| employee_code | Text | Yes |
| full_name | Text | Yes |
| mobile_number | Text | Yes |
| email | Text | No |
| password_hash | Text | Yes |
| organization_id | UUID | Yes |
| department | Text | Yes |
| designation | Text | Yes |
| role | Text | Yes |
| status | Boolean | Yes |
| created_at | DateTime | Yes |
| updated_at | DateTime | Yes |

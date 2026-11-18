
# GeoPermit Reports Entity Relationship

## 1. Entity Name
Reports

## 2. Database Table
reports

## 3. Table Attributes

| Field Name | Data Type | Description |
|---|---|---|
| report_id | BIGINT | Primary Key |
| report_type | VARCHAR(100) | Type of generated report |
| generated_by | BIGINT, Nullable | Foreign Key referencing users.user_id |
| generated_at | TIMESTAMP | Date and time the report was generated |
| file_path | VARCHAR | Location of the generated file |
| file_url | VARCHAR | URL of the generated file |
| parameters | JSON | Selected report filters |
| created_at | TIMESTAMP | Record creation date |
| updated_at | TIMESTAMP | Last update date |

## 4. Primary Key

- report_id

## 5. Foreign Key

- generated_by references users.user_id
- The foreign key is nullable.
- If the related user is deleted, generated_by becomes NULL.

## 6. Entity Relationship

One User can generate many Reports.

One Report belongs to one User.

Relationship:
- Users (1) → Reports (Many)
- Reports.generated_by → Users.user_id

## 7. ERD Diagram

```text
+----------------------+
|        USERS         |
+----------------------+
| PK user_id           |
| first_name           |
| last_name            |
+----------------------+
           |
           | 1
           |
           | M
+----------------------+
|       REPORTS        |
+----------------------+
| PK report_id         |
| report_type          |
| FK generated_by      |
| generated_at         |
| file_path            |
| file_url             |
| parameters           |
| created_at            |
| updated_at            |
+----------------------+
```

## 8. Purpose

The Reports Entity stores report generation records, user information, report types, generation dates, and selected filter parameters in the GeoPermit System.

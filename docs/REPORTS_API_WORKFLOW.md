
# GeoPermit Reports API Workflow

## 1. Overview

The Reports API allows authorized GeoPermit users to preview, generate, view, and download reports.

## 2. Report Generation Process

### Step 1: Select Report Type
The user selects one of the available report types:

- Permit Compliance Summary
- Hazard Exposure Report
- Building Inventory Summary
- Inspection Findings Log

### Step 2: Apply Filters
The user may select:
- Barangay
- Date From
- Date To

### Step 3: Preview Report
The system retrieves report data based on the selected report type and filters.

Endpoint:
GET /api/reports/preview

### Step 4: Generate Report
The system creates a report record and saves the report type, user ID, generation date, and selected parameters.

Endpoint:
POST /api/reports

### Step 5: View Report History
The system displays previously generated report records.

Endpoint:
GET /api/reports

### Step 6: Download Report
The system rebuilds the report using its saved parameters and generates an Excel file.

Endpoint:
GET /api/reports/{id}/download

## 3. Workflow Diagram

```text
+-------------------+
| Select Report Type|
+-------------------+
          |
          v
+-------------------+
| Apply Report      |
| Filters           |
+-------------------+
          |
          v
+-------------------+
| Preview Report    |
+-------------------+
          |
          v
+-------------------+
| Generate Report   |
+-------------------+
          |
          v
+-------------------+
| Save Report Record|
+-------------------+
          |
          v
+-------------------+
| View Report History|
+-------------------+
          |
          v
+-------------------+
| Download Excel    |
| Report            |
+-------------------+
```

## 4. Output

The Reports module provides:
- Report preview
- Generated report history
- Excel XLSX downloads
- Report generation details

## 5. Authentication

All Reports API endpoints are protected by Laravel Sanctum authentication.

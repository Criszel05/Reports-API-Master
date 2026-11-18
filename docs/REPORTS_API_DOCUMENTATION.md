
# GeoPermit Reports API Documentation

## 1. Overview

The Reports API manages report preview, generation, history, and Excel file downloads in the GeoPermit System.

## 2. Authentication

All endpoints require Laravel Sanctum authentication.

Header:
Authorization: Bearer {personal_access_token}

Accept: application/json

## 3. Available Report Types

| Report Type | Description |
|---|---|
| permit_compliance | Permit Compliance Summary |
| hazard_exposure | Hazard Exposure Report |
| inventory_summary | Building Inventory Summary |
| inspection_findings | Inspection Findings Log |

## 4. API Endpoints

### 4.1 Preview Report

- Method: GET
- Endpoint: /api/reports/preview
- Description: Displays a preview of the selected report. Returns up to 20 table records.

Query Parameters:
- report_type
- barangay_id
- date_from
- date_to

### 4.2 View Generated Reports

- Method: GET
- Endpoint: /api/reports
- Description: Retrieves generated report history, including report details and generator information.

### 4.3 Generate Report

- Method: POST
- Endpoint: /api/reports
- Description: Creates a report record and saves its selected filters.

Request Body:

{
  "report_type": "permit_compliance",
  "barangay_id": 1,
  "date_from": "2026-01-01",
  "date_to": "2026-12-31"
}

### 4.4 Download Report

- Method: GET
- Endpoint: /api/reports/{id}/download
- Description: Downloads the generated report as an Excel (.xlsx) file.

## 5. Report Filters

- Barangay
- Date From
- Date To

## 6. Response Format

Preview Response:

{
  "title": "Permit Compliance Summary",
  "chart_type": "pie",
  "chart_data": [],
  "table_data": []
}

Generate Response:

{
  "report_id": 1,
  "report_type": "permit_compliance",
  "report_title": "Permit Compliance Summary",
  "generated_at": "2026-11-19T00:00:00",
  "file_url": null
}

## 7. Export Format

Generated reports can be downloaded in Microsoft Excel XLSX format.

## 8. Database Table

Table Name: reports

Main Fields:
- report_id
- report_type
- generated_by
- generated_at
- file_path
- file_url
- parameters
- created_at
- updated_at

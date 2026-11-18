
# GeoPermit Reports API Testing Guide

## 1. Testing Requirements

- GeoPermit Laravel Backend
- Postman
- Valid Personal Access Token
- Active database connection

## 2. Base URL

http://127.0.0.1:8000/api

## 3. Authentication Headers

Accept: application/json

Authorization: Bearer YOUR_PERSONAL_ACCESS_TOKEN

## 4. Test API Endpoints

### Test 1: Preview Report

Method: GET

URL: /reports/preview

Parameters:
- report_type=permit_compliance
- barangay_id=1
- date_from=2026-01-01
- date_to=2026-12-31

Expected Result:
- HTTP 200 OK
- Report title
- Chart data
- Table data (maximum 20 records)

### Test 2: View Reports History

Method: GET

URL: /reports

Expected Result:
- HTTP 200 OK
- List of generated reports
- Report details
- Generator information

### Test 3: Generate Report

Method: POST

URL: /reports

Request Body:

{
  "report_type": "permit_compliance",
  "barangay_id": 1,
  "date_from": "2026-01-01",
  "date_to": "2026-12-31"
}

Expected Result:
- HTTP 201 Created
- Report ID
- Report type
- Generation date

### Test 4: Download Report

Method: GET

URL: /reports/1/download

Expected Result:
- HTTP 200 OK
- Excel XLSX file download

## 5. Supported Report Types

1. permit_compliance
2. hazard_exposure
3. inventory_summary
4. inspection_findings

## 6. Error Handling

- HTTP 401: Unauthorized access
- HTTP 404: Report record not found
- HTTP 422: Invalid request data

## 7. Testing Notes

Use a valid report ID and an authenticated user when testing the API endpoints.

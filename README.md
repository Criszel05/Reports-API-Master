# Reports API Master

## Project Description
This repository contains the Reports Entity and API Master documentation for the GeoPermit System.

## Entity
- Reports

## Report Types
1. Permit Compliance Summary
2. Hazard Exposure Report
3. Building Inventory Summary
4. Inspection Findings Log

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/reports/preview | Preview report |
| GET | /api/reports | View generated reports |
| POST | /api/reports | Generate report |
| GET | /api/reports/{id}/download | Download report |

## Authentication
All endpoints require Laravel Sanctum authentication.

## Database Table
`reports`

## Main Fields
- report_id
- report_type
- generated_by
- generated_at
- file_path
- file_url
- parameters
- created_at
- updated_at

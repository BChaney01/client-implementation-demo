# Data Migration & Field Mapping Guide

Before importing user records into **ShiftFlow Cloud**, client HR/Operations exports must be mapped to the platform's standardized CSV schema (`templates/employee-import-template.csv`).

## Field Mapping Specification

| Target Field Name | Required? | Data Type / Format | Validation Rules & Notes |
| :--- | :--- | :--- | :--- |
| `employee_id` | **Yes** | Alphanumeric (`EMP-XXXX`) | Must be unique across all active and inactive records. |
| `first_name` | **Yes** | Text (Max 50 chars) | Trim leading/trailing spaces. |
| `last_name` | **Yes** | Text (Max 50 chars) | Trim leading/trailing spaces. |
| `work_email` | **Yes** | Email (`user@domain.com`) | Must match verified SSO domain (`@midsouth-demo.com`). |
| `hub_location` | **Yes** | Picklist String | Allowed values: `NASHVILLE_HUB`, `MEMPHIS_HUB`, `KNOXVILLE_HUB`. |
| `system_role` | **Yes** | Picklist String | Allowed values: `ADMIN`, `SUPERVISOR`, `STAFF`. Defaults to `STAFF`. |
| `start_date` | **Yes** | ISO Date (`YYYY-MM-DD`) | Standard `MM/DD/YYYY` formats will trigger a validation warning. |
| `status` | **Yes** | Picklist String | Allowed values: `ACTIVE`, `PENDING`. |

## Common Pre-Import Troubleshooting
* **Duplicate `employee_id` Errors:** Check for rehired staff listed twice in legacy spreadsheets; retain only the active row.
* **Encoding Issues:** Save all files strictly as **CSV UTF-8 (Comma delimited)** to prevent special character corruption.
* **SSO Mismatch:** Confirm `work_email` matches the user's primary Identity Provider (IdP) login attribute.

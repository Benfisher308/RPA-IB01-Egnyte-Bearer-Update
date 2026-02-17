# Egnyte Bearer Update (UiPath)

## Overview
This UiPath RPA automation is designed to get a new Egnyte bearer token and update the corresponding orchestrator asset.  An email notification will be sent upon completion or if any exception occurs.

## High-Level Description
The automation makes an API call to authenticate in Egyte.  The bearer token that is returned is then used to update the corresponding orchestrator asset.

## Key Capabilities
- Get new bearer token from Egynte
- Update orchestrator asset
- Email notification to business users

## Technology Stack
- UiPath Studio / UiPath Orchestrator
- SMTP / Outlook (email notifications)

## Execution
- **Trigger Type:**  Scheduled (via Orchestrator)
- **Runtime Environment:** Unttended robot
- **Error Handling:** Configured with retry logic, logging, and exception notifications

## Logging & Reporting
- Execution logs are captured in UiPath Orchestrator


## Maintenance Notes
- Credential updates are managed through Orchestrator Assets

---

**Owner:** RPA Team  
**Last Updated:** 2-17-2026
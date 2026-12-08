# Go-Live & Admin Handover SOP

Welcome to **ShiftFlow Cloud**! This guide serves as the operational handover reference for **MidSouth Logistics Group** System Administrators following production launch.

## 1. Day-1 Readiness Verification
1. **Admin Access Check:** Confirm at least two designated Client Admins can sign in via SSO and view the **Admin Settings** panel.
2. **Roster Count Audit:** Compare total `ACTIVE` users in ShiftFlow Cloud against the final approved HR headcount report.
3. **Notification Test:** Trigger a test schedule update to verify email and push delivery.

## 2. Routine Admin Tasks
* **Adding New Hires:** Provision the user in your Identity Provider (Okta/Azure AD) first, then upload via CSV or create manually under **Users > Add Member**.
* **Deactivating Departed Staff:** Change user status from `ACTIVE` to `INACTIVE` immediately to revoke mobile access while preserving historical shift logs.

## 3. Post-Launch Support & Escalation Matrix

| Severity Level | Issue Example | Primary Contact | Target Response |
| :--- | :--- | :--- | :--- |
| **Sev 1 (Critical)** | System-wide SSO outage or inability to publish schedules | Emergency Technical Support Line | Within 1 hour |
| **Sev 2 (High)** | Single hub sync delay or supervisor permission error | Implementation / Support Portal Ticket | Within 4 business hours |
| **Sev 3 (Standard)** | New report request, cosmetic label tweak, or admin Q&A | Knowledge Base / Standard Ticket | Within 1 business day |

# Client Implementation & Rollout Checklist
**Client:** MidSouth Logistics Group | **Platform:** ShiftFlow Cloud | **Target Go-Live:** Week 4

---

## Phase 1: Kickoff & Discovery (Week 1)
- [x] Conduct technical kickoff call with Client IT Lead and Operations Manager.
- [x] Confirm organizational structure (3 regional hubs, 120 active users).
- [x] Collect brand assets and configure custom subdomain (`https://shiftflow-demo.com`).
- [x] Document role-based access control (RBAC) matrix (Admin, Supervisor, Standard User).

## Phase 2: System Configuration & Data Prep (Week 2)
- [x] Configure Single Sign-On (SSO) SAML metadata with Client IT.
- [x] Deliver `employee-import-template.csv` to client data owner.
- [ ] Validate test CSV batch (25 sample users) in Staging environment.
- [ ] Configure automated shift-reminder notifications and time-zone rules (`America/Chicago`).

## Phase 3: User Acceptance Testing & Training (Week 3)
- [ ] Execute UAT test scripts with 5 pilot supervisors (login, schedule creation, mobile check-in).
- [ ] Log and resolve any configuration discrepancies prior to freeze window.
- [ ] Deliver 45-minute live training session for Client System Administrators.
- [ ] Obtain formal UAT Sign-Off from Client Project Sponsor.

## Phase 4: Production Cutover & Go-Live (Week 4)
- [ ] Run final full-roster CSV import into Production environment.
- [ ] Verify SSO authentication across desktop and mobile devices.
- [ ] Transition client to Hypercare support channel for first 14 days post-launch.
- [ ] Complete Admin Handover (`docs/03-golive-handover-sop.md`).

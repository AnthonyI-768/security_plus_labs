Request: Install nginx web server on ubuntu VM

Purpose: Needed for HTTPS/PKI lab in Week 2

Scope: Ubuntu VM only

Impact analysis: Opens port 80; no other systems affected

Risk: Low. Could conflict with other services on port 80

Test Plan: Load the default page from Kali

Backout plan: Restore snapshot "before-nginx"

Maintenance window: Sat 2pm-3pm

Approval: Myself (the lab owner)

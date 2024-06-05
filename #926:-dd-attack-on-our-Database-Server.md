# Incident Report

**Author(s):**
Dali Hoffman

**Event Summary:**
A critical performance issue was detected on the database server due to high CPU usage caused by an intermittent `dd` process. Further investigation revealed a script continuously creating files in the `/root` directory.

---

**Date Discovered:**
2024-06-05, 11:00 AM

**Date Resolved:**
2024-06-05, 1:00 PM

---

**Trigger/Root Cause(s):**
An unauthorized or misconfigured script run by the root user was continuously creating files in the `/root` directory, leading to high CPU usage and server performance degradation.

---

**Impact:**
The incident caused the database server to run very slowly, affecting the performance and availability of database services. This could potentially impact any applications or users relying on the database.

---

**Detection:**
The issue was detected through a Nagios server notification indicating that the `check_load` was in a critical state. This alert was noticed by Dali Hoffman at 11:00 AM on 2024-06-05.

---

**Resolution Steps:**
1. **Initial Detection:**
   - At 11:00 AM, Dali Hoffman noticed the Nagios server notification indicating a critical load state on the database server.
   
2. **Investigation:**
   - Logged into the VM and identified an intermittent `dd` process using a high amount of CPU.
   - Determined that a root user script was continuously creating files in the `/root` directory.
   
3. **Mitigation:**
   - System Admins located and deleted the files being created in the `/root` directory.
   
4. **Permanent Resolution:**
   - After further investigation, identified the specific script being run by the root user.
   - The script was located and destroyed by 1:00 PM, stopping the file creation and resolving the high CPU usage issue.

---

**Correspondence with Affected Parties:**

Correspondence was not conducted as both of our System Administrators were attending to critical reports with the Networking team

---



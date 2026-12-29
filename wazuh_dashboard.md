# home-soc-lab-from-zero
From zero to SOC: A practical, step-by-step guide to deploying a home SIEM lab and building security dashboards with Wazuh.

# Step-by-Step Guide on Building Custom Wazuh Dashboards

Welcome to the dashboard building guide for my Home SOC Lab! In this walkthrough, we will transform raw security logs from our **Windows 11** and **Ubuntu** virtual machines into visual, easy-to-read security dashboards inside **Wazuh SIEM**.

## Lab Environment Overview
* **Hypervisor:** VMware Workstation / Player
* **SIEM Solution:** Wazuh Manager & Dashboard
* **Monitored Endpoints:** Windows 11 & Ubuntu Server/Desktop

---

## General Steps: How to Create a Dashboard in Wazuh
Before building each specific visual, follow these baseline steps inside the Wazuh web interface:

1. Log in to your **Wazuh Dashboard** in your browser using the password giving after installing the app.
2. Click the **upper-left menu icon** (hamburger menu), scroll down to **OpenSearch Dashboards**, and select **Visualize**.
3. Click **Create visualization** and select the visualization given in each step.
4. Select the `wazuh-archives-*` index pattern as your data source.
5. Apply the specific filter/query for the dashboard you are building (listed below), click **Update**, and then click **Save**.
6. Navigate to **Dashboards** > **Create new dashboard**, click **Add**, and select your saved visualizations.

---

## Dashboard 1: Windows 11 Failed Logon Attempts
**Goal:** Detect brute-force attacks, password spraying, or unauthorized login attempts on the Windows 11 endpoint + The dashboard gives you more visibility to detect password attacks faster before the impact happens. 

### Key Event ID Monitored
* **`4625`**: An account failed to log on for windows.

### Step-by-Step Setup
1. In the **Visualize** menu, create a new **Metric** (to show total failed attempts) and a **Data Table** (to show the targeted usernames and source IPs).
2. In the top search bar, enter the following KQL filter:
   ```text
   data.win.system.eventID: "4625"
   ```
3. *(Optional)* Split the Data Table rows by `data.win.eventdata.targetUserName` and `data.win.eventdata.ipAddress` to see which accounts are being targeted.
4. Save the visualizations and add them to your **Windows Failed Logons** dashboard.

<img width="1512" height="982" alt="Screenshot 2026-11-08 at 6 44 03 PM" src="https://github.com/user-attachments/assets/9d6cb186-d1f7-474e-9686-563fe79fded0" />

---

## Dashboard 2: Suspicious Windows Security Events (Account & Group Auditing)
**Goal:** Monitor high-risk user account and privilege changes that attackers commonly use to maintain persistence on a compromised Windows machine.

### Key Windows Security Event IDs Monitored

| Event ID | Description | Security Significance |
| :--- | :--- | :--- |
| **4720** | A user account was created | Detects unauthorized backdoor accounts |
| **4722** | A user account was enabled | Detects activation of dormant accounts |
| **4723** | Attempt made to change an account's password | Tracks user-initiated password changes |
| **4724** | Attempt made to reset an account's password | Detects admin-level password resets |
| **4725** | A user account was disabled | Tracks account lockouts or sabotage |
| **4726** | A user account was deleted | Detects attackers covering their tracks |
| **4732** | Member added to a security-enabled local group | Critical if added to **Administrators** |
| **4733** | Member removed from a security-enabled local group | Tracks privilege modifications |

### Step-by-Step Setup
1. Create a new **Vertical Bar** chart or **Data Table** under **Visualize**.
2. Paste the following query into the search bar to filter for all eight Event IDs at once:
   ```text
   data.win.system.eventID: ("4720" OR "4722" OR "4723" OR "4724" OR "4725" OR "4726" OR "4732" OR "4733")
   ```
3. Group the data by `data.win.system.eventID` and `data.win.eventdata.targetUserName` to clearly see what action occurred and which account was affected.
4. Save and add the visual to your **Windows Account Auditing** dashboard.

<img width="1512" height="982" alt="Screenshot 2026-12-24 at 3 03 19 PM" src="https://github.com/user-attachments/assets/4709f7d9-d714-4232-af93-e5e9c365ca68" />

---

## Dashboard 3: Ubuntu Failed SSH Login Attempts
**Goal:** Detect unauthorized remote access attempts and SSH brute-force attacks targeting the Ubuntu machine.

### Step-by-Step Setup
1. Create a new **Pie Chart** or **Data Table** in the **Visualize** menu.
2. Filter specifically for your Ubuntu agent and SSH authentication failure rules using the search bar:
   ```text
   agent.name: "ubuntu" AND rule.groups: "sshd" AND rule.groups: "authentication_failed"
   ```
   *(Note: Replace `"ubuntu"` with the exact name of your Ubuntu agent in Wazuh).*
3. Split the chart by `data.srcip` (Source IP) and `data.dstuser` (Target Username) to identify where the login attempts are coming from.
4. Save and add the visualization to your **Ubuntu SSH Monitoring** dashboard.

<img width="1512" height="982" alt="Screenshot 2026-12-24 at 3 17 49 PM" src="https://github.com/user-attachments/assets/e947936a-476a-4f1f-80a6-e5061afb7512" />


---

## Summary & Next Steps
With these three dashboards active, a SOC analyst can immediately spot brute-force attempts across both Windows and Linux endpoints as well as unauthorized privilege escalation on Windows 11.

🛡️ Creation of a Mini SOC and Honeynet

A cybersecurity project using Microsoft Sentinel workbooks to monitor simulated threat activity in a cloud-based Cyber Range environment.

📚 Table of Contents
Project Overview
Included Workbooks
1. Entra ID – Successful Logins
2. Entra ID – Failed Logins
3. Azure Resource Creation
4. VM Authentication Failures
5. Malicious Traffic Entering the Network
How to Use These Workbooks
Folder Structure
About the Project
Author
License
##📘 Project Overview

This project was developed as part of a cybersecurity lab focused on creating a Mini Security Operations Center (SOC) and honeynet simulation using Microsoft Sentinel. It aims to support both learning and real-time detection of simulated threats in a cloud-based environment.

By using interactive workbooks and log analytics, this project helps learners and professionals:

Gain practical experience with Microsoft Sentinel and Azure Log Analytics

Detect and analyze simulated cybersecurity events

Visualize key activity patterns such as:

Successful and failed login attempts

Unauthorized resource creation

Malicious traffic entering the network

Understand cloud security monitoring in a visual and hands-on way

The workbooks are designed to simulate real-world SOC workflows, making this project ideal for training, portfolio building, or security research.

📊 Included Workbooks
1. Entra ID – Successful Logins
What it shows:
Displays successful user login activity across regions.

Why it's useful:
Helps identify normal vs suspicious login patterns based on user and location.

Data Source:
SigninLogs

Screenshot:

Screenshot 2025-10-09 193800
2. Entra ID – Failed Logins
What it shows:
Highlights failed login attempts by real users (not service accounts).

Why it's useful:
Can help detect brute-force attacks, credential stuffing, or insider threat attempts.

Data Source:
SigninLogs

Screenshot:

Screenshot 2025-10-09 194547
3. Azure Resource Creation
What it shows:
Displays who created cloud resources, from where, and how often.

Why it's useful:
Tracks unauthorized or unexpected resource provisioning, which could be signs of lateral movement or misconfigurations.

Data Source:
AzureActivity

Screenshot:

Screenshot 2025-10-09 200939
4. VM Authentication Failures
What it shows:
Shows failed login attempts to virtual machines (Windows/Linux).

Why it's useful:
Brute-force attacks on VMs are common in both internal and external threat scenarios.

Data Source:
DeviceLogonEvents

Screenshot:

Screenshot 2025-10-09 194744
5. Malicious Traffic Entering the Network
What it shows:
Maps known malicious inbound traffic (based on NSG flow data) to their origin.

Why it's useful:
Detects real-time malicious connection attempts, possibly probing your environment.

Data Source:
AzureNetworkAnalytics_CL

Screenshot:

Screenshot 2025-10-09 201142
🚀 How to Use These Workbooks
Open Microsoft Sentinel in the Azure Portal.
Navigate to Workbooks → click + New.
Click the "Advanced Editor (</>)" button.
Copy and paste the contents of any JSON file from this repo (Workbooks/ folder).
Click Apply and then Save As to save it to your workspace.
✅ Note: Some workbooks require:

The geoip watchlist (for mapping IP addresses to locations)
Log sources like SigninLogs, DeviceLogonEvents, AzureActivity, and AzureNetworkAnalytics_CL
📁 Folder Structure
sentinel-mini-soc/
├── Workbooks/                  # JSON files for each workbook
│   ├── entra-auth-success.json
│   ├── entra-auth-failures.json
│   ├── azure-resource-creation.json
│   ├── vm-auth-failures.json
│   └── malicious-traffic.json
│
├── Images/                     # Screenshots used in the README
│   ├── entra-auth-success-light.png
│   ├── entra-auth-failures-light.png
│   └── ... (other screenshots)
│
└── README.md                   # This file

✅ Final Thoughts

This mini-SOC project demonstrates how Microsoft Sentinel can be used to simulate real-world cyber threat detection and response in a cloud environment. With custom workbooks, mapped visualizations, and real telemetry data, it provides a strong foundation for learning, training, or showcasing cloud security skills.

Whether you're a student, cybersecurity enthusiast, or cloud professional, this project can serve as a valuable tool in understanding modern SOC workflows and threat detection strategies.

👩‍💻 Author

Habiba Sultana
GitHub: hsultana97
Email: hsultana97@yahoo.com

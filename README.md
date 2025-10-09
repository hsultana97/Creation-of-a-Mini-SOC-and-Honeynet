🛡️ Creation of a Mini SOC and Honeynet

A cybersecurity project using Microsoft Sentinel workbooks to monitor simulated threat activity in a cloud-based Cyber Range environment.

📚 Table of Contents

📘 Project Overview

📊 Included Workbooks

Entra ID – Successful Logins

Entra ID – Failed Logins

Azure Resource Creation

VM Authentication Failures

Malicious Traffic Entering the Network

🚀 How to Use These Workbooks

📁 Folder Structure

✅ Final Thoughts

👩‍💻 Author

📝 License

📘 Project Overview

This project was developed as part of a cybersecurity lab focused on building a Mini Security Operations Center (SOC) and honeynet simulation using Microsoft Sentinel. It supports both hands-on learning and real-time detection of simulated threats in a secure, cloud-based environment.

By leveraging custom-built Sentinel workbooks and Azure Log Analytics, this project enables learners and professionals to:

Gain real-world experience with Microsoft Sentinel and KQL (Kusto Query Language)

Detect and analyze common cybersecurity events

Visualize important activity patterns such as:

Successful and failed logins

Unauthorized resource creation

Malicious traffic attempting to access the network

The goal is to simulate real-world SOC workflows in a safe learning space, making this project ideal for training, portfolio building, or cybersecurity research.

📊 Included Workbooks
1. Entra ID – Successful Logins

What it shows:
Displays successful user login activity by region, user identity, and login count.

Why it’s useful:
Helps verify expected login patterns and detect unusual or suspicious access attempts.

Data Source:
SigninLogs

Screenshot:


2. Entra ID – Failed Logins

What it shows:
Highlights failed login attempts by real users (excluding service accounts).

Why it’s useful:
Useful for identifying brute-force attacks, password spray attempts, or potential insider threats.

Data Source:
SigninLogs

Screenshot:


3. Azure Resource Creation

What it shows:
Displays Azure resource creation activities by user, IP address, and location.

Why it’s useful:
Can help detect unauthorized or unexpected provisioning of resources—often an indicator of lateral movement or misconfigurations.

Data Source:
AzureActivity

Screenshot:


4. VM Authentication Failures

What it shows:
Tracks failed login attempts to virtual machines.

Why it’s useful:
VMs are often targeted by attackers. This workbook helps spot brute-force or unauthorized login attempts.

Data Source:
DeviceLogonEvents

Screenshot:


5. Malicious Traffic Entering the Network

What it shows:
Visualizes inbound network traffic flagged as malicious based on flow logs.

Why it’s useful:
Allows quick detection of where malicious activity originates from and which assets are being targeted.

Data Source:
AzureNetworkAnalytics_CL

Screenshot:


🚀 How to Use These Workbooks

Open Microsoft Sentinel in the Azure Portal
.

Navigate to Workbooks → Click + New.

Click on “Advanced Editor (</>)”.

Copy and paste the contents of any JSON file from the Workbooks/ folder.

Click Apply, then Save As to save it to your Sentinel workspace.

⚠️ Note: Some workbooks require:

A pre-configured geoip watchlist for IP-to-location mapping

Log sources enabled: SigninLogs, DeviceLogonEvents, AzureActivity, and AzureNetworkAnalytics_CL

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
│   ├── azure-resource-creation.png
│   ├── vm-auth-failures.png
│   └── malicious-traffic.png
│
└── README.md                   # This file

✅ Final Thoughts

This Mini SOC project demonstrates how Microsoft Sentinel can be effectively used to simulate real-world security operations. By visualizing key activity data through interactive workbooks, it offers a powerful way to learn threat detection, log analysis, and incident monitoring in cloud environments.

Whether you're a student, cybersecurity enthusiast, or cloud security professional, this project can be a valuable resource for learning modern SOC workflows and strengthening your defensive skills.

👩‍💻 Author

Habiba Sultana
GitHub: @hsultana97
Email: hsultana97@yahoo.com

📝 License

This project is open-source and available for use under the MIT License
.
Feel free to fork, modify, and build upon it for your learning or professional development.





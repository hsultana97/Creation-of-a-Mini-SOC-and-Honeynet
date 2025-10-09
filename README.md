# 🛡️ Creation of a Mini SOC and Honeynet  
_A cybersecurity project using Microsoft Sentinel workbooks to monitor simulated threat activity in a cloud-based Cyber Range environment._

---
## 📚 Table of Contents

- [Project Overview](#project-overview)
- [Included Workbooks](#included-workbooks)
  - [1. Entra ID – Successful Logins](#1-entra-id--successful-logins)
  - [2. Entra ID – Failed Logins](#2-entra-id--failed-logins)
  - [3. Azure Resource Creation](#3-azure-resource-creation)
  - [4. VM Authentication Failures](#4-vm-authentication-failures)
  - [5. Malicious Traffic Entering the Network](#5-malicious-traffic-entering-the-network)
- [How to Use These Workbooks](#how-to-use-these-workbooks)
- [Folder Structure](#folder-structure)
- [About the Project](#about-the-project)
- [Author](#author)
- [License](#license)

---

## 📘 Project Overview

This project was developed as part of a cybersecurity lab focused on creating a **Mini Security Operations Center (SOC)** and **honeynet simulation** using **Microsoft Sentinel**. It aims to support both **learning** and **real-time detection** of simulated threats in a cloud-based environment.

By using interactive **workbooks** and **Azure Log Analytics**, this project helps learners and professionals:

- Gain practical experience with **Microsoft Sentinel** and **Azure Log Analytics**
- Detect and analyze simulated cybersecurity events
- Visualize key activity patterns such as:
  - ✅ Successful and failed login attempts  
  - 🚨 Unauthorized resource creation  
  - 🌐 Malicious traffic entering the network
- Understand cloud security monitoring in a **visual and hands-on way**

The workbooks are designed to simulate real-world SOC workflows, making this project ideal for **training**, **portfolio building**, or **security research**.

---

## 📊 Included Workbooks

### 1. Entra ID – Successful Logins

**What it shows:**  
Displays successful user login activity across regions.

**Why it's useful:**  
Helps identify normal vs suspicious login patterns based on user and location.

**Data Source:**  
`SigninLogs`

**Screenshot:**  

<img width="1920" height="1008" alt="Screenshot 2025-10-09 193800" src="https://github.com/user-attachments/assets/7ff86039-461e-4e00-bedf-1cb812053b7e" />

---

### 2. Entra ID – Failed Logins

**What it shows:**  
Highlights failed login attempts by real users (not service accounts).

**Why it's useful:**  
Can help detect brute-force attacks, credential stuffing, or insider threat attempts.

**Data Source:**  
`SigninLogs`

**Screenshot:**  

<img width="1910" height="803" alt="Screenshot 2025-10-09 194352" src="https://github.com/user-attachments/assets/e831154b-92b0-4e2d-83d0-ee1adf49341c" />


---

### 3. Azure Resource Creation

**What it shows:**  
Displays who created cloud resources, from where, and how often.

**Why it's useful:**  
Tracks unauthorized or unexpected resource provisioning, which could be signs of lateral movement or misconfigurations.

**Data Source:**  
`AzureActivity`

**Screenshot:**  

<img width="1905" height="802" alt="Screenshot 2025-10-09 200939" src="https://github.com/user-attachments/assets/e00c111a-35be-4274-b85d-97240312a8c6" />

---

### 4. VM Authentication Failures

**What it shows:**  
Shows failed login attempts to virtual machines (Windows/Linux).

**Why it's useful:**  
Brute-force attacks on VMs are common in both internal and external threat scenarios.

**Data Source:**  
`DeviceLogonEvents`

**Screenshot:**  

<img width="1896" height="821" alt="Screenshot 2025-10-09 194744" src="https://github.com/user-attachments/assets/7129e5f7-aff7-4281-8d48-1c3f7e9f7d48" />


---

### 5. Malicious Traffic Entering the Network

**What it shows:**  
Maps known malicious inbound traffic (based on NSG flow data) to their origin.

**Why it's useful:**  
Detects real-time malicious connection attempts, possibly probing your environment.

**Data Source:**  
`AzureNetworkAnalytics_CL`

**Screenshot:**  

<img width="1913" height="813" alt="Screenshot 2025-10-09 201142" src="https://github.com/user-attachments/assets/ec9acea7-c946-4288-b242-25fa074159d8" />


---

## 🚀 How to Use These Workbooks

1. Open Microsoft Sentinel in the Azure Portal.
2. Navigate to **Workbooks** → click **+ New**.
3. Click the **"Advanced Editor (</>)"** button.
4. Copy and paste the contents of any JSON file from this repo (`Workbooks/` folder).
5. Click **Apply** and then **Save As** to save it to your workspace.

> ✅ **Note:** Some workbooks require:
> - The **geoip watchlist** (for mapping IP addresses to locations)
> - Log sources like `SigninLogs`, `DeviceLogonEvents`, `AzureActivity`, and `AzureNetworkAnalytics_CL`

---

## 📁 Folder Structure

```plaintext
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

## ✅ Final Thoughts

This **Mini-SOC project** demonstrates how **Microsoft Sentinel** can be used to simulate real-world cyber threat detection and response in a cloud environment. With custom **workbooks**, mapped **visualizations**, and real **telemetry data**, it provides a strong foundation for:

- Learning and hands-on exploration
- Cybersecurity training and labs
- Showcasing cloud security skills in portfolios

Whether you're a **student**, **cybersecurity enthusiast**, or **cloud professional**, this project can serve as a valuable tool for understanding modern SOC workflows and **threat detection strategies**.

---
## 👩‍💻 Author

**Habiba Sultana**  
🌐 GitHub: [hsultana97](https://github.com/hsultana97)  
✉️ Email: hsultana97@yahoo.com

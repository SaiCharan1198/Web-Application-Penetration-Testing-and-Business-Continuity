# Web Application Penetration Testing (DVWA) & Enterprise Business Continuity Plan (BCP/DR)

[![Security](https://img.shields.io/badge/Domain-Offensive%20Security%20%2F%20Penetration%20Testing-red)](https://owasp.org/)
[![Tools](https://img.shields.io/badge/Tooling-Burp%20Suite%20%7C%20Nmap%20%7C%20Gobuster-black)](https://portswigger.net/burp)
[![Target](https://img.shields.io/badge/Target-Damn%20Vulnerable%20Web%20Application-orange)](https://github.com/digininja/DVWA)
[![Compliance](https://img.shields.io/badge/Standard-ISO%2022301%20Business%20Continuity-blue)](https://www.iso.org/standard/75106.html)

A two-part applied cybersecurity engineering deliverable demonstrating end-to-end **Offensive Security & Web Application Penetration Testing** on the Damn Vulnerable Web Application (DVWA v1.0.7), coupled with an enterprise **Business Continuity Management (BCM) and Disaster Recovery (DR) Plan** engineered for **Dublin City Hospital** in accordance with ISO 22301 standards.

---

## 📌 Executive Summary & Operational Scope

| Cybersecurity Discipline | Tools & Methodologies | Technical Scope & Deliverables |
| :--- | :--- | :--- |
| **Reconnaissance & Enumeration** | Nmap, Gobuster, Nikto | Port scanning, service fingerprinting, and hidden directory discovery (`/phpmyadmin/`, `/config/`) |
| **Exploitation & Ethical Hacking** | Burp Suite Proxy, CrackStation, SQLi Payloads | Exploitation of Cross-Site Request Forgery (CSRF), SQL injection, insecure file uploads, and MD5 cracking |
| **Business Impact Analysis (BIA)** | Maximum Tolerable Downtime (MTD), RTO, RPO | Quantitative assessment of clinical EHR systems, life-support telemetry, and pharmacy databases |
| **Disaster Recovery Planning** | Hot-site replication, automated failover, incident response | Comprehensive hospital emergency operational protocols adhering to ISO 22301 |

---

## 🏗️ Penetration Testing & Business Continuity Lifecycle

```mermaid
flowchart TD
    subgraph PentestPhase["Phase 1: Offensive Web Penetration Testing (DVWA)"]
        A["Target Host Discovery"] --> B["Nmap Port Scanning & Service Fingerprinting"]
        B --> C["Gobuster Web Directory Enumeration (/phpmyadmin)"]
        C --> D["Burp Suite HTTP Traffic Interception & Parameter Tampering"]
        D --> E["Vulnerability Exploitation: CSRF, Insecure File Upload, SQLi"]
        E --> F["Credential Harvesting & MD5 Hash Recovery (CrackStation)"]
    end

    subgraph BCPPhase["Phase 2: Enterprise Business Continuity Management (ISO 22301)"]
        G["Critical Threat / System Disaster Incident"] --> H["Emergency Incident Command Team Mobilization"]
        H --> I["Business Impact Analysis: Critical Healthcare EHR Systems"]
        I --> J["Recovery Time Objective: RTO < 2 Hours"]
        I --> K["Recovery Point Objective: RPO < 15 Minutes"]
        J & K --> L["Automated Cloud / Secondary Hot-Site Data Center Failover"]
    end

    F --> M["Consolidated Technical Security Audit"]
    L --> N["Hospital Resiliency & Patient Care Continuity"]
```

---

## ⚙️ Core Technical Modules

### 1. Web Application Penetration Testing (`01-dvwa-penetration-testing/`)
* **Network & Service Reconnaissance:** Active TCP SYN scans via Nmap identifying open web server listeners and backend database services.
* **Directory Brute-Forcing:** High-velocity directory enumeration utilizing Gobuster to expose unlinked administrative portals.
* **Proxy Interception & Request Tampering:** Using Burp Suite to bypass client-side validation controls, intercept session tokens, and forge malicious state-changing requests (CSRF).
* **Hash Cracking:** Extraction of database password hashes from compromised tables and automated reverse-lookup dictionary attacks.

### 2. Healthcare Business Continuity & Disaster Recovery Plan (`02-business-continuity-disaster-recovery/`)
* **Clinical EHR & Telemetry Protection:** Established stringent Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO) for patient life-safety platforms.
* **Redundancy & Failover:** Resilient high-availability failover architectures preventing single-point infrastructure collapse during cyber incidents or power failures.

---

## 📂 Repository File Structure

```text
├── README.md                                                                # Master technical documentation
├── .gitignore                                                               # Excludes temporary and OS cache artifacts
├── 01-dvwa-penetration-testing/                                             # Offensive web penetration testing deliverables
│   ├── 01_DVWA_Web_Application_Penetration_Testing_Report.pdf              # Comprehensive 2.0 MB technical pentest report
│   ├── 02_DVWA_Penetration_Testing_Presentation.pdf                         # Executive walkthrough presentation (PDF)
│   └── 02_DVWA_Penetration_Testing_Presentation.pptx                        # Raw editable PowerPoint slide deck
└── 02-business-continuity-disaster-recovery/                                # Enterprise disaster recovery deliverables
    └── Dublin_City_Hospital_Business_Continuity_and_Disaster_Recovery_Plan.pdf # Comprehensive healthcare BCP/DR plan (PDF)
```

---

## 📑 Technical Deliverables & Major Reports (All Viewable in Browser)

* 📄 **[01. DVWA Web Penetration Testing Report (PDF)](./01-dvwa-penetration-testing/01_DVWA_Web_Application_Penetration_Testing_Report.pdf):** Full 2.0 MB technical report detailing attack methodologies, proof-of-concept exploits, and vulnerability mitigation steps.
* 📊 **[02. DVWA Penetration Testing Presentation Deck (PDF)](./01-dvwa-penetration-testing/02_DVWA_Penetration_Testing_Presentation.pdf):** Clean slide deck outlining team roles, scanning tools, and exploitation workflows.
* 📄 **[03. Dublin City Hospital Business Continuity Plan (PDF)](./02-business-continuity-disaster-recovery/Dublin_City_Hospital_Business_Continuity_and_Disaster_Recovery_Plan.pdf):** Complete hospital continuity plan defining RTO/RPO metrics, emergency command structures, and crisis management runbooks.

---

## 👥 Engineering Team & Authorship

* **Sai Charan** — Lead Penetration Tester & Security Analyst *(Student ID: 20041614)*
* **Heena**
* **Rohith**
* **Varsha**

*MSc in Cyber Security · Penetration Testing & Business Continuity Management (B9CY105)*  
* [GitHub Profile](https://github.com/SaiCharan1198)

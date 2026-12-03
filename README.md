# 🏥 HEALTHX 2.0
### AI-Powered Healthcare Cybersecurity & Threat Intelligence Platform

**Detect. Understand. Analyze. Defend. Validate.**

HEALTHX 2.0 is an AI-powered healthcare cybersecurity platform designed to detect suspicious activities, analyze cyberattack behavior, identify similar attack patterns, and strengthen security defenses in healthcare environments.

The platform combines multiple machine learning algorithms, behavioral analysis, honeypot and deception mechanisms, and real-time security monitoring to provide healthcare security teams with deeper visibility into potential cyber threats.

---

## 🚨 Problem Statement

Healthcare organizations manage sensitive patient information and depend on interconnected digital systems. Cyberattacks such as brute-force attempts, unauthorized data access, privilege escalation, and data exfiltration can threaten patient privacy and healthcare operations.

Traditional alert-based monitoring may not provide enough context to understand attack behavior and identify related security activities.

HEALTHX aims to address this challenge through event-level behavioral analysis, multi-model threat detection, attack investigation, and defense validation.

---

## 🎯 Key Features

### 1. Multi-Model Threat Detection
Uses three complementary machine learning algorithms:

- **XGBoost:** Supervised attack classification.
- **Isolation Forest:** Unsupervised anomaly detection.
- **One-Class SVM:** Normal-behavior boundary-based anomaly detection.

### 2. Event-Aware Feature Engine
Extracts behavioral information from individual security events, including:

- Failed login attempts
- Request rate
- Records accessed
- Unique endpoints
- API calls
- Error rate
- Device changes
- Endpoint enumeration
- Data exports
- Privilege escalation

Converts extracted information into numerical feature vectors for ML processing.

### 3. Honeypot & Deception
Uses controlled decoy resources and deception mechanisms to observe suspicious activity and collect additional attack evidence.

### 4. Attack Reconstruction
Connects relevant security evidence to help security teams understand what happened during a suspicious event.

### 5. Behavioral Similarity Analysis
- Generates 15-dimensional behavioral vectors.
- Applies L2 normalization.
- Uses cosine similarity to compare event behavior.
- Identifies historically similar security events across patients.

### 6. Threat Index & FEC
- **Threat Index:** Provides a summarized threat-oriented score using detection signals.
- **FEC:** Represents security exposure across Identity, Network, Endpoint, Application, Database, and File domains.

### 7. Real-Time Security Monitoring
Uses Server-Sent Events (SSE) to deliver live security updates to the dashboard.

### 8. Patient-Level Security Reports
Provides patient-specific security information and reporting capabilities to support investigation and monitoring.

---

## 🤖 Machine Learning Models

| Algorithm | Purpose | Training Approach |
|---|---|---|
| XGBoost | Attack classification | Labelled attack data |
| Isolation Forest | Anomaly detection | Primarily normal behavioral data |
| One-Class SVM | Anomaly detection | Primarily normal behavioral data |

The three models provide complementary detection signals rather than relying on a single algorithm.

---

## 🛡️ Supported Attack Scenarios

HEALTHX currently supports seven major attack scenarios:

1. **Brute Force:** Repeated attempts to gain unauthorized account access.
2. **Reconnaissance:** Gathering information about system resources and services.
3. **Suspicious Data Access:** Unusual or potentially unauthorized access to patient information.
4. **Data Exfiltration:** Unauthorized transfer of sensitive information outside the system.
5. **Privilege Escalation:** Attempts to obtain higher access permissions.
6. **Endpoint Discovery:** Searching for available APIs and system entry points.
7. **Suspicious Download:** Unusual downloading of files or sensitive information.

---

## ⚙️ System Architecture

```text
             HEALTHCARE ENVIRONMENT
                       |
                       v
              SECURITY EVENTS
                       |
                       v
                  DATABASE
                       |
                       v
                FEATURE ENGINE
                       |
                       v
               FEATURE VECTORS
                       |
          +------------+------------+
          |            |            |
          v            v            v
       XGBoost    Isolation       One-Class
                   Forest           SVM
          |            |            |
          +------------+------------+
                       |
                       v
                THREAT INTELLIGENCE
                       |
              +--------+--------+
              |                 |
              v                 v
          Threat Index         FEC
              |                 |
              +--------+--------+
                       |
                       v
              BEHAVIORAL ANALYSIS
                       |
                       v
              SIMILARITY SEARCH
                       |
                       v
               ATTACK INVESTIGATION
                       |
                       v
              RESPONSE & VALIDATION
                       |
                       v
                  REPORTS
```

---

## 🔄 How HEALTHX Works

1. **Collect:** Gather security events and activity information.
2. **Analyze:** Extract behavioral characteristics using the Feature Engine.
3. **Detect:** Apply three ML models to classify attacks and identify abnormal behavior.
4. **Understand:** Analyze threat scores, security exposure, and attack evidence.
5. **Compare:** Find behaviorally similar historical events using cosine similarity.
6. **Respond:** Support security investigation and appropriate response actions.
7. **Improve:** Validate security improvements against attack evidence.

**Workflow:** Collect → Analyze → Detect → Understand → Compare → Respond → Improve.

---

## 🧰 Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| UI Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| API Server | Uvicorn |
| Database | SQLite |
| Machine Learning | Scikit-learn, XGBoost |
| Data Processing | Pandas, NumPy |
| Anomaly Detection | Isolation Forest, One-Class SVM |
| Similarity Analysis | Behavioral Vectors, Cosine Similarity |
| Real-Time Communication | Server-Sent Events (SSE) |
| Cybersecurity | Honeypot, Deception, Behavioral Analysis |

---

## 🖥️ Main Modules

- **Command Centre:** Centralized security monitoring and threat overview.
- **Patient Portal:** Patient-level security information.
- **Detection Pipeline:** Detailed multi-model detection results.
- **Feature Engine:** Event-level behavioral feature extraction.
- **Honeypot & Deception:** Controlled attack observation.
- **Security Reports:** Patient-specific security reporting.
- **3D Hospital:** Visual representation of the healthcare environment.

---

## 📊 Project Highlights

- Multi-model machine learning detection.
- Event-aware behavioral feature extraction.
- Seven supported attack scenarios.
- 15-dimensional normalized behavioral representations.
- Cosine similarity-based historical attack comparison.
- Threat Index and FEC security analysis.
- Honeypot and deception integration.
- Real-time dashboard updates using SSE.
- Patient-level security monitoring and reporting.

---

## 🚀 Installation & Setup

### Prerequisites

- Python 3.10 or compatible project-supported version.
- Node.js and npm.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/harshitha-b007/hshield2.git

cd hshield2
```

### 2. Backend Setup

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

Install backend dependencies using the project's dependency file:

```bash
pip install -r backend/requirements.txt
```

Start the FastAPI application using the actual backend entry point configured in the repository.

### 3. Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

The frontend development server will display its local URL in the terminal.

*Note: Backend entry-point and dependency-file locations may need adjustment to match the repository's current configuration.*

---

## 🔐 Security & Data Disclaimer

HEALTHX 2.0 is a cybersecurity research and demonstration project.

- Demonstration datasets may contain synthetic patient and security-event information.
- Honeypot and attack scenarios are intended for controlled testing.
- ML predictions are decision-support signals and should not be treated as guaranteed attack confirmations.
- Real-world hospital deployment requires appropriate authentication, authorization, privacy controls, security testing, and clinical-environment validation.

---

## 🔮 Future Enhancements

- Integration with real-world healthcare security infrastructure.
- Expanded and diverse cybersecurity training datasets.
- Continuous ML model evaluation and improvement.
- Integration with existing SIEM platforms.
- Advanced attack correlation and forensic analysis.
- Improved automated security response and defense validation.

---

## 👩‍💻 Project

**Project Name:** HEALTHX 2.0  
**Domain:** Healthcare Cybersecurity | Artificial Intelligence | Machine Learning

**Core Concept:**

HEALTHX goes beyond identifying suspicious activity. It aims to help security teams understand attack behavior, compare related threats, identify security gaps, and improve healthcare cybersecurity defenses.

### Detect → Understand → Learn → Defend → Validate

---

⭐ If you find this project interesting, feel free to explore the repository and its implementation.

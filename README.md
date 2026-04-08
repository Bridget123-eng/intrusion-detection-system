# Real-Time Intrusion Detection System (IDS)

## Overview

This project is a **Machine Learning-based Intrusion Detection System (IDS)** that detects network attacks in real-time using packet sniffing and classification.

It combines:

* Machine Learning (Scikit-learn)
* Real-time packet capture (Scapy)
* Email alert system
* Feature engineering & selection (RFE)

---

## Features

* ✅ Detects multiple attack types (DoS, Probe, R2L, U2R)
* ✅ Real-time network monitoring using Scapy
* ✅ Email alerts for detected intrusions
* ✅ Logging system for attack tracking
* ✅ Feature selection using ANOVA & RFE
* ✅ Scalable and modular architecture

---

## Tech Stack

* Python
* Scikit-learn
* Pandas, NumPy
* Scapy
* SMTP (Email alerts)

---

## Project Structure

intrusion-detection-system/
│
├── data/              # Dataset (optional to upload)
│   ├── KDDTrain+_2.csv
│   └── KDDTest+_2.csv
├──  logs/              # Logs generated
│   └── intrusion_log.txt
├── .env.example       # Sample env file (NOT real one)
├── .gitignore
│
├── IDS.ipynb            # Your main notebook
│
├── README.md          # Project description
│
└── requirements.txt
---

## Installation

```bash
git clone https://github.com/your-username/intrusion-detection-system.git
cd intrusion-detection-system
pip install -r requirements.txt
```

---

## Setup Environment Variables

Create a `.env` file:

ADMIN_EMAIL=your_email@gmail.com
EMAIL_PASS=your_app_password

---

## ▶️ Run the Project

### 1️⃣ Train the Model

## Alerts

* Sends email when attack is detected
* Logs attacks in `logs/intrusion_log.txt`

---

## Limitations

* **Dataset Dependency**
  The model is trained on the KDD/NSL-KDD dataset, which is a simulated dataset and may not fully represent real-world network traffic.

* **Simplified Feature Extraction**
  Real-time packet features are approximated and do not fully match the feature set used during training, which can lead to inaccurate predictions.

* **High False Positives**
  Due to differences between training data and live traffic, the system may incorrectly classify normal traffic as attacks.

* **Limited Attack Coverage**
  The system focuses primarily on known attack categories (DoS, Probe, R2L, U2R) and may fail to detect novel or zero-day attacks.

* **Scalability Constraints**
  Real-time packet processing using Scapy may not scale efficiently for high-speed or large-scale networks.

* **Basic Alert Mechanism**
  Email alerts are implemented, but there is no advanced alert management system (e.g., dashboards, prioritization, or alert correlation).

* **No Automated Response**
  The system detects intrusions but does not take preventive actions such as blocking malicious IP addresses.

---

## Future Improvements

* Real-world dataset integration (CICIDS2017)
* Web dashboard (Streamlit)
* Automatic IP blocking
* Deep learning models (LSTM)

---

## Author

BRIDGET SITHOLE
[LinkedIn Profile Link]

---

## If you like this project, give it a star

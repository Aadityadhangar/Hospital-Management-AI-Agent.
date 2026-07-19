# 🏥 Hospital Management AI Agent

> An AI-powered Hospital Management Agent that intelligently classifies patients into appropriate hospital wards using Large Language Models (LLMs), applies safety guardrails for emergencies, and assigns available doctors automatically.

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-green)
![LangChain](https://img.shields.io/badge/LangChain-Framework-success)
![Groq](https://img.shields.io/badge/Groq-Llama--3.3--70B-orange)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📖 Overview

This project demonstrates an AI-powered hospital triage workflow built using **LangGraph**, **LangChain**, and **Groq Llama 3.3**.

The system collects patient information, analyzes symptoms using an LLM, routes patients to the correct hospital ward, checks doctor availability, and assigns a doctor automatically.

---

## ✨ Features

- 📝 Patient Intake Form
- 🤖 AI-powered Symptom Analysis
- 🏥 Intelligent Ward Routing
- 🚑 Emergency Detection
- 🧠 Mental Health Detection
- 🛡️ Safety Guardrails for Critical Cases
- 👨‍⚕️ Automatic Doctor Assignment
- 📋 Final Patient Summary

---

## 🏗️ Workflow

```
       Patient
         │
         ▼
     Patient Intake
         │
         ▼
   AI Router (Groq Llama 3.3)
        │
   ┌──  ┴────────────┐
   │                 │
   ▼                 ▼
  Emergency      Mental Health
   │                  │
   └──────┬───────   ─┘
          ▼
     General Ward
          │
          ▼
  Doctor Availability
          │
          ▼
  Final Patient Summary
```

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Programming Language |
| LangGraph | Multi-Agent Workflow |
| LangChain | LLM Orchestration |
| Groq API | Llama 3.3-70B Model |
| Google Colab | Development Environment |
| Pandas | Doctor Availability Data |

---

## 📂 Project Structure

```
Hospital-Management-AI-Agent/
│
├── Hospital_Management_AI_Agent.ipynb
├── README.md
├── requirements.txt
├── doctors.csv
└── screenshots/
    ├── workflow.png
    ├── patient-intake.png
    └── final-output.png
```

---

## 📸 Screenshots

### 🔹 Workflow
![Workflow](screenshots/Workflow.png)

---

### 🔹 Patient Intake
![Patient Intake](screenshots/patient-intake.png)

---

### 🔹 Final Output
![Final Output](screenshots/final-output.png)

---

## 🚀 Installation
Clone the repository

```bash
git clone https://github.com/Aadityadhangar/Hospital-Management-AI-Agent.git
```

Move into the project folder

```bash
cd Hospital-Management-AI-Agent
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the notebook using Jupyter Notebook or Google Colab.

---

## 💻 Example Output

```
=== Patient Intake Form ===

Patient Name : John Doe
Age : 35
Symptoms : Chest Pain

Ward Assigned :
Emergency

Doctor Assigned :
Dr. Sharma
```

---

## 📌 Future Improvements

- Patient Database Integration
- Electronic Health Records (EHR)
- Hospital Dashboard
- Appointment Scheduling
- Multi-language Support
- Voice-based Patient Intake
- AI-powered Treatment Suggestions

---

# 👨‍💻 Author

**Aaditya Rajendra Dhangar**

B.Tech – Artificial Intelligence & Data Science

Sandip Institute of Technology & Research Centre, Nashik

# 🌐 Connect with Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Aaditya_Dhangar-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aaditya-dhangar-70a20728a)

[![GitHub](https://img.shields.io/badge/GitHub-Aaditya_Dhangar-181717?logo=github&logoColor=white)](https://github.com/Aadityadhangar)

📧 Email: aadityadhangar25@gmail.com

---

## 📜 License

This project is licensed under the MIT License.

---

## ⭐ If you like this project
Give this repository a ⭐ on GitHub!

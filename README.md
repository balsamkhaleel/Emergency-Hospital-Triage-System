# 🚑 Emergency Hospital Triage System

### A Knowledge Representation and Reasoning Approach

A Knowledge Representation and Reasoning (KRR) system designed to classify emergency patients according to their symptoms, vital signs, and chronic conditions, and infer the appropriate medical intervention.

---

## 📌 Project Overview

Emergency departments require rapid and accurate patient classification because delays in treatment can have serious consequences.

This project develops a **Knowledge Representation and Reasoning (KRR)** system for emergency hospital triage.

The system represents patients, symptoms, vital signs, chronic conditions, and priority levels using formal logical facts and rules.

It then applies reasoning rules to automatically classify patients into:

* 🔴 **High Priority**
* 🟠 **Medium Priority**
* 🟢 **Low Priority**

Based on the inferred priority, the system also determines the appropriate medical intervention.

> ⚠️ **Disclaimer:** This is an academic Knowledge Representation project and is not intended to replace professional medical judgment or real-world hospital triage systems.

---

## 🎯 Objectives

The main objectives of the project are to:

* Model patients and medical information using formal knowledge representation.
* Represent symptoms, vital signs, and chronic conditions as logical facts.
* Define rules for emergency priority classification.
* Automatically infer patient priority.
* Associate each priority level with an appropriate intervention.
* Demonstrate how KRR can derive new knowledge from existing facts.
* Explore the potential role of reasoning systems in emergency healthcare.

---

## 🧠 Knowledge Representation & Reasoning

The system is based on a knowledge base consisting of:

* **18 logical facts**
* **12 logical rules**
* **6 patients**
* Multiple symptoms and medical conditions
* Three priority levels
* Three corresponding interventions

The knowledge base allows the system to reason over the available information and infer conclusions that are not explicitly stored as facts.

---

## 👥 Patients

The system models six patients:

```text
Ahmed
Sara
Khaled
Lina
Omar
Reem
```

Each patient is associated with different symptoms, vital signs, and/or chronic conditions.

---

## 🩺 Symptoms & Medical Conditions

The knowledge base includes symptoms and conditions such as:

* Chest Pain
* Shortness of Breath
* High Heart Rate
* High Fever
* Cough
* Vomiting
* Bleeding
* Fracture
* Nausea
* Loss of Consciousness
* Diabetes

These medical entities are represented as logical predicates.

---

## 📚 Logical Facts

The system is grounded in **18 facts** describing the patients and their medical conditions.

Examples of the logical representation include:

```text
hasSymptom(Ahmed, ChestPain)
```

and:

```text
hasChronicCondition(Ahmed, Diabetes)
```

These facts form the initial knowledge base used by the reasoning engine.

---

## ⚙️ Logical Rules

The system contains **12 logical rules** that connect symptoms and conditions to priority levels and medical interventions.

### 🔴 High Priority Rules

Examples include:

```text
ChestPain + ShortnessOfBreath → HighPriority
```

```text
Bleeding → HighPriority
```

```text
LossOfConsciousness → HighPriority
```

```text
Diabetes + ChestPain → HighPriority
```

```text
HighHeartRate + ChestPain → HighPriority
```

These rules identify potentially life-threatening situations.

---

### 🟠 Medium Priority Rules

Examples include:

```text
Fracture → MediumPriority
```

```text
HighFever + Cough → MediumPriority
```

```text
HighFever + Vomiting → MediumPriority
```

---

### 🟢 Low Priority Rules

Example:

```text
Nausea → LowPriority
```

---

## 🏥 Intervention Rules

After determining the patient's priority, the system maps the priority level to an appropriate intervention.

```text
HighPriority
      ↓
Immediate ICU
```

```text
MediumPriority
      ↓
Notify Triage Nurse
```

```text
LowPriority
      ↓
Schedule Routine Check
```

---

## 🔍 Reasoning Process

The reasoning process can be summarized as:

```text
Patient Facts
     │
     ▼
Symptoms / Vitals / Conditions
     │
     ▼
Logical Rules
     │
     ▼
Inference Engine
     │
     ▼
Priority Classification
     │
     ├── High Priority
     │       ↓
     │   Immediate ICU
     │
     ├── Medium Priority
     │       ↓
     │   Notify Triage Nurse
     │
     └── Low Priority
             ↓
         Routine Check
```

---

## 📊 Reasoning Results

Applying the logical rules to the knowledge base produces inferred patient classifications.

Examples include:

| Patient | Key Facts                        | Inferred Priority | Intervention             |
| ------- | -------------------------------- | ----------------- | ------------------------ |
| Ahmed   | Chest Pain + Shortness of Breath | High              | Immediate ICU            |
| Ahmed   | Diabetes + Chest Pain            | High              | Immediate ICU            |
| Ahmed   | High Heart Rate + Chest Pain     | High              | Immediate ICU            |
| Sara    | High Fever + Cough               | Medium            | Notify Triage Nurse      |
| Khaled  | Bleeding / Fracture              | High / Medium     | Based on applicable rule |
| Reem    | Loss of Consciousness            | High              | Immediate ICU            |
| Lina    | Nausea                           | Low               | Routine Check            |

The results demonstrate how the system can infer a priority from a combination of existing facts and logical rules.

---

## 🧩 Ontology Design

The project also includes an ontology representing the relationships between the medical entities.

The ontology is organized around a root concept:

```text
Medical Entity
│
├── Patient
│   ├── Ahmed
│   ├── Sara
│   ├── Khaled
│   ├── Lina
│   ├── Omar
│   └── Reem
│
├── Vital Sign / Chronic Condition
│   ├── HighHeartRate
│   └── Diabetes
│
├── Symptom
│   ├── ChestPain
│   ├── ShortnessOfBreath
│   ├── HighFever
│   ├── Cough
│   ├── Vomiting
│   ├── Bleeding
│   ├── Fracture
│   ├── LossOfConsciousness
│   └── Nausea
│
├── Priority
│   ├── High
│   ├── Medium
│   └── Low
│
└── Procedure
    ├── ICU
    ├── Notify Nurse
    └── Routine Check
```

The ontology provides a structured representation of the relationships between patients, medical information, priorities, and procedures.

---

## 🧠 Why Knowledge Representation?

Unlike a traditional database that mainly stores information, a KRR system can use stored knowledge to **infer new information**.

For example:

```text
Fact 1:
Ahmed has Chest Pain.

Fact 2:
Ahmed has Shortness of Breath.

Rule:
Chest Pain + Shortness of Breath
→ High Priority.

Inference:
Ahmed → High Priority.

Intervention Rule:
High Priority → Immediate ICU.
```

Therefore, the system does not simply retrieve information; it **reasons over the knowledge base** to derive conclusions.

---

## 📐 System Architecture

```text
┌──────────────────────────────┐
│        Patient Data          │
│ Symptoms / Vitals / History  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Knowledge Base         │
│        18 Logical Facts      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Logical Rules          │
│         12 Rules             │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Reasoning / Inference    │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Priority Classification  │
│ High / Medium / Low          │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│      Medical Intervention    │
│ ICU / Notify Nurse / Routine │
└──────────────────────────────┘
```

---

## 📁 Project Files

The repository contains the main project documentation and supporting materials:

```text
Emergency-Hospital-Triage-System/
│
├── Emergency-Hospital-Triage-System.pdf
├── تمثيل المعرفة 1.pdf
├── [Project Image]
└── README.md
```

The PDF documents contain the detailed project explanation, knowledge representation, logical rules, reasoning results, ontology design, limitations, and future improvements.

---

## ⚠️ Current Limitations

The current system is an academic prototype and has several limitations.

### Limited Knowledge Base

The system currently includes:

* 6 patients
* 18 facts
* 12 logical rules

The knowledge base would need to be significantly expanded for broader hospital scenarios.

### No Real-Time Data

The system does not currently connect to:

* Real hospital databases
* Live vital-sign monitors
* Real-time patient monitoring systems

### No Temporal Reasoning

The current rules do not consider factors such as symptom duration.

For example, the system cannot currently distinguish between short-term chest pain and chest pain that has continued for more than 30 minutes.

### No User Interface

There is currently no dedicated interface for medical staff to enter patient information and view reasoning results.

### Limited Reasoning

The current implementation primarily relies on predefined If-Then logical rules and does not perform more advanced reasoning.

---

## 🚀 Future Improvements

Several improvements could make the system more useful and closer to a real-world application.

### 🏥 Expand the Knowledge Base

Add more:

* Patients
* Symptoms
* Chronic conditions
* Vital signs
* Medical procedures

Potential additions include:

* Hypertension
* Asthma
* Additional emergency conditions

### 🖥️ Build a User Interface

Develop a web or mobile interface where nurses can:

* Enter patient information.
* Record symptoms and vital signs.
* View the inferred priority.
* View recommended interventions.

### 📡 Hospital System Integration

Connect the system to:

* Hospital databases
* Real-time vital-sign monitors
* Electronic medical records

### 🤖 Machine Learning Integration

Machine Learning could be introduced to:

* Learn from historical patient data.
* Support triage decisions.
* Identify patterns in symptoms.
* Provide additional predictions alongside logical reasoning.

### 🧠 Advanced Reasoning

Future versions could incorporate:

* Temporal reasoning
* Uncertainty reasoning
* More complex medical relationships
* Probabilistic reasoning

---

## 📚 References

The project is informed by concepts and standards related to:

* Manchester Triage System (2014)
* Canadian Triage & Acuity Scale (1999)
* W3C RDF
* OWL 2
* SPARQL 1.1



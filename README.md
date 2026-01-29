# Experiment 9: Natural Language to Code Generation

## Course Information
- **Course Title:** Deep Learning / Natural Language Processing  
- **Module:** Generative Models  
- **Experiment No:** 9  
- **Title:** Natural Language to Code Generation  
- **Level:** UG / PG  

---

## 🎯 Objective
To generate **source code automatically from natural language descriptions** using a **pre-trained transformer-based model**.

---

## 🧩 Problem Statement
Given a general text description of a programming task, generate the corresponding **Python source code** without providing any programming syntax in the input.

---

## 🧠 Model Used
- **CodeGen (Salesforce/codegen-350M-mono)**
- Transformer-based causal language model
- Trained on large-scale Python code datasets
- Open-source and does not require authentication

---

## 📚 Dataset
- Pre-trained on large-scale public code repositories
- No separate dataset required for inference

---

## 🛠️ Tools & Technologies
- Python 3.x  
- PyTorch  
- Hugging Face Transformers  
- Google Colab / Local GPU  
- GitHub  

---

## ⚙️ Experiment Description
This experiment demonstrates **Natural Language to Code Generation**, where a transformer model converts plain English descriptions into executable Python code. The system accepts only general text as input and generates syntactically correct Python programs.

---

## ▶️ How to Run

### 1️⃣ Install Dependencies
```bash
pip install -r requirements.txt

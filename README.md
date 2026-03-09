# Cyber Threat Intelligence Analysis (NLP & BERT)

## Project Overview

This project applies **Artificial Intelligence (AI)** to analyze and understand cybersecurity threat reports.  
Instead of relying only on keyword matching, the project uses the **BERT language model** to understand the **context and meaning** behind threat descriptions.

This approach helps security teams **detect, classify, and respond to cyber threats more accurately**.

---

## Key Features

### Visual Threat Comparison
Word Clouds were generated to visualize differences in language between attack types.

- **Email attacks** often include words related to social engineering such as:  
  *phishing, email, link, account*
- **Network attacks** focus more on technical terms such as:  
  *exploit, vulnerability, traffic, protocol*

---

### Automated AI Classification

Using **DistilBERT**, the system can read a sentence describing a cyber threat and automatically determine the **type of attack**, even if the category is not explicitly provided.

---

### Quality Control

The AI model acts as a **second validation layer** that can detect inconsistencies or errors in manually labeled cybersecurity datasets before analysts review them.

---

## Tools Used

- **Python** – Main programming language  
- **Pandas** – Data analysis and table management  
- **Matplotlib** – Data visualization and charts  
- **WordCloud** – Visualization of common threat-related words  
- **Hugging Face Transformers** – Running and testing the BERT AI model  
- **PyTorch** – Backend framework used by Transformers  

---

## How the Process Works

### 1. Data Preparation
A dataset containing **1,100 cybersecurity threat reports** was loaded and prepared for analysis.

### 2. Exploration
Common words and patterns were analyzed to understand how attackers describe their activities.

### 3. AI Testing
Selected rows from the dataset were used to test whether the AI model could correctly identify the **type of cyber attack** based only on the text description.

### 4. Verification
The model’s predictions were compared with the **official dataset labels** to evaluate accuracy.

---

## Important Findings

During testing, a **data anomaly** was discovered.

Example:

- **Dataset Label:** `DDoS`
- **AI Prediction:** `Phishing`
- **Confidence:** **99%+**

Text example:
he AI correctly recognized that the description clearly referred to **phishing**, not a **DDoS attack**.

This demonstrates that **AI can help detect and correct human labeling errors in cybersecurity datasets**.

---

## Future Research Goals

Planned improvements and research directions:

### Named Entity Recognition (NER)

Train models to automatically extract:

- Threat actor names
- Malware families
- Tools used in attacks

### IOC Research (Indicators of Compromise)

Identify technical indicators such as:

- IP addresses
- File hashes
- Malicious URLs
- Domains

### Behavioral Threat Analysis

Analyze attacker **tactics, techniques, and procedures (TTPs)** to better understand and predict future attack patterns.

---

## Installation

Install the required Python libraries:

```bash
pip install transformers torch pandas matplotlib wordcloud
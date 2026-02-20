# AI-Driven Phishing Detection: A Comparative Analysis

![Cybersecurity](https://img.shields.io/badge/Domain-Cybersecurity-red)
![Python](https://img.shields.io/badge/Python-3.11-blue)
![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow-orange)

## 🚀 Project Overview
This project implements and compares four Deep Learning architectures to detect phishing attacks by analyzing text patterns. Phishing is a primary vector for cyberattacks; this implementation demonstrates how AI can proactively identify malicious intent without relying on static blacklists.

## 📊 Dataset
We utilize the `combined_reduced` configuration from the **ealvaradob/phishing-dataset**. 
- **Sample Size**: 10,000 records.
- **Task**: Binary classification (0: Benign, 1: Phishing).
- **Processing**: Tokenization and sequences padded to a length of 100.

## 📈 Model Performance Results
The models were trained for 3 epochs and yielded the following metrics:

| Model   | Accuracy | F1-Score |
| :------ | :------- | :------- |
| **CNN** | **0.9550** | **0.9406** |
| **Bi-LSTM** | 0.9545   | 0.9404   |
| **GRU** | 0.9535   | 0.9383   |
| **LSTM** | 0.9480   | 0.9294   |

## 🛠️ Requirements & Installation
```bash
 pip install -r requirements.txt

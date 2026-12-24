# Claim Detection & Classification on FACTors

**Course:** Advanced Topics in Information Retrieval | **Institution:** Sami Shamoon College of Engineering (SCE)  
**Lecturer:** Marina Litvak  
**Submitted by:** Hodaya Yifrach & Ron Hodaya Sela  

## Overview
This repository contains the experimental pipeline evaluating binary claim classification (`1 = False`, `0 = Non-False`) on the **FACTors** dataset across two evaluation subsets: **Consensus** (`n=500`, unanimous verdicts) and **Disputed** (`n=500`, conflicting verdicts resolved via majority vote).

## Models Evaluated (6 Models)
1. **Fine-Tuned Encoder:** `RoBERTa-base`
2. **Zero-Shot Generative LLMs:** `Qwen2.5-3B-Instruct`, `Phi-3.5-mini-instruct`, `Qwen2.5-7B-Instruct`, `Mistral-7B-Instruct-v0.3`
3. **Zero-Shot Decision Model:** `KEV-0.8B` (structured probability output via local API)

## Repository Contents
* `FACTors_6Models_Evaluation.ipynb` — Full Colab notebook covering EDA, data partitioning, model evaluation, calibration (`ECE`, `Conf(Wrong)`), per-class gap analysis (`Gap_F1`), and visualizations.

# CIS 3370 – Intrusion Detection System Project

## Project Overview
This project implements an intrusion detection alert triage system using the CIC-IDS-2017 dataset, Elasticsearch, and a Large Language Model (LLM). The goal is to enrich raw network alerts with plain-English summaries, severity ratings, and recommended analyst actions to reduce alert fatigue.

## Table of Contents
- Project Overview
- Dataset
- System Architecture
- Implementation Details
- Experiments & Evaluation
- Dashboard & Visualizations
- Lessons Learned
- References

## Dataset
- Name: CIC-IDS-2017
- Source: Canadian Institute for Cybersecurity
- Files used: MachineLearningCSV-based flow files (not stored in this repo due to size)
- Local path: `data/raw/`

## Deliverables
- Functional Python enrichment script
- Enriched alerts stored in Elasticsearch
- Kibana dashboard showing alerts, severities, and summaries
- GitHub repository with code and documentation
- Final written report and presentation

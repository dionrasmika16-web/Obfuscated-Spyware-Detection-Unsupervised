Memory Forensics & Obfuscated Malware Detection (AI)
Academic AI project using the CIC-MalMem-2022 dataset.
📌 Project Overview

This project implements an advanced Unsupervised Machine Learning pipeline to detect obfuscated malware (Spyware) within volatile memory (RAM). Using a combination of Dimensionality Reduction (PCA) and Anomaly Detection (Isolation Forest), the system identifies malicious "fingerprints" in system processes without requiring prior knowledge of specific virus signatures. The focus is on automating the digital forensics workflow to catch "stealthy" threats that traditional antivirus software might miss.
📊 Dataset

    Source: Canadian Institute for Cybersecurity (CIC) — MalMem-2022
    
    Dataset Link: https://www.unb.ca/cic/datasets/malmem-2022.html

    Target: Obfuscated Malware (Spyware, Ransomware, Trojans)

    Coverage: 58,596 total records (Balanced: 50% Benign / 50% Malicious)

    Key Features (Volatile Artifacts):

        pslist: Active process counts and parent-child relationships.

        dlllist: Library loading patterns per process.

        handles: File, thread, and event handle distribution.

        malfind: Evidence of memory-based code injection.

🎯 Objectives

The main objectives of this project are:

    Data Pruning: To identify and remove redundant features using Multicollinearity analysis.

    Signal Optimization: To use PCA to compress 55 memory features into a lean, 95% variance "state vector."

    Zero-Day Detection: To train an Isolation Forest model to isolate anomalous memory states.

    Forensic Interpretability: To visualize "Anomaly Drivers" that show which system behaviors (e.g., thread spikes) indicate infection.

    Production Readiness: To bundle the entire pipeline for real-time SOC (Security Operations Center) monitoring.

🔍 Methodology

The analysis follows a "Senior Analyst" data science workflow:

    Exploratory Data Analysis (EDA): Correlation heatmaps and feature distribution checks.

    Feature Engineering: Automated removal of zero-variance and highly correlated (>0.95) columns.

    Dimensionality Reduction: Scaling and Principal Component Analysis (PCA).

    Unsupervised Modeling: Isolation Forest training for outlier detection.

    Visualization: 2D Security Radar maps and Anomaly Score distributions.

    Pipeline Serialization: Saving the model bundle using joblib.

🛠 Tools & Technologies

    Programming Language: Python

    Libraries: Pandas, NumPy, Scikit-Learn (PCA, Isolation Forest), Seaborn, Matplotlib, Joblib

    Dataset Context: Memory Forensics (Volatility Framework output)


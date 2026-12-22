# Autonomous IoT Security System

## Autonomous IoT Device Identity Recognition and Network Impersonation Detection Using Machine Learning

### Project Overview

The Autonomous IoT Security System is a Machine Learning-based security project designed to recognize IoT device identities and detect suspicious network traffic.

The system analyses network traffic characteristics and uses machine learning algorithms to identify different IoT devices and detect abnormal communication patterns.

It combines device identity recognition and network anomaly detection to improve IoT network security.

---

## Project Objectives

- To identify IoT devices using Machine Learning.
- To detect suspicious and abnormal network traffic.
- To recognize different IoT device identities.
- To detect potential device identity mismatches.
- To analyse network communication behaviour.
- To generate automated security reports.
- To visualize machine learning performance.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Kaggle | Development Environment |
| NumPy | Numerical Computation |
| Pandas | Dataset Processing |
| Scikit-learn | Machine Learning |
| Matplotlib | Data Visualization |
| Seaborn | Confusion Matrix Visualization |
| Joblib | Model Saving and Loading |

---

## Machine Learning Algorithms

### 1. Random Forest Classifier

Random Forest is used for IoT device identity recognition.

It analyses network traffic features and classifies devices into different device categories.

**Functions:**
- Device classification.
- Device identity recognition.
- Feature importance analysis.
- Performance evaluation.

### 2. Isolation Forest

Isolation Forest is used for network anomaly detection.

It identifies unusual network traffic patterns and classifies network records as normal or suspicious.

**Functions:**
- Network anomaly detection.
- Suspicious traffic identification.
- Abnormal behaviour analysis.

---

## Dataset Information

The project supports CSV datasets available in the Kaggle input directory.

If no Kaggle CSV dataset is available, the program automatically generates a synthetic demonstration dataset.

The demonstration dataset contains:

- Total Records: 2000
- IoT Device Classes: 5
- Network Features: 7

### IoT Device Categories

1. Smart Camera
2. Smart Thermostat
3. Smart Bulb
4. Smart Speaker
5. Smart Door Lock

### Network Features

- Packet Size
- Packet Rate
- Flow Duration
- Bytes Sent
- Bytes Received
- Connection Count
- Protocol

---

## System Workflow

1. Dataset Loading
2. Data Preprocessing
3. Feature Extraction
4. Device Identity Recognition
5. Random Forest Classification
6. Isolation Forest Anomaly Detection
7. Network Security Analysis
8. Performance Evaluation
9. Graph Generation
10. Model Saving
11. Security Report Generation

---

## Project Results

The current demonstration execution produced the following results.

| Performance Metric | Result |
|---|---:|
| Accuracy | 100% |
| Precision | 100% |
| Recall | 100% |
| F1 Score | 100% |
| Total Dataset Records | 2000 |
| Device Classes | 5 |
| Normal Traffic | 384 |
| Suspicious Traffic | 16 |

**Note:** The above performance values were obtained using the automatically generated synthetic demonstration dataset. They do not establish real-world detection accuracy. Evaluation using independent real IoT network traffic is required.

---

## Project Graphs and Visualizations

### 1. IoT Device Distribution

![IoT Device Distribution](__results__0_1.png)

### 2. Machine Learning Performance

![Machine Learning Performance](__results__0_2.png)

### 3. Confusion Matrix

![Confusion Matrix](__results__0_3.png)

### 4. Network Anomaly Detection

![Network Anomaly Detection](__results__0_4.png)

### 5. Feature Importance

![Feature Importance](__results__0_5.png)

---

## Project Output Files

### Trained Machine Learning Models

- `iot_anomaly_model.pkl`
- `iot_device_model.pkl`
- `iot_device_encoder.pkl`
- `iot_scaler.pkl`

### Security Report

- `iot_security_results.csv`

### Visualization Files

- `__results__0_1.png`
- `__results__0_2.png`
- `__results__0_3.png`
- `__results__0_4.png`
- `__results__0_5.png`

### Source Code

- Kaggle Jupyter Notebook (`.ipynb`)

---

## Installation and Requirements

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

### Required Libraries

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
joblib
```

---

## How to Run the Project

1. Clone the GitHub repository.

```bash
git clone https://github.com/Amuthan-crypto/Autonomous-IoT-Security-System.git
```

2. Navigate to the project directory.

```bash
cd Autonomous-IoT-Security-System
```

3. Install the required libraries.

```bash
pip install -r requirements.txt
```

4. Open the Jupyter Notebook in Kaggle or a compatible Jupyter environment.

5. Upload or configure the required dataset.

6. Execute the notebook cells.

7. View the generated security analysis, graphs and output files.

---

## Applications

- Smart Home Security
- IoT Network Monitoring
- Smart Device Authentication Research
- Network Traffic Analysis
- Anomaly Detection
- IoT Cybersecurity Research

---

## Future Enhancements

- Real-time IoT network monitoring.
- Advanced device impersonation detection.
- Integration with live network traffic.
- Deep Learning-based device recognition.
- Automated security alerts.
- Web-based security monitoring dashboard.

---

## Project Limitations

- Current implementation uses offline dataset analysis.
- Real-time network monitoring is not implemented.
- Synthetic demonstration results require validation using real-world datasets.
- Actual device impersonation detection requires further testing with impersonation attack samples.

---

## Conclusion

The Autonomous IoT Security System demonstrates the use of Machine Learning for IoT device identity recognition and network anomaly detection.

By combining Random Forest Classification and Isolation Forest Anomaly Detection, the project provides a prototype framework for analysing IoT network traffic and identifying suspicious communication patterns.

---

## Author

**Amuthan-crypto**

GitHub Repository:

https://github.com/Amuthan-crypto/Autonomous-IoT-Security-System

---

**Project Domain:** Internet of Things (IoT) and Cybersecurity

**Machine Learning:** Random Forest and Isolation Forest

**Development Platform:** Python and Kaggle

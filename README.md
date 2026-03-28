# Neural-Ocular Fatigue Analysis (NOFA)

> **Quantifying Cognitive Load & Brain Fatigue via Pupillary Oscillation**

---

## 1. Executive Summary

This project provides a specialized deep learning framework to detect **Brain Fatigue** and **Cognitive Stress** using high-frequency pupil diameter (Pd) data. Unlike traditional gaze tracking, this system focuses on the **unconscious physiological response** of the autonomic nervous system to mental workload.

Developed as a Proof-of-Concept (PoC) for high-performance environments, the model achieves an **Accuracy of 88.3%** on independent test subjects using a 1-minute measurement window.

---

## 2. The Science: Ocular Biomarkers

NeuralPort’s mission involves transforming eye data into meaningful insights. This project utilizes:

- **Pupillary Light Reflex (PLR) Normalization:** Adjusting for individual baseline "resting" states.
- **Time-Series Feature Extraction:** Using Discrete Wavelet Transform (DWT) to capture micro-oscillations in pupil size.
- **Cognitive Load Mapping:** Classifying states based on standardized stress-induction protocols.

## 3. Dataset & Protocol

The underlying compares baseline states against high-pressure tasks.

| Session ID | Cognitive Context       | NeuralPort Correlation      |
| :--------: | :---------------------- | :-------------------------- |
|   **t0**   | Rest State              | Baseline Calibration        |
|   **t1**   | Low Load Driving        | "In-The-Zone" Monitoring    |
| **t2-t4**  | High Load / Distraction | **Brain Fatigue Induction** |

---

## 4. Engineering & Pre-Processing Pipeline

To ensure the model is robust for **Global Product** standards, a rigorous normalization pipeline was implemented:

### Step 1: Baseline Subtraction

To account for physiological diversity, we normalize the Pupil Diameter ($Pd$):
$$Pd_{normalized}(t) = Pd(t) - \overline{Pd_{Baseline}}$$

### Step 2: Feature Engineering

1. **DWT:** Discrete Wavelet Transform (Haar window, 4 levels).
2. **Dimension Reduction:** Reducing 2000 raw points into a 125-point **Neural Signature**.
3. **Subject Isolation:** K-Fold cross-validation performed by **subject**, ensuring the AI learns "Human Fatigue" rather than specific eye shapes.

---

## 5. Model Architecture

A specialized Deep Neural Network (DNN) designed for low-latency inference:

- **Architecture:** Fully Connected Layers ($64 \to 32 \to 8 \to 1$).
- **Regularization:** Batch Normalization and Dropout ($p=0.4$).
- **Output:** Sigmoid activation providing a probability score of "Fatigue State."

---

## 6. Performance Results (Subject S12)

- **Accuracy:** `0.8829`
- **Recall:** `1.0000` (100% detection of high-stress moments)
- **F1 Score:** `0.9111`

---

## 7. Strategic Evolution (Next Steps)

1. **Real-Time Integration:** Transitioning from CSV-based analysis to a live **OpenCV/MediaPipe** pipeline.
2. **IoT Portability:** Quantizing the model for deployment on edge-computing devices.
3. **Gaze Entropy:** Merging pupil data with gaze stability metrics for a **Unified Performance Score**.

---

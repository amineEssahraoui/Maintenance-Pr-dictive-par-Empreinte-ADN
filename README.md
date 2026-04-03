# sigma-industrial-ai

**Sigma** is an intelligent predictive maintenance solution designed to **monitor the health of industrial robotic systems** from their **digital signatures (DNA)**.
By combining **Deep Learning**, **time series analysis** and **anomaly detection**, Sigma **detects abnormal behaviors in real time**, before any failure occurs.

> 🎯 Designed for **maintenance engineers**, **technicians**, and **industrial operators** — Sigma integrates seamlessly into simulated environments via **RoboDK**.

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.0%2B-orange)](https://pytorch.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.0%2B-red)](https://streamlit.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Table of Contents

- [Key Objectives](#-key-objectives)
- [The System DNA Concept](#-the-system-dna-concept)
- [Global Pipeline](#-global-pipeline)
- [Model Architecture](#-model-architecture)
- [Mathematical Foundations](#-mathematical-foundations)
- [Project Structure](#-project-structure)
- [Technologies](#️-technologies)
- [Quick Start](#️-quick-start)
- [Why Sigma?](#-why-sigma)
- [Documentation](#-documentation)

---

## 🚀 Key Objectives

- 📡 **Collect** time series from robots, conveyors and rails simulated in **RoboDK**
- 🧬 **Model** normal system behavior using **LSTM Autoencoders**
- 🚨 **Detect** anomalies in an unsupervised manner with **Isolation Forest**
- 📈 **Track** the evolution of a system's digital signature continuously
- 🖥️ **Visualize** anomalies dynamically via a **Streamlit** interface

---

## 🧬 The System DNA Concept

The core idea behind Sigma is to treat every industrial system as a living entity with a unique **digital DNA** — a compact, learned representation of its normal behavior over time.
```
Raw Sensor Signals
  (position, velocity, motor load, ...)
            │
            ▼
   Sliding Window Segmentation
            │
            ▼
    Numerical Signature Vector        ← "The System's DNA"
    s(t) = [x₁, x₂, ..., xₙ]
            │
            ▼
   LSTM Autoencoder learns F: s → ŝ
            │
            ▼
  Reconstruction Error e(t) = ‖s(t) - ŝ(t)‖²
            │
     ┌──────┴───────┐
     ▼              ▼
  Normal         Anomaly
 e(t) < τ       e(t) ≥ τ
```

Just like biological DNA encodes identity, the **digital signature** encodes the system's behavioral fingerprint. Any deviation from this fingerprint — however subtle — is flagged as an anomaly.

### What is a Digital Signature?

At each time step $t$, a sliding window of length $w$ extracts a feature vector:

$$s(t) = \left[ x_1^{(t)},\ x_2^{(t)},\ \ldots,\ x_n^{(t)} \right] \in \mathbb{R}^{w \times n}$$

Where:
- $x_k^{(t)}$ — value of sensor $k$ at time $t$
- $w$ — window size (e.g. 50 timesteps)
- $n$ — number of monitored signals (position, velocity, load, ...)

This signature vector is the **DNA strand** fed into the autoencoder.

---

## 🔧 Global Pipeline

### 1. Data Ingestion

- Real-time extraction via **RoboDK API**
- Signals: positions, velocities, motor loads, joint torques, etc.
- Export to `.csv` format

### 2. Preprocessing

- Cleaning and normalization
- Application of **sliding windows** (`rolling windows`)
- Construction of **digital signatures**

### 3. AI Modeling

- **LSTM Autoencoder** to learn the normal behavioral structure
- **Isolation Forest** to detect deviations
- Reconstruction + anomaly scoring

### 4. User Interface

- **Streamlit** application for:
  - Anomaly visualization over time
  - Threshold control
  - Report export

---

## 🧠 Model Architecture

### LSTM Autoencoder

The autoencoder learns to compress and reconstruct normal behavior sequences:
```
Input Sequence s(t) ∈ ℝ^(w×n)
        │
        ▼
┌───────────────┐
│   ENCODER     │
│  LSTM Layer 1 │  hidden: 128
│  LSTM Layer 2 │  hidden: 64
│               │
│  Bottleneck z │  ← Compressed DNA representation
└───────────────┘
        │
        ▼
┌───────────────┐
│   DECODER     │
│  LSTM Layer 1 │  hidden: 64
│  LSTM Layer 2 │  hidden: 128
│  Linear       │  → ŝ(t) ∈ ℝ^(w×n)
└───────────────┘
        │
        ▼
Reconstruction Error e(t) = ‖s(t) - ŝ(t)‖²
```

### Isolation Forest

Trained on the reconstruction errors and latent vectors to provide a **second-level anomaly score**, robust to borderline cases.

---

## 📐 Mathematical Foundations

### 1. Sliding Window Signature

$$s(t) = \left[ x^{(t-w+1)},\ x^{(t-w+2)},\ \ldots,\ x^{(t)} \right] \in \mathbb{R}^{w \times n}$$

### 2. LSTM Cell Update

At each timestep, the LSTM updates its hidden state:

$$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f) \qquad \text{(forget gate)}$$

$$i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i) \qquad \text{(input gate)}$$

$$\tilde{c}_t = \tanh(W_c \cdot [h_{t-1}, x_t] + b_c) \qquad \text{(candidate cell)}$$

$$c_t = f_t \odot c_{t-1} + i_t \odot \tilde{c}_t \qquad \text{(cell state)}$$

$$o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o), \quad h_t = o_t \odot \tanh(c_t) \qquad \text{(output)}$$

### 3. Reconstruction Error (Anomaly Score)

$$e(t) = \frac{1}{w \cdot n} \sum_{i=1}^{w} \sum_{j=1}^{n} \left( s_{ij}(t) - \hat{s}_{ij}(t) \right)^2$$

### 4. Anomaly Decision Rule

$$\text{anomaly}(t) = \begin{cases} 1 & \text{if } e(t) \geq \tau \\ 0 & \text{if } e(t) < \tau \end{cases}$$

Where $\tau$ is the adaptive threshold computed from the training distribution:

$$\tau = \mu_e + k \cdot \sigma_e$$

With $\mu_e$ = mean reconstruction error on normal data, $\sigma_e$ = standard deviation, and $k$ a sensitivity factor (typically $k = 2$ or $3$).

### 5. Isolation Forest Score

The anomaly score from Isolation Forest is:

$$\text{score}(x) = 2^{-\frac{E[h(x)]}{c(n)}}$$

Where:
- $h(x)$ — path length of sample $x$ in the isolation tree
- $c(n) = 2H(n-1) - \frac{2(n-1)}{n}$ — average path length normalization
- $H(i) = \ln(i) + \gamma$ — harmonic number ($\gamma \approx 0.5772$)

A score close to $1$ indicates a strong anomaly; close to $0.5$ indicates a normal sample.

### 6. Combined Health Index

A unified health score combining both models:

$$\text{HI}(t) = \alpha \cdot \hat{e}(t) + (1 - \alpha) \cdot \hat{s}_{\text{IF}}(t) \in [0, 1]$$

Where $\hat{e}(t)$ and $\hat{s}_{\text{IF}}(t)$ are min-max normalized scores, and $\alpha \in [0,1]$ is a weighting factor.

---

## 📂 Project Structure
```
Sigma/
├── files/                        # RoboDK simulation files
│   ├── simulation.rdk            # Complete RoboDK project
│   └── simulated_data/           # Simulated CSVs exported from RoboDK
│
├── models/                       # Trained models
│   ├── lstm_autoencoder.pth      # LSTM Autoencoder weights
│   └── isolation_forest.pkl      # Isolation Forest model
│
├── app/                          # User interface (Streamlit)
│
├── notebooks/                    # Jupyter notebooks
│   └── data_collection.ipynb     # Data collection & exploration
│
└── README.md                     # Project presentation
```

---

## ⚙️ Technologies

| Domain | Tools |
|--------|-------|
| Deep Learning | PyTorch, LSTM Autoencoders |
| Unsupervised Anomaly Detection | Isolation Forest (scikit-learn) |
| Time Series & Signal | Pandas, NumPy, Rolling Window |
| Simulation | RoboDK |
| Interface | Streamlit |

---

## ▶️ Quick Start
```bash
# Clone the repository
git clone https://github.com/MerlinMaven/sigma-industrial-ai.git
cd sigma-industrial-ai

# Install dependencies
pip install -r requirements.txt

# Launch the Streamlit interface
streamlit run app/main.py
```

---

## 🏁 Why Sigma?

- 🧠 **Embedded intelligence** — behavioral modeling without labeling
- ⚠️ **Reactivity** — early detection of drifts before failure
- 🧬 **System DNA** — unique behavioral fingerprint per machine
- 📊 **Clear visualization** — intuitive real-time interface
- 🔧 **Easy integration** — RoboDK-based simulation, compatible with other platforms

---

## 📚 Documentation

Full project documentation is available at:

👉 [https://sigma-industrial-ai.readthedocs.io/en/latest/index.html](https://sigma-industrial-ai.readthedocs.io/en/latest/index.html)

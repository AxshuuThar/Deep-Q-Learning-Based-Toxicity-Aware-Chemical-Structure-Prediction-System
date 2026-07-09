# Chemical Structure Generation and Toxicity Prediction System

![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Python](https://img.shields.io/badge/Python-3.8+-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep_Learning-EE4C2C)
![Flask](https://img.shields.io/badge/Flask-Web_Interface-black)

**Final Year B.Tech Artificial Intelligence and Machine Learning (AI-ML) Project**  
*APJ Abdul Kalam Technological University (KTU)*

This repository contains the source code, training pipelines, and interactive web interface for an end-to-end multi-modal intelligent framework designed for environmental and health safety. The system processes multi-modal experimental spectral signals (IR, NMR, and MS) to generate chemically valid 2D and 3D molecular structures while predicting potential toxicity hazards.

---

# 👥 The Team

- **Agnel Miriam**
- **Aishwarya Tharthiose**
- **Ebin Shaji S.**

---

# 🚀 System Architecture

The AI framework coordinates multiple advanced neural network modules into a single unified pipeline to eliminate the dependency on manual laboratory analysis.

### 1. Multi-Modal Feature Extraction (`train.py`)

- Processes 1D spectral signals using Deep ResNet-1D Encoders.
- Uses a Transformer-based Cross-Attention Fusion Block to combine IR, NMR and MS spectra into a unified latent representation.

### 2. Molecular Structure Generation (`finetune.py`)

- Implements a Validity-Aware Double Deep Q-Learning Agent.
- Constructs molecular graphs atom-by-atom while enforcing chemical validity through valency constraints and spectral consistency.

### 3. Toxicity Prediction Module (`toxicitytraining.py`)

- Utilizes a Graph Convolutional Network (GCN).
- Predicts molecular toxicity using graph representations.
- Learns toxicophore patterns using weighted binary cross-entropy.

### 4. Interactive Dashboard (`final.py`)

- Flask-based web application.
- Accepts uploaded `.jdx` spectral files.
- Generates molecular structures.
- Displays 2D visualization, 3D molecular models and toxicity predictions.

---

# 📂 Repository Layout & File Descriptions

## Application Core

- **`final.py`** – Main Flask application responsible for loading trained models, parsing uploaded spectral files, generating molecular structures, rendering 3D molecules and predicting toxicity.

## Model Training

- **`train.py`** – Trains the Deep ResNet + Transformer model for spectral-to-SMILES translation.

- **`finetune.py`** – Reinforcement Learning stage implementing the Double Deep Q-Network for chemically valid molecule generation.

- **`toxicitytraining.py`** – Trains the Graph Neural Network toxicity classifier.

## Data Processing

- **`msdata.py`** – Processes MoNA Mass Spectrometry datasets.

- **`nmrdata.py`** – Processes experimental ¹H and ¹³C NMR datasets.

- **`mergedataset.py`** – Merges IR, NMR and MS datasets into a unified `.parquet` dataset.

---

# 📊 System Outputs & Web Interface

Our AI-powered web interface accepts experimental spectra and predicts molecular structures alongside toxicity assessments.

## Test Case 1 – High Accuracy Match

*Prediction with **94.7% Tanimoto Similarity** and a **Safe** toxicity assessment.*

![UI Result](ui_result_1.png)

---

# ⚙️ Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/chemical-structure-generation-and-toxicity-prediction.git
cd chemical-structure-generation-and-toxicity-prediction
```

## 2. Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 4. Run the Application

```bash
python final.py
```

Open your browser and navigate to:

```
http://127.0.0.1:5000
```

---

# 📚 Technologies Used

- Python
- PyTorch
- Flask
- RDKit
- NumPy
- Pandas
- Matplotlib
- Py3Dmol
- Transformers
- Graph Neural Networks (GCN)
- Deep Q-Learning

---

# 📄 License

This project was developed as a Final Year B.Tech AI & ML academic project under APJ Abdul Kalam Technological University (KTU).

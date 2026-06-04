# 🛡️ DeepFake Image Detection System (AI-Powered)
**Final Year Project (BSCS-FYP-2026)** **Developed By:** Zaid Ahmed  

---

## 📝 Abstract & Project Overview
This repository contains a research-backed, production-ready DeepFake Image Detection System built using Deep Learning and Computer Vision. The core engine utilizes a fine-tuned **EfficientNet-B0 (CNN)** architecture to analyze forensic discrepancies, detecting facial artifacts and computational manipulations locally without relying on expensive, cloud-based APIs.

The repository includes the complete academic framework, technical dataset previews, and the official project publication thesis: [`Zaid_Thesis_FYP_2026.pdf`](./Zaid_Thesis_FYP_2026.pdf).

---

## 🛠️ Technical Stack & Core Dependencies

| Library / Framework | Primary Engineering Role |
| :--- | :--- |
| **Streamlit** | Powers the interactive, web-based UI for easy file uploads and graphical reporting. |
| **TensorFlow / Keras** | Manages the core Convolutional Neural Network (CNN) architecture and inference. |
| **OpenCV (opencv-python)** | Handles computer vision features, image resizing, and structural artifact extraction. |
| **Pillow (PIL)** | Facilitates digital image preprocessing, manipulation, and format conversions. |
| **NumPy** | Executes high-speed mathematical computations and multidimensional pixel variance analysis. |

---

## 📂 Production Repository Structure
The project structure is strictly optimized for modular scalability and clean research presentation:
* `Images/` - Dataset test samples, showcasing deepfake vs. real human faces.
* `app.py` - Core Streamlit application handler and prediction logic pipeline.
* `Zaid_Thesis_FYP_2026.pdf` - The official, comprehensive research thesis and documentation.
* `Project Framework.pdf` - High-level system architecture design and block diagrams.
* `requirements.txt` - Complete environment dependencies ledger for easy deployment.

---

## ⚙️ System Requirements & Local Installation

### 1. Prerequisites
* **Python:** 3.9 or higher installed.
* **Network:** Internet connection required for the initial setup.

### 2. Environment Setup (Command Prompt)
Open your terminal inside the project root folder and execute the following deployment commands sequentialy:

```bash
# Step A: Update Pip package manager (Highly Recommended)
python -m pip install --upgrade pip

# Step B: Install all core framework dependencies
pip install streamlit Pillow numpy opencv-python tensorflow

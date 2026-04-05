# Intelligent UCS Prediction & Interpretation Dashboard 🚀

Welcome to the **Intelligent UCS Prediction & Interpretation Dashboard**. This is a standalone, out-of-the-box desktop application designed for rock engineering practitioners to predict the Uniaxial Compressive Strength (UCS) of rocks using advanced ensemble learning algorithms (NGO-RF) and explainable AI (XAI).

🌟 Key Features

1. **Real-time Single Prediction:** Input your rock parameters ($\rho$, $V_p$, $I_{s(50)}$) and get instant UCS predictions with built-in data range validation.
2. **Batch Processing (Excel):** Import large-scale geological survey datasets via Excel, run predictions instantly, and export the results with a single click.
3. **Model Interpretation Center:** Demystify the "black-box" model using interactive, publication-quality visualizations:
   - SHAP Summary Plots (Feature Contributions)
   - Relative Feature Importance (Horizontal Bar Charts)
   - Model Performance Metrics (Train & Test scatter plots)
   - Individual Conditional Expectation (ICE) & Partial Dependence Plots (PDP)
4. **Dynamic Dataset Updating (Continuous Learning):** Seamlessly replace the underlying dataset with your own local mining data. The software will automatically re-train the model and re-calculate SHAP values, adapting to your specific geological conditions.

## 📥 Installation & Usage (No coding required)

This software is compiled into a standalone executable for Windows. You do **not** need to install Python or any coding environments.

1. Go to the [Releases](../../releases) page and download the latest `UCS_Predictor_v1.0_Windows.zip` file.
2. Extract the ZIP file to a local folder on your computer (Avoid paths with special characters).
3. Ensure the folder structure remains intact. The `data` folder **must** be kept in the same directory as the `.exe` file.
4. Double-click `UCS_Predictor.exe` to launch the dashboard.

## 📁 Directory Structure
```text
UCS_Predictor_Windows/
│
├── UCS_Predictor.exe       # The main application
├── _internal/              # Core dependencies (Do not modify)
└── data/                   # Data directory
    └── UCS Dataset.xlsx    # The underlying database (Can be replaced via the GUI)

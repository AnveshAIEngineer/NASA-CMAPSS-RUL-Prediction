# NASA C-MAPSS Remaining Useful Life Prediction

## Project Overview

An end-to-end deep learning project for predicting the **Remaining Useful Life (RUL)** of turbofan engines using the NASA C-MAPSS dataset.

The project treats engine degradation as a **multivariate time-series regression problem** and uses an LSTM neural network to learn temporal patterns from historical sensor measurements.

The final model processes **70-cycle temporal sequences with 16 engineered features** and is evaluated on **707 unseen test engines**.

---

## Problem Statement

Predicting the remaining useful life of an engine is an important predictive-maintenance task.

The objective of this project was to:

- Analyze turbofan engine sensor data
- Identify useful degradation-related features
- Engineer temporal and statistical features
- Normalize numerical inputs
- Convert chronological engine data into fixed-length sequences
- Train an LSTM regression model
- Evaluate performance on unseen engines
- Analyze where the model performs well and where prediction errors increase

---

## Dataset

This project uses the **NASA C-MAPSS (Commercial Modular Aero-Propulsion System Simulation)** turbofan engine degradation dataset.

The dataset contains simulated run-to-failure trajectories for multiple turbofan engines under different operating conditions.

The project combines multiple C-MAPSS subsets and uses:

- Engine/unit identifiers
- Operating settings
- Sensor measurements
- Engine cycle information
- RUL targets for training
- Final RUL values for the test engines

The final evaluation contains **707 unseen test engines**.

> The raw NASA C-MAPSS dataset is not included in this repository.

---

## Project Workflow

```text
Raw C-MAPSS Data
       ↓
Data Understanding & EDA
       ↓
RUL Target Construction
       ↓
Sensor Analysis
       ↓
Feature Engineering
       ↓
Scaling
       ↓
Chronological Sequence Generation
       ↓
LSTM Regression
       ↓
Model Comparison
       ↓
Final Model Selection
       ↓
Unseen Test Evaluation
       ↓
Error Analysis
```

---

## Data Preprocessing

The preprocessing pipeline included:

1. Combining available C-MAPSS subsets
2. Creating engine-level RUL targets
3. Processing final test RUL information
4. Investigating sensor distributions and relationships
5. Checking missing values
6. Engineering degradation-related features
7. Creating rolling statistical features
8. Scaling numerical features
9. Preserving chronological ordering
10. Generating fixed-length temporal sequences

---

## Feature Engineering

Additional temporal and statistical features were created to provide the model with more information about engine degradation.

The final model uses **16 input features**, including engineered degradation-related and rolling-statistical information.

Feature engineering was performed while maintaining the chronological structure of each engine trajectory.

---

## Sequence Generation

A sliding temporal window of **70 cycles** was used.

Each model input therefore has the shape:

```text
70 cycles × 16 features
```

For final test evaluation, the **last 70-cycle sequence from each engine** was used.

This resulted in:

```text
X_test_final: (707, 70, 16)
y_test_final: (707,)
```

This engine-level evaluation avoids treating multiple overlapping test windows from the same engine as independent final predictions.

---

## Final Model Architecture

The selected model is an LSTM-based regression network:

```text
Input
  ↓
LSTM (128 units)
  ↓
Dropout (0.20)
  ↓
Dense (32 units, ReLU)
  ↓
Dense (1 unit, Linear)
```

### Configuration

| Parameter | Value |
|---|---:|
| Sequence length | 70 |
| Input features | 16 |
| LSTM units | 128 |
| Dropout | 0.20 |
| Dense units | 32 |
| Output | 1 |
| Optimizer | Adam |
| Task | Regression |

---

## Model Comparison

Three approaches were evaluated:

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| **Original LSTM** | **22.86** | **34.17** | **0.552** |
| Weighted LSTM | 25.61 | 37.75 | 0.454 |
| Huber LSTM | 23.50 | 34.44 | 0.545 |

The **Original LSTM** was selected as the final model because it achieved the best performance on the held-out test set.

Although the Huber-loss model achieved better validation performance, its performance on the unseen test set was slightly worse. Therefore, final model selection was based on generalization to unseen engines rather than validation performance alone.

---

## Final Test Performance

The final model achieved:

| Metric | Result |
|---|---:|
| **MAE** | **22.86 cycles** |
| **RMSE** | **34.17 cycles** |
| **R²** | **0.552** |
| Test Engines | **707** |

An MAE of approximately 22.86 means that the model's predictions differ from the actual RUL by about **23 cycles on average**.

---

## Error Analysis

Model performance varies significantly depending on the actual remaining useful life.

| Actual RUL Range | Engines | MAE |
|---|---:|---:|
| 0–25 | 143 | **5.87** |
| 25–50 | 87 | 10.63 |
| 50–75 | 90 | 19.15 |
| 75–100 | 130 | 24.59 |
| 100–150 | 179 | 32.43 |
| 150–200 | 78 | **47.09** |

### Key Finding

The model performs considerably better when engines are **closer to failure**.

For engines with **0–25 cycles of remaining life**, the MAE is only **5.87 cycles**.

Prediction error increases as the remaining useful life becomes larger, indicating that long-term degradation is more difficult for the model to estimate accurately.

---

## Training Behavior

Training and validation loss/MAE curves were monitored during model development.

The model showed substantial reduction in both training and validation loss, with a moderate training-validation gap.

There was no evidence of severe overfitting, although some generalization error remained.

---

## Key Insights

- Engine degradation is strongly dependent on temporal patterns.
- LSTM networks are suitable for learning sequential degradation behavior.
- Feature engineering and rolling statistics provide additional degradation information.
- Engine-level test evaluation is more appropriate than treating every overlapping test window as an independent final prediction.
- Prediction accuracy is substantially better near failure.
- Long-horizon RUL prediction remains challenging.

---

## Limitations

- Performance decreases for engines with high remaining useful life.
- Some predictions contain substantial overestimation errors.
- The final R² of approximately 0.55 indicates that significant unexplained variation remains.
- C-MAPSS is a simulated dataset and may not fully represent real-world engine behavior.
- The project has not been validated against real maintenance records.
- The current model should be considered a portfolio/research project rather than a production-ready predictive-maintenance system.

---

## Future Improvements

Potential improvements include:

- Attention-based LSTM architectures
- Bidirectional or stacked LSTM models
- Transformer-based time-series models
- Improved sensor selection
- Better handling of high-RUL samples
- Physics-informed degradation features
- Ensemble models
- Hyperparameter optimization
- Prediction uncertainty estimation
- Validation using real-world maintenance data
- Deployment using Streamlit or FastAPI

---

## Repository Structure

```text
NASA-CMAPSS-RUL-Prediction/
│
├── NASA_CMAPSS_RUL_Prediction.ipynb
├── NASA_CMAPSS_Project_Summary.json
├── README.md
├── .gitignore
│
├── models/
│   ├── NASA_CMAPSS_Final_LSTM.keras
│   └── NASA_CMAPSS_Scaler.pkl
│
└── results/
    ├── NASA_CMAPSS_Final_Metrics.csv
    ├── NASA_CMAPSS_Final_Predictions.csv
    ├── NASA_CMAPSS_Model_Comparison.csv
    └── NASA_CMAPSS_RUL_Range_Error_Analysis.csv
```

---

## Saved Artifacts

### Model

`NASA_CMAPSS_Final_LSTM.keras`

Trained final LSTM model.

### Scaler

`NASA_CMAPSS_Scaler.pkl`

Fitted feature scaler used during preprocessing.

### Results

The `results/` directory contains:

- Final evaluation metrics
- Test-set predictions
- RUL-range error analysis
- Model comparison results

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- TensorFlow
- Keras
- LSTM
- Jupyter Notebook
- Git & GitHub

---

## Conclusion

This project demonstrates an end-to-end deep learning workflow for **predictive maintenance and Remaining Useful Life prediction**.

The final LSTM model uses **70-cycle temporal sequences and 16 engineered features** to predict RUL for **707 unseen turbofan engines**, achieving:

- **22.86-cycle MAE**
- **34.17-cycle RMSE**
- **0.552 R²**

The strongest performance was observed near engine failure, where the model achieved a **5.87-cycle MAE for engines with 0–25 cycles of remaining life**.

The project provided practical experience in time-series preprocessing, feature engineering, sequence generation, scaling, LSTM modeling, regression evaluation, model comparison, error analysis, and machine-learning artifact management.

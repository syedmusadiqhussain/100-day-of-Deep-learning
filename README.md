# 100 Days of Deep Learning

Practical notebooks and mini-projects designed to build deep learning skills from fundamentals to advanced architectures through consistent, daily practice.

This workspace contains:
- Topic-focused Jupyter notebooks covering key deep learning concepts (optimization, regularization, CNNs, RNNs, transfer learning, etc.).
- A project series folder with end-to-end notebooks (classification, vision, NLP sentiment analysis, GANs, YOLO training, and more).
- A tabular dataset (`diabetes.csv`) for experimentation with data preprocessing and classic ML/DL pipelines.

## Repository Contents

```
.
├─ diabetes.csv
├─ Topic ssss/
│  ├─ backpropagation_classification.ipynb
│  ├─ backpropagation_regression.ipynb
│  ├─ Batch_vs_stochastic_GD.ipynb
│  ├─ batch_norm_example.ipynb
│  ├─ dropout_classification_example.ipynb
│  ├─ early_stopping.ipynb
│  ├─ feature_scaling.ipynb
│  ├─ functional_api_demo.ipynb
│  ├─ mnist_classification.ipynb
│  ├─ deep_rnns.ipynb
│  ├─ Gated_Recurrent_Unit.ipynb
│  ├─ transfer_learning_feature_extraction(without_data_augmentation).ipynb
│  ├─ transfer_learning_finetuning.ipynb
│  ├─ visualising_cnn.ipynb
│  └─ attention you all  need paper.pdf
└─ projectssss/
   └─ DL-project-series-1-to-5-main/
      ├─ DL_Project_1_Breast_Cancer_Classification_with_NN.ipynb
      ├─ DL_Project_2_MNIST_Digit_classification_using_NN.ipynb
      ├─ DL_Project_3_Dog_vs_Cat_Classification_Transfer_Learning.ipynb
      ├─ DL_Project_5_face_Mask_Detection_using_CNN.ipynb
      ├─ DL_Pro_10_IMDB_reviews_Sentiment_Analysis_LSTM.ipynb
      ├─ Generate_handwritten_digit_images_DCGAN.ipynb
      ├─ Plant_Disease_Prediction_CNN_Image_Classifier.ipynb
      ├─ Train_YOLO_Models.ipynb
      └─ dl_project_8_Neural_Network_using_PyTorch_breast_cancer_prediction.ipynb
```

## Dataset: `diabetes.csv`

`diabetes.csv` is a common binary classification dataset (diabetes prediction). It includes numeric features such as:
- `Pregnancies`, `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`
- `BMI`, `DiabetesPedigreeFunction`, `Age`
- `Outcome` (target label: 0/1)

You can use it to practice:
- Exploratory data analysis and preprocessing
- Feature scaling and train/validation splits
- Baseline models (logistic regression, tree-based models)
- Simple neural networks for tabular data

## Getting Started

### 1) Create a Python environment

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### 2) Install common dependencies

This repository is notebook-based, so a typical setup is:

```bash
python -m pip install --upgrade pip
pip install jupyter numpy pandas matplotlib scikit-learn
```

If you want to run deep learning notebooks:

```bash
pip install tensorflow
# or
pip install torch torchvision torchaudio
```

### 3) Run notebooks

From the repo root:

```bash
jupyter lab
```

Open notebooks from `Topic ssss/` or `projectssss/DL-project-series-1-to-5-main/`.

## 100-Day Roadmap

This is a suggested progression using the materials in this repository. Adjust as you go depending on your pace and goals.

### Phase 1 (Days 1–10): Foundations

- Python for data + NumPy/Pandas refresh
- Jupyter workflow, plotting, and reproducible experiments
- ML basics: train/validation/test split, metrics, overfitting
- Feature scaling and data preprocessing (see `feature_scaling.ipynb`)

### Phase 2 (Days 11–25): Neural Network Basics

- Forward pass, losses, and gradients
- Backpropagation intuition and implementation (see backprop notebooks)
- Optimization: batch vs. stochastic gradient descent (see `Batch_vs_stochastic_GD.ipynb`)
- Initialization experiments (see zero-initialization notebooks)

### Phase 3 (Days 26–40): Regularization and Training Stability

- Regularization (see `regularization.ipynb`)
- Dropout (see `dropout_classification_example.ipynb`)
- Early stopping (see `early_stopping.ipynb`)
- Batch normalization (see `batch_norm_example.ipynb`)
- Practical training loops and tracking experiments

### Phase 4 (Days 41–60): Computer Vision and CNNs

- CNN fundamentals and visualization (see `visualising_cnn.ipynb`)
- MNIST classification (see `mnist_classification.ipynb`)
- Transfer learning: feature extraction and fine-tuning (see transfer learning notebooks)
- Project practice: Dog vs Cat, Face Mask detection (project series notebooks)

### Phase 5 (Days 61–80): Sequence Models and NLP

- RNN fundamentals and deep RNNs (see `deep_rnns.ipynb`)
- GRU/LSTM concepts (see `Gated_Recurrent_Unit.ipynb` and IMDB sentiment notebook)
- Text preprocessing and encoding (see `integer_encoding_simplernn.ipynb`)
- Practical NLP project: sentiment analysis

### Phase 6 (Days 81–90): Modern Architectures and Attention

- Attention fundamentals (see the included attention paper)
- Compare RNN-based and attention-based modeling approaches
- Use pretrained models and run inference experiments (see `Pretrainmodel_and_prediction.ipynb`)

### Phase 7 (Days 91–100): Capstone Projects and Polish

- Re-run at least 2 projects end-to-end, focusing on clean pipelines and evaluation
- Try 1 generative project (DCGAN notebook) and 1 detection project (YOLO notebook)
- Summarize lessons learned and plan your next 100 days (deployment, MLOps, research reading)

## Projects Included (Highlights)

- Breast cancer classification (NN)
- MNIST digit classification (NN)
- Dog vs Cat classification (transfer learning)
- Face mask detection (CNN)
- IMDB sentiment analysis (LSTM)
- Handwritten digit generation (DCGAN)
- Plant disease prediction (CNN)
- YOLO model training

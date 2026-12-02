# PUSL3123 – AI and Machine Learning

## Assessment 1 – CIFAR-10 Image Classification

This repository contains the implementation and experimental evaluation of neural network models for image classification using the CIFAR-10 dataset.

The assessment explores different neural network architectures and techniques, including Multi-Layer Perceptrons (MLPs), Convolutional Neural Networks (CNNs), regularisation techniques, and the effects of network width and depth.

## Project Objectives

- Implement and evaluate an MLP model for image classification.
- Implement and evaluate a CNN model.
- Investigate the effects of regularisation techniques, including dropout and data augmentation.
- Analyse how network width and depth affect model performance.
- Compare experimental results using accuracy, loss, parameter counts, graphs, and tables.

## Exercises

### Exercise 1 – Multi-Layer Perceptron (MLP)

Implemented a three-layer MLP architecture for CIFAR-10 image classification.

**Key activities:**

- Data preprocessing and normalization.
- MLP model implementation.
- Model training and evaluation.
- Training and validation loss visualization.
- Confusion matrix and classification report generation.

### Exercise 2 – Convolutional Neural Network (CNN)

Implemented a CNN architecture and compared its performance with the MLP model.

**Key activities:**

- CNN architecture implementation.
- Model training and evaluation.
- Performance comparison between MLP and CNN.
- Parameter count comparison.
- Training and validation loss visualization.

### Exercise 3 – Regularisation Techniques

Investigated the impact of regularisation techniques on model performance and generalisation.

**Experiments:**

- Baseline CNN.
- CNN with Dropout.
- CNN with Data Augmentation.

**Key activities:**

- Evaluating training and testing performance.
- Comparing generalisation gaps.
- Analysing the effects of regularisation.
- Generating accuracy and loss comparison graphs.

### Exercise 4 – Width and Depth Comparison

Investigated how different CNN widths and depths influence classification performance.

**Width experiments:**

- Narrow CNN.
- Baseline Width CNN.
- Wide CNN.

**Depth experiments:**

- Shallow CNN.
- Baseline Depth CNN.
- Deep CNN.

**Key activities:**

- Implementing six CNN variations.
- Comparing model parameter counts.
- Evaluating validation accuracy and training loss.
- Analysing model complexity and performance.
- Generating comparison graphs.

## Dataset

**Dataset:** CIFAR-10

The CIFAR-10 dataset contains 60,000 colour images across 10 different classes.

| Dataset Split | Number of Images |
| ------------- | ---------------: |
| Training      |           45,000 |
| Validation    |            5,000 |
| Testing       |           10,000 |
| **Total**     |       **60,000** |

The dataset was divided into training and validation sets using a fixed random seed. The original test set was kept separate for final model evaluation.

**Image dimensions:** 32 × 32 pixels
**Number of classes:** 10

Classes:

- Airplane
- Automobile
- Bird
- Cat
- Deer
- Dog
- Frog
- Horse
- Ship
- Truck

Dataset source: [CIFAR-10 – University of Toronto](https://www.cs.toronto.edu/~kriz/cifar.html)

## Technologies and Tools

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Pandas
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code
- Git and GitHub

## Project Structure

```text
Assignment_1/
│
├── Exercise_1_MLP/
│   └── Exercise_1_MLP.ipynb
│
├── Exercise_2_CNN/
│   └── Exercise_2_CNN.ipynb
│
├── Exercise_3_Regularisation/
│   └── Exercise_3_Regularisation.ipynb
│
├── Exercise_4_Width_Depth/
│   └── Exercise_4_Width_Depth.ipynb
│
├── Dataset/
│   └── cifar10/
│
├── Results/
│
├── Report/
│
├── .gitignore
└── README.md
```

*Note: Trained model files and the downloaded dataset are excluded from the Git repository where specified in `.gitignore`.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/gwrvranasinghe/PUSL3123_AI_ML_Assessment_1.git
```

### 2. Navigate to the Project Directory

```bash
cd PUSL3123_AI_ML_Assessment_1
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install Required Libraries

```bash
pip install torch torchvision numpy matplotlib pandas scikit-learn jupyter
```

### 6. Run the Jupyter Notebooks

Open the project folder in Visual Studio Code, select the `.venv` Python kernel, and execute the notebooks in the following order:

1. `Exercise_1_MLP.ipynb`
2. `Exercise_2_CNN.ipynb`
3. `Exercise_3_Regularisation.ipynb`
4. `Exercise_4_Width_Depth.ipynb`

The CIFAR-10 dataset will be downloaded automatically if it is not already available, provided that the notebook's dataset path and download settings are configured correctly.

## Experimental Configuration

The experiments used consistent settings where applicable to support fair comparisons.

| Configuration    | Value            |
| ---------------- | ---------------- |
| Dataset          | CIFAR-10         |
| Batch Size       | 64               |
| Optimizer        | Adam             |
| Learning Rate    | 0.001            |
| Loss Function    | CrossEntropyLoss |
| Number of Epochs | 10               |
| Device           | CPU              |
| Validation Split | 5,000 images     |
| Test Split       | 10,000 images    |

## Results and Evaluation

The experiments evaluate model performance using:

- Training and validation loss.
- Training, validation, and test accuracy.
- Confusion matrix.
- Classification report.
- Model parameter counts.
- Generalisation gap.
- Accuracy and loss comparison graphs.

Generated experimental outputs are stored in the relevant exercise folders and the `Results` directory, depending on the experiment.

## Individual Contributions

All four group members collaboratively participated in model training and evaluation, experimental result verification, graph and table reviews, final report preparation, proofreading, and conclusion development.

Each member also had a primary technical responsibility across the four exercises:

- **Sandul Akash:** Exercise 1 – MLP implementation and experimentation.
- **Karuna Chathurangi:** Exercise 2 – CNN implementation and experimentation.
- **Dewage Kavindi:** Exercise 3 – Regularisation experiments.
- **Gothatuwa Ranasinghe:** Exercise 4 – Width and depth comparison experiments.

## Academic Purpose

This repository was developed as part of the PUSL3123 – AI and Machine Learning module assessment. It demonstrates the practical implementation and experimental analysis of neural network architectures and regularisation techniques using the CIFAR-10 image classification dataset.

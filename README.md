# Landmark Classifier Project

This project involves building a landmark classifier using **Convolutional Neural Networks (CNNs)**.  
The goal is to automatically predict the location of an image based on any discernible landmarks it contains, which can be used by photo-sharing services to organize and tag photos without location metadata.

---

## High-Level Steps

The project is divided into three main parts, each corresponding to a Jupyter Notebook:

1. **Create a CNN to Classify Landmarks (from Scratch)**  
   - Visualized the dataset  
   - Preprocessed it for training  
   - Built a CNN from the ground up to classify landmarks

2. **Create a CNN to Classify Landmarks (using Transfer Learning)**  
   - Explored different pre-trained models  
   - Final model: **ResNet18**, fine-tuned for landmark classification  
   - Achieved **84% accuracy** on the test set

3. **Deploy Your Algorithm in an App**  
   - Used the best-performing model (**ResNet18**)  
   - Created a simple web app for users to upload an image and get landmark predictions

---

## Project Structure

The project repository includes the following key files:

- `cnn_from_scratch.ipynb` — Jupyter notebook for building a CNN from scratch
- `transfer_learning.ipynb` — Jupyter notebook for implementing transfer learning
- `app.ipynb` — Jupyter notebook for deploying the final model in a web app
- `model.py`, `train.py`, `transfer.py`, `predictor.py`, `optimization.py`, `data.py` — Core Python files for:
  - Model architecture
  - Training loops
  - Data handling
  - Prediction functions

---

## Getting Started

Follow the instructions in the provided Jupyter notebooks.  
They contain detailed guidance and tests to help complete each step of the process.

---

## Evaluation

This project was evaluated against a **Udacity project rubric**.  
To pass, every criterion had to be satisfied. The included tests in the notebooks help diagnose common issues.

---

## CNN from Scratch: Detailed Results

### Data Preprocessing

- **Cropping/Resizing**:  
  - Training set: `RandomResizeCrop` to 224×224 (data augmentation)  
  - Validation set: `Resize` → `CenterCrop` to 224×224  
- **Data Augmentation**: Applied **only to training set** to improve generalization

### Network Architecture

**First Try**  
- 3 × (Conv2d → ReLU → MaxPool2d) blocks  
- `AdaptiveAvgPool2d` → 3 × Linear layers  
- Dropout (p=0.7), BatchNorm for stability

**Second Try**  
- 4 Conv2d blocks: filters = 64, 128, 256, 512  
- Global Average Pooling → single Linear layer  
- Removed BatchNorm (possible small-batch issues)

### Results

| Model       | Test Loss  | Test Accuracy |
|-------------|-----------|---------------|
| First Try   | 2.424645  | 36% (459/1250)|
| Second Try  | 1.683750  | 56% (707/1250)|

Exported second architecture: **52.72% accuracy**

---

## Transfer Learning: Detailed Results

### Architecture & Strategy

- Model: **ResNet18** (pre-trained)  
- Fine-tuned final layer for **50 classes**  
- Optimizer: **SGD** (for stable learning)  
- Regularization: **Weight decay = 0.01**

### Results

| Model           | Test Loss | Test Accuracy |
|-----------------|-----------|---------------|
| ResNet18 (FT)   | 0.628781  | 84% (1052/1250)|

Exported model accuracy: **82.56%**

---

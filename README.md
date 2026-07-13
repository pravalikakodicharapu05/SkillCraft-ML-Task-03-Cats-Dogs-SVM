# 🐱🐶 Cats vs Dogs Classification — Support Vector Machine

### SkillCraft Technology | Machine Learning Internship — Task 3

## 📌 Overview
This project implements a **Support Vector Machine (SVM)** to classify images of cats and dogs. Images are preprocessed (grayscale, resized, flattened) and used to train a classical machine learning classifier — no deep learning/neural networks involved.

## 🛠️ Tools & Libraries
- Python
- Google Colab
- OpenCV (cv2)
- Scikit-learn
- Matplotlib, Seaborn
- NumPy, Pandas

## 📊 Workflow
1. Downloaded and extracted the Cats vs Dogs image dataset
2. Preprocessed images: grayscale conversion, resizing to 64×64 pixels, flattening into feature vectors
3. Split data into training (80%) and testing (20%) sets
4. Scaled features using `StandardScaler`
5. Trained an **SVM (RBF kernel)** classifier
6. Evaluated using accuracy, precision, recall, and F1-score
7. Visualized results with a confusion matrix
8. Tested the model on individual sample images

## 📈 Results
- **Accuracy:** *(add your value)*
- **Dataset size used:** 1000 cat images + 1000 dog images (subset of full dataset for training efficiency)
- **Image size:** 64×64, grayscale

## 📁 Repository Contents
| File | Description |
|------|-------------|
| `cats_dogs_svm.ipynb` | Main Colab notebook with full code and outputs |
| `sample_images.png` | Sample cat/dog images from the dataset |
| `confusion_matrix.png` | Model evaluation - confusion matrix |
| `single_prediction.png` | Example of a single image prediction |

## 🔍 What I Learned
- Image preprocessing (grayscale conversion, resizing, flattening) for classical ML models
- Applying SVM to high-dimensional image data
- Kernel selection (RBF) for handling non-linear classification boundaries
- Evaluating classifiers using precision, recall, F1-score, and confusion matrices

## 🚀 How to Run
1. Open the `.ipynb` file in Google Colab
2. Run all cells (**Runtime → Run all**)
3. View accuracy, classification report, and confusion matrix directly in the notebook output

## 🔗 About This Internship
This task is part of my **Machine Learning Internship at SkillCraft Technology**.

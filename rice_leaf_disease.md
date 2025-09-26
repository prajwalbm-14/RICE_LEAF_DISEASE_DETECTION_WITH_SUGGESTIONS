# Rice Leaf Disease Detection

## 📌 Project Overview
This project focuses on detecting rice leaf diseases using deep learning (CNN models).  
The main objective is to classify rice leaf images into three categories:
- **Leaf Smut**
- **Brown Spot**
- **Bacterial Leaf Blight**

Early detection of these diseases is crucial for supporting farmers and improving crop yield.

## 🚀 Features
- Built multiple CNN architectures including LeNet, VGG, ResNet, MobileNetV1, DenseNet, InceptionV3, Xception, and a Custom CNN.
- Achieved **94.4% test accuracy** with **MobileNetV1** (best-performing model).
- Implemented data augmentation for better generalization.
- Visualized dataset characteristics (class distribution, image sizes, aspect ratios).
- Model comparison with accuracy/loss curves and performance bar charts.
- Disease localization with contour detection and GradCAM visualization.
- Provided disease-specific **symptoms, causes, preventive measures, and treatments**.

## 🗂️ Dataset
- Images of rice leaves categorized into three classes: Leaf Smut, Brown Spot, and Bacterial Leaf Blight.
- Preprocessed by resizing to 224x224, normalization, and augmentation.

## ⚙️ Tech Stack
- **Python 3**
- **TensorFlow / Keras**
- **NumPy, Pandas**
- **Matplotlib, Seaborn**
- **OpenCV, PIL**

## 📊 Results
- Best model: **MobileNetV1**
- Test Accuracy: **0.944**
- Clear visualization of predictions with disease marking and suggestions.

## 📌 Project Workflow
1. Import libraries and configure dataset paths.
2. Perform dataset analysis (distribution, image sizes, samples).
3. Preprocess and augment data.
4. Train multiple CNN and transfer learning models.
5. Compare model results with graphs and accuracy tables.
6. Save all models and select the best one for deployment.
7. Predict and visualize results on test images.
8. Provide disease-specific information and recommendations.
9. Summarize challenges, solutions, and future work.

## ⚠️ Challenges Faced
- Small dataset size (120 images) → solved using data augmentation.
- Risk of overfitting → reduced by dropout, transfer learning, and early stopping.
- Computational resource limits → optimized with pre-trained models and efficient training.

## ✅ Future Scope
- Collect larger and more diverse datasets.
- Expand classification to more rice diseases.
- Experiment with ensemble methods.
- Deploy as a real-time mobile application for farmers.

## 📂 Project Structure
```
Project_Rice_Leaf_Disease_Final_With_Suggestions.ipynb   # Main notebook with full pipeline
best_rice_leaf_model.h5                                  # Saved best model (MobileNetV1)
README.md                                                # Project documentation
```

## 🙏 Acknowledgements
Special thanks to **Datamites team and mentors** for their valuable guidance.

---

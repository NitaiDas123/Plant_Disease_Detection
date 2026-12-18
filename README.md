# **Smart Agriculture – Plant Disease Detection**

## **Project Overview**

This project detects plant diseases from leaf images using image processing and a Convolutional Neural Network (CNN). It classifies 15 healthy and diseased categories of bell pepper, potato and tomato plants.

## **Technologies Used**

Python, Google Colab, TensorFlow, Keras, OpenCV, NumPy, Pandas, Scikit-learn and Matplotlib.

## **Dataset**

[PlantVillage Dataset](https://www.kaggle.com/datasets/emmarex/plantdisease?utm_source=chatgpt.com)

## **Project Workflow**

1. Dataset collection
2. Image preprocessing
3. HSV colour segmentation
4. RGB and GLCM feature extraction
5. CNN model training
6. Model evaluation
7. Disease prediction

## **Model Performance**

| Evaluation Metric    | Result    |
| -------------------- | --------- |
| Test Accuracy        | **89.1%** |
| Test Loss            | 0.3238    |
| Macro Precision      | 88%       |
| Macro Recall         | 86%       |
| Macro F1-Score       | 87%       |
| Weighted F1-Score    | 89%       |
| Test Images          | 6,192     |
| Total Classes        | 15        |
| Trainable Parameters | 111,695   |

## **How to Run**

1. Download the `.ipynb` file.
2. Open it in Google Colab.
3. Configure the dataset.
4. Run all cells.
5. Upload a leaf image for prediction.

## **Conclusion**

The CNN model achieved 89.1% accuracy, demonstrating the potential of image processing and deep learning for plant disease detection and smart agriculture.

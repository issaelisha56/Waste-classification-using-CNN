# Waste-classification-using-CNN
# Waste Classification Using Convolutional Neural Networks (CNN)

## What It Does
This project develops a Convolutional Neural Network (CNN) from scratch using TensorFlow to classify waste images into 10 categories. The goal is to explore deep learning for automated waste identification and support improved waste sorting and recycling.

The model was developed without transfer learning or pretrained architectures.

## Tools
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
- Jupyter Notebook

## Data
- **Dataset:** Waste image classification dataset.
- **Total images:** 12,260
- **Image dimensions:** 256 × 256 pixels
- **Number of classes:** 10
- **Training images:** 8,582
- **Validation images:** 1,839
- **Testing images:** 1,839
- **Source:** [https://www.kaggle.com/datasets/asdasdasasdas/garbage-classification]

The images were standardized to 256 × 256 pixels before model training.

## Results

The initial CNN experiment achieved approximately **58.08% accuracy**.

A subsequent augmented CNN experiment achieved approximately **51–53% accuracy after 20 epochs**.

Key observations:
- The CNN learned useful visual patterns from waste images.
- Data augmentation influenced model performance and generalization.
- Training and validation curves provided insights into model learning behaviour.
- Building a CNN from scratch helped develop practical understanding of convolutional neural networks and image classification.

**Key lesson:** CNN performance depends on dataset quality, architecture design, preprocessing, and appropriate augmentation strategies.

## How to Run

1. Open the project notebook in Google Colab.
2. Upload or connect the waste classification dataset.
3. Configure the dataset paths.
4. Run all notebook cells in sequential order.
5. Monitor training and validation performance.
6. Evaluate the trained model on the testing dataset.



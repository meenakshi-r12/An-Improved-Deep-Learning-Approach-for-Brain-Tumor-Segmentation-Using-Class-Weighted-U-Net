# An Improved Deep Learning Approach for Brain Tumor Segmentation Using Class-Weighted U-Net

## Project Overview
This project focuses on brain tumor segmentation using deep learning techniques. A U-Net architecture is implemented to segment tumor regions from MRI images. Class weighting is incorporated into the loss function to address the imbalance between tumor and non-tumor pixels.

## Objectives
- To perform brain tumor segmentation using MRI images.
- To implement a baseline U-Net model.
- To investigate class-weighted learning for handling class imbalance.
- To evaluate segmentation performance using standard metrics.

## Methodology
1. MRI dataset preparation and preprocessing.
2. Implementation of the U-Net architecture.
3. Training using Binary Cross-Entropy and Dice-based loss.
4. Implementation of class-weighted U-Net.
5. Evaluation using Dice score, IoU, Precision, Recall and Accuracy.

## Dataset
BraTS 2020 brain MRI dataset.

Dataset source: https://www.kaggle.com/datasets/awsaf49/brats2020-training-data

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Jupyter Notebook
- Kaggle

## Project Structure
```text
Brain-Tumor-Segmentation/
├── README.md
├── LICENSE
├── requirements.txt
└── brain_tumor_segmentation.ipynb
```

## Model Performance Comparison

| Metric | Baseline U-Net | Class-Weighted U-Net |
|---|---:|---:|
| Dice Score | 0.8513 | **0.8985** |
| IoU | 0.7411 | **0.8156** |
| Precision | 0.8614 | **0.8988** |
| Recall | 0.8414 | **0.8981** |
| Accuracy | 0.9966 | **0.9976** |

The latest evaluation shows improved segmentation performance
with the Class-Weighted U-Net compared with the Baseline U-Net.

## Conclusion
The project implements and evaluates baseline and class-weighted U-Net models for brain tumor segmentation. The experimental results provide a comparison of their segmentation performance and demonstrate the investigation of class weighting for imbalanced MRI segmentation data.

## Author
Meenakshi R  
Department of Information Technology  
Saveetha Engineering College, Chennai, India

## Guide
Dr. S. Thiruvunakkarasu  
Saveetha Engineering College

## License
This project is licensed under the MIT License. See the LICENSE file for details.

## Research Paper

The research paper associated with this project is available here:

[View Research Paper](<An Improved Deep Learning Approach for Brain Tumor Segmentation Using Class-Weighted U-Net.pdf>)
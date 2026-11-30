---
title: Diabetic retinopathy classification
order: 10
image: projects/diabetic-retinopathy.svg
---
Diabetic retinopathy is an eye disease caused by diabetes that can be detected in fundus images, which are photographs of the back of the eye. In this project, I built a 5-class retinal disease severity classifier using fundus images spanning the range from No DR to Proliferative DR.

The main challenge was the data, which is highly imbalanced across the five classes. I built machine learning pipelines that handle this imbalance and used data augmentation to significantly improve classification performance.

On the modelling side, I developed custom CNNs and transfer learning models, such as ResNet, and analyzed overfitting and the limitations of the data. I also benchmarked the deep learning approaches against classical models such as SVMs and Random Forests.

_Tools:_ Python, PyTorch, Scikit-learn, CNNs, transfer learning. _Date:_ October 2025.

_Links:_ [code](https://github.com/SaleemIbrahim1212/Retinal-Fundus-Prediction).

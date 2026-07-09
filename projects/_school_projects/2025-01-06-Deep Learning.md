---
layout: post
title: Few-Shot Learning With Siamese Networks
subtitle: A Deep Learning Project
tags: [Machine Learning, Python, Pytorch, Neural Networks, Deep Learning, Siamese Networks, Few-Shot Learning]
thumbnail-img: /assets/img/few-shot_learning.jpg
comments: true
---

For the course **“Deep Learning”** at Vrije Universiteit Brussel, the project focused on applying **Siamese networks** for **few-shot image recognition** using the mini-ImageNet dataset. The main objective was to build and evaluate custom models trained with contrastive and triplet loss, and to compare their performance with a pretrained ResNet-18 baseline.  

This post is a distilled version of my project report for the course.

## Motivation

Traditional deep learning methods rely heavily on large labeled datasets, something not always feasible in the real world. Few-shot learning addresses this limitation by teaching models to learn similarity functions rather than relying solely on classification.  

Siamese networks are a natural fit for this paradigm. They consist of two identical sub-networks that share parameters and learn an embedding space where similar images are close together and dissimilar images are far apart. This enables the model to compare a new query image to a small support set and determine the most similar class.

![Variable Correlations](/assets/img/few-shot_learning.jpg)
***Goal:** Given a novel query image and a support set of images, predict the class of the query by similarity comparison. Image from [[1]](#1)*

## Dataset

We used the **mini-ImageNet** dataset, a subset of the original ImageNet benchmark.  
- **Total images:** 60,000 (224×224 px)  
- **Classes:** 100  
- **Split:** 50,000 training / 10,000 test  

This dataset is widely used in few-shot learning research and provides a solid ground for comparison with existing methods.

## Architecture

We built **two custom Siamese network architectures** and compared them to a **baseline model** based on a pretrained ResNet-18.

### 1. Custom Contrastive Models
- **Embedding backbone:** Custom CNN and ResNet-inspired residual blocks.  
- **Loss function:** Contrastive loss.  
- **Distance metric:** Cosine similarity.  

![Siamese Network Architectures](/assets/img/DL_architecture1.png)

*Architecture for contrastive siamese model*

### 2. Custom Triplet Models
- Built two CNN-based models (with and without residual blocks).  
- **Loss function:** Triplet loss implemented from scratch.  
- Used anchor-positive-negative image triplets to enforce structured embedding spaces.

### 3. Baseline: ResNet-18
- Used pretrained weights from Places365.  
- Replaced the final classification head with custom layers.  
- Fine-tuned the embeddings with contrastive and triplet loss.
 
 *The pretrained backbone provided stronger and more stable features, allowing for better similarity learning compared to training from scratch.*

## Evaluation Protocol

We evaluated our models on multiple **5-way k-shot** settings:

| Scenario | k-shot values used |
|----------|--------------------|
| 5-way    | 1, 4, 8, 16        |

For each scenario:
- 20 random query images from the test set.
- Computed cosine similarity with all support images.
- Calculated:
  - **Top-1 accuracy**
  - **Top-5 accuracy**
  - **Mean Average Precision (mAP)**

---

## Results (5-way 1-shot only for brevity)

| Model                       | mAP | Top-1 | Top-5 |
|-----------------------------|--------------------|-------|-------|
| Custom Siamese (contrastive) | 0.879              | 0.40  | 1.00  |
| Custom Siamese (triplet)     | 0.800              | 0.20  | 1.00  |
| ResNet-18 (contrastive)      | 0.905              | 0.65  | 1.00  |
| ResNet-18 (triplet)          | 0.800              | 0.70  | 1.00  |

- Contrastive learning slightly outperformed triplet learning in mAP.
- The ResNet-18 baseline consistently outperformed custom models in all metrics.
- Increasing the number of support images (higher *k*) improved Top-1 accuracy, though mAP decreased slightly due to class confusion.

### PCA (Contrastive loss only)
![Sample Images PCA](/assets/img/PCA_Siamese.png) ![alt text](/assets/img/PCA_Siamese_Plot.png)

*Two sample classes and their PCA plot for 100 images, Image 1 and Image 2 correspond to the ones shown on the first figure*

## Discussion

- Pretrained backbones (like ResNet) provide a huge performance boost in few-shot learning due to strong feature extraction capabilities.
- Custom models struggled more with generalization due to fewer parameters and lack of prior knowledge.
- Triplet loss required more careful tuning and was less stable in training than contrastive loss.

> **Key Insight:** For practical few-shot tasks, fine-tuning a pretrained backbone is more efficient and effective than training custom models from scratch.

## Conclusion

Siamese networks offer a powerful way to tackle few-shot learning problems.  
In our experiments:
- Contrastive loss was more robust than triplet loss.  
- ResNet-18 as a backbone achieved the best overall performance.  
- Visualization of embeddings clearly showed class separation improvements after training.

While custom models can be useful for experimentation and understanding, **leveraging pretrained networks is currently the more effective approach** for few-shot learning.

## References

<a id="1">[1]</a>  
[Wangshusen/DeepLearning](https://github.com/wangshusen/DeepLearning) Wang, S. (Original work published 2019)

---

*Project by Pierrette Atikpo, Paul Gogl, and Ward Van den Bossche (Vrije Universiteit Brussel)*  
*Deep Learning Course Project — January 2025*
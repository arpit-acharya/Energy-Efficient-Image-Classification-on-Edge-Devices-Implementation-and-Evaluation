# Abstract

## Energy-efficient Image Classification on Edge Devices: Implementation and Evaluation

Image classification is a fundamental computer vision task in which a machine learning model assigns a class or label to an input image. It is widely used in applications such as object recognition, medical diagnosis, biometric identification, autonomous vehicles, surveillance, healthcare, and Internet of Things (IoT) systems.

This work investigates the deployment of deep learning-based image classification on resource-constrained edge devices using an NVIDIA Jetson TX1 GPU-enabled development board. By leveraging GPU acceleration, convolutional neural networks (CNNs) can perform efficient feature extraction and inference directly on the edge, reducing latency while eliminating the need for continuous cloud connectivity.

The proposed implementation demonstrates both binary image classification (Cats vs. Dogs) and multi-class image classification using the CIFAR-10 benchmark dataset. Various training parameters, including epochs, kernel size, data augmentation, and dropout, were evaluated to study their impact on classification accuracy and model generalization.

The results demonstrate that GPU-accelerated edge computing provides an effective platform for deploying deep learning models in real-time applications while maintaining energy efficiency and low inference latency. This study highlights the practicality of combining edge computing with modern deep learning techniques for intelligent vision systems.

---

## Keywords

- Edge AI
- Computer Vision
- Deep Learning
- Convolutional Neural Networks (CNN)
- NVIDIA Jetson TX1
- GPU Computing
- Image Classification
- CIFAR-10
- Edge Computing

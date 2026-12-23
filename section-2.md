# Section 2 – Image Classification and Object Detection
**Author:** 邱宥臻

**Student ID:** 1130425

---

## 1. Introduction and Technical Explanation

### Image Classification

Image classification uses AI to identify the category of an image. For example, it can classify an image as a cat, a dog, or a car. [4]

CNN (Convolutional Neural Network) extracts image features such as edges, shapes, and textures. ResNet is a well-known CNN model. [1]

ViT (Vision Transformer) divides an image into small patches and uses a Transformer to analyze them. [3]

### Object Detection

Object detection identifies objects and finds their locations in an image. It uses bounding boxes to mark the objects.

YOLO (You Only Look Once) is an object detection model that can detect multiple objects quickly. [2]

### Main Difference

Image classification answers "What is in the image?"

Object detection answers "What objects are in the image, and where are they?"


## 2. Technical Illustration

![Image Classification vs Object Detection](classification-detection.jpg)

*Figure 1. Comparison of image classification and object detection.*

Both methods extract features from an input image.

Image classification predicts the image category, while object detection identifies objects and their locations using bounding boxes.

The confidence scores are illustrative examples, not actual model results.

Source: Illustration prepared using Goodnotes with AI assistance, based on References [1], [2], [3], and [4].



## 3. Technical Comparison

| Feature | Image Classification | Object Detection |
|---|---|---|
| Purpose | Identify image categories | Identify and locate objects |
| Output | Class labels and scores | Class labels, scores and bounding boxes |
| Object location | No | Yes |
| Training labels | Image-level labels | Object labels and bounding boxes |
| Representative models | ResNet, ViT | YOLO |
| Application | Flower recognition | Traffic monitoring |

Image classification is useful when we only need to know the image category. Object detection is useful when we also need to know the locations of objects.

Source: References [1], [2], [3], and [4].




## 4. Real-World Applications

### Application 1 – Plant Disease Identification

Image classification can help identify plant diseases from leaf images.

A study in 2016 used 54,306 leaf images to train CNN models to identify plant species and diseases. [5]

![Plant Disease Classification](plant-disease.webp)

*Figure 2. Examples of healthy and diseased plant leaves.*

Source: [Mohanty et al. (2016), Figure 1](https://doi.org/10.3389/fpls.2016.01419), CC BY.

### Application 2 – Traffic Monitoring

Object detection can identify cars, buses, and pedestrians in traffic camera videos.

YOLO uses bounding boxes to show the locations of objects. By combining object detection with object tracking, the system can count vehicles and help monitor traffic. [6]

[View YOLO Traffic Monitoring Demonstration](https://www.ultralytics.com/blog/automating-traffic-incident-management-with-ultralytics-yolo26)




## 5. Curated Learning Resources

### Resource 1 – ResNet

- Title: Deep Residual Learning for Image Recognition
- Author / Organization: Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun
- Type and Year: Conference Paper, CVPR 2016
- DOI / URL: [Paper](https://doi.org/10.1109/CVPR.2016.90)
- Supported Concept: CNN and image classification.
- Learning Value: Helps readers understand how residual connections support the training of deep neural networks.

### Resource 2 – YOLO

- Title: You Only Look Once: Unified, Real-Time Object Detection
- Author / Organization: Joseph Redmon, Santosh Divvala, Ross Girshick, and Ali Farhadi
- Type and Year: Conference Paper, CVPR 2016
- DOI / URL: [Paper](https://doi.org/10.1109/CVPR.2016.91)
- Supported Concept: Object detection and bounding boxes.
- Learning Value: Explains how YOLO predicts object classes and locations using a single network.

### Resource 3 – Vision Transformer

- Title: An Image Is Worth 16x16 Words: Transformers for Image Recognition at Scale
- Author / Organization: Alexey Dosovitskiy et al.
- Type and Year: Conference Paper, ICLR 2021
- DOI / URL: [Paper](https://research.google/pubs/an-image-is-worth-16x16-words-transformers-for-image-recognition-at-scale/)
- Supported Concept: Vision Transformer and image patches.
- Learning Value: Shows how Transformers can recognize images without using a traditional CNN architecture.

### Resource 4 – TensorFlow

- Title: Image Classification
- Author / Organization: TensorFlow
- Type and Year: Official Tutorial, updated in 2026
- DOI / URL: [Tutorial](https://www.tensorflow.org/tutorials/images/classification)
- Supported Concept: Image classification and model training.
- Learning Value: Provides a simple example of flower image classification.

### Resource 5 – Plant Disease Detection

- Title: Using Deep Learning for Image-Based Plant Disease Detection
- Author / Organization: Sharada P. Mohanty, David P. Hughes, and Marcel Salathé
- Type and Year: Journal Paper, 2016
- DOI / URL: [Paper](https://doi.org/10.3389/fpls.2016.01419)
- Supported Concept: Image classification in agriculture.
- Learning Value: Shows how CNN models can identify plant diseases from leaf images.

### Resource 6 – Ultralytics

- Title: Object Counting using Ultralytics YOLO26
- Author / Organization: Ultralytics
- Type and Year: Official Technical Documentation, continuously updated
- DOI / URL: [Documentation](https://docs.ultralytics.com/guides/object-counting/)
- Supported Concept: Object detection, tracking, and counting.
- Learning Value: Explains how object detection and tracking can be used to count objects in videos.



## 6. Related Learning Modules

### [Section 1 – Fundamentals of Multimedia AI](section-1.md)

Image classification and object detection use machine learning and deep learning. Section 1 explains the basic concepts of AI, model training, and datasets.

### [Section 3 – Image Segmentation and Visual Understanding](section-3.md)

Object detection uses bounding boxes to locate objects. Image segmentation provides more detailed information by identifying pixels that belong to objects or classes.


## 7. Learning Reflection

Through this project, I learned the differences between image classification and object detection. Image classification identifies the category of an image, while object detection also finds the locations of objects.

I also learned about different AI models, such as ResNet, ViT, and YOLO. Drawing the technical illustration in Goodnotes helped me understand the differences between their outputs.

One limitation is that AI models may make incorrect predictions when the input images are very different from the training images.

From the YOLO paper [2], I learned that object detection can predict bounding boxes and class probabilities using a single neural network.

This project helped me understand how AI can be used in real-world applications, such as plant disease identification and traffic monitoring.



## 8. AI and Source Use

ChatGPT was used to help explain technical concepts, organize the content, find learning resources, draft English text, and suggest the diagram layout.

The technical illustration was prepared using Goodnotes with AI assistance.

Academic papers and official documentation are used as technical references. AI-generated content is not used as an authoritative source.

---

[← Previous: Section 1](section-1.md) |
[← Back to Homepage](https://cindywang313.github.io/multimedia-ai-learning-hub/) |
[Next: Section 3 →](section-3.md)


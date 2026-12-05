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

### Resource 1

- Title:
- Author / Organization:
- Type and Year:
- DOI / URL:
- Supported Concept:
- Learning Value:

### Resource 2

(To be completed)

### Resource 3

(To be completed)

### Resource 4

(To be completed)

### Resource 5

(To be completed)

## 6. Related Learning Modules

- [Fundamentals of Multimedia AI](section-1.md)
- [Image Segmentation and Visual Understanding](section-3.md)

(Explain the conceptual relationships.)

## 7. Learning Reflection

(To be completed)

## 8. AI and Source Use

(To be completed)

---

[← Previous: Section 1](section-1.md) |
[Back to Homepage](README.md) |
[Next: Section 3 →](section-3.md)


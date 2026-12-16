
# Section 3 – Image Segmentation and Visual Understanding

**Author:** 王睿帆

**Student ID:** 1123715

---

## 1. Introduction and Technical Explanation

### From Boxes to Pixel Masks

Object detection locates objects with bounding boxes. A box is only approximate: it includes background pixels, and boxes of overlapping objects overlap too. Image segmentation asks a finer question: which pixels belong to what? Its output, a pixel mask, lets a system both understand a scene and edit selected regions of an image or video.

### Pixel-Level Prediction

A segmentation model predicts a label for every pixel, so an H×W image produces an H×W label map instead of one class label or a list of boxes. Fully Convolutional Networks (FCN) converted classification networks such as AlexNet, VGG, and GoogLeNet into fully convolutional networks, using upsampling and a skip architecture to combine coarse semantic information with fine spatial detail [1].

### Semantic, Instance, and Panoptic Segmentation

Semantic segmentation assigns a class such as road or car to each pixel, so two touching cars merge into one "car" region. Instance segmentation also separates individual objects (car 1, car 2); Mask R-CNN does this by adding a mask branch to an object detector [2]. Panoptic segmentation combines both: every pixel gets one class label, and countable "things" such as cars also get an instance ID, while "stuff" such as road and sky is labeled by class only [3].

### Pretrained Segmentation Models

Pretrained models make segmentation usable without training from the beginning. The Segment Anything Model (SAM) is promptable: a clicked point or a drawn box returns a mask. It was trained on over 1 billion masks from 11 million images, but its masks carry no class names [4]. TensorFlow's tutorial shows a pretrained encoder reused for pixel-wise segmentation [7].

## 2. Technical Illustration

### Segmentation Output Diagram

![Figure 1](image%20segmentation.png)

Figure 1. Comparison of (a) object detection, (b) semantic segmentation, (c) instance segmentation, and (d) panoptic segmentation.

In (a), bounding boxes locate objects but also include background pixels.

In (b), both cars share the same color because they belong to the same class. The zoomed grid shows that each pixel has a class label.

In (c), the two cars have different colors because they are treated as separate instances.

In (d), panoptic segmentation combines semantic and instance segmentation. It distinguishes individual cars and people while also labeling background regions such as roads, vegetation, and sky.

This is a conceptual illustration, not actual model output.

Source: Adapted from the author's original Goodnotes illustration with AI assistance, based on References [1], [2], and [3].

## 3. Technical Comparison

### Image Segmentation Method Comparison

| Feature | Semantic Segmentation | Instance Segmentation | Panoptic Segmentation |
|---|---|---|---|
| Main question | Which class does each pixel belong to? | Which object does each pixel belong to? | Which class and which object does every pixel belong to? |
| Output | One class label per pixel | One mask and class label per detected object | One class label per pixel, plus an instance ID for "things" |
| Separates touching objects of the same class? | No | Yes | Yes (for "things") |
| Labels background "stuff" (road, sky)? | Yes | No (countable objects only) | Yes |
| Representative method | FCN [1] | Mask R-CNN [2] | Task and baselines defined in [3] |
| Typical metric | Mean IoU (mIoU) [1] | Mask AP [2] | Panoptic Quality (PQ) [3] |

*Table 1. Compiled from References [1]–[4].*

Note: SAM [4] is not a fourth type of segmentation task. It is a promptable model that outputs class-agnostic masks: it outlines a region without naming its class.


## 4. Real-World Applications

### Application 1 – Urban Scene Understanding (Cityscapes)

Driving research needs to know where the road ends and where each pedestrian is. The Cityscapes dataset provides street scenes from 50 cities, with 5,000 finely and 20,000 coarsely annotated images [5]. It is a widely used benchmark for semantic and instance segmentation, not a deployed self-driving system.

### Application 2 – Background Blur and Replacement in Google Meet

Video calls show masks being used to edit media. Google Meet separates the person from the background in each frame and uses the mask to blur or replace the background. Because this runs in the web browser with MediaPipe and WebAssembly, the model must be light enough for real-time video [6].
## 5. Curated Learning Resources

### Resource 1 – FCN

- Title: Fully Convolutional Networks for Semantic Segmentation
- Author / Organization: Jonathan Long, Evan Shelhamer, and Trevor Darrell (UC Berkeley)
- Type and Year: Conference Paper, CVPR 2015
- DOI / URL: https://doi.org/10.1109/CVPR.2015.7298965
- Supported Concept: Semantic segmentation and pixel-level prediction.
- Learning Value: Shows how classification networks can be turned into networks that output a label for every pixel.

### Resource 2 – Mask R-CNN

- Title: Mask R-CNN
- Author / Organization: Kaiming He, Georgia Gkioxari, Piotr Dollár, and Ross Girshick (Facebook AI Research)
- Type and Year: Conference Paper, ICCV 2017
- DOI / URL: https://doi.org/10.1109/ICCV.2017.322
- Supported Concept: Instance segmentation and the link between object detection and segmentation.
- Learning Value: Explains how a mask branch and RoIAlign extend an object detector to predict a pixel mask for each object.

### Resource 3 – Panoptic Segmentation

- Title: Panoptic Segmentation
- Author / Organization: Alexander Kirillov, Kaiming He, Ross Girshick, Carsten Rother, and Piotr Dollár
- Type and Year: Conference Paper, CVPR 2019
- DOI / URL: https://doi.org/10.1109/CVPR.2019.00963
- Supported Concept: "Stuff" and "things", panoptic segmentation, and the Panoptic Quality (PQ) metric.
- Learning Value: Clearly defines how semantic and instance segmentation are combined into one task.

### Resource 4 – Segment Anything (SAM)

- Title: Segment Anything
- Author / Organization: Alexander Kirillov et al., Meta AI
- Type and Year: Conference Paper with official code and online demo, ICCV 2023
- DOI / URL: https://doi.org/10.1109/ICCV51070.2023.00371 (Code: https://github.com/facebookresearch/segment-anything; Demo: https://segment-anything.com)
- Supported Concept: Pretrained segmentation models and promptable segmentation.
- Learning Value: The online demo shows how a click or a box produces a mask, and the paper explains the SA-1B dataset.

### Resource 5 – Cityscapes

- Title: The Cityscapes Dataset for Semantic Urban Scene Understanding
- Author / Organization: Marius Cordts et al.
- Type and Year: Conference Paper and Benchmark Dataset, CVPR 2016
- DOI / URL: https://doi.org/10.1109/CVPR.2016.350
- Supported Concept: Pixel-level annotation for urban scene understanding.
- Learning Value: Shows how a segmentation benchmark is built and why street scenes need pixel-level labels.

### Resource 6 – Google Meet Background Features
- Title: Background Features in Google Meet, Powered by Web ML
- Author / Organization: Google Research
- Type and Year: Official Technical Blog Post, 2020
- DOI / URL: https://research.google/blog/background-features-in-google-meet-powered-by-web-ml/
- Supported Concept: Real-time person segmentation in a multimedia application.
- Learning Value: Explains how a segmentation mask is used to blur or replace a video background directly in the browser.

### Resource 7 – TensorFlow Image Segmentation Tutorial
- Title: Image segmentation
- Author / Organization: TensorFlow
- Type and Year: Official Technical Tutorial, online documentation
- DOI / URL: https://www.tensorflow.org/tutorials/images/segmentation
- Supported Concept: Pixel-wise masks and reusing a pretrained encoder (MobileNetV2) for segmentation.
- Learning Value: Gives a step-by-step example in which every pixel of a pet image is labeled as pet, border, or background.

## 6. Related Learning Modules

- [Image Classification and Object Detection](section-2.md)
  Mask R-CNN extends the Faster R-CNN detector and can use a ResNet backbone, the classification network introduced in Section 2 [2]. Boxes give approximate locations; masks give exact shapes.
- [Applications, Evaluation, and Limitations](section-6.md)
Background pixels often dominate an image, so overlap-based metrics such as IoU, mask AP, and PQ are preferred to simple pixel accuracy [1]–[3]. Section 6 discusses these metrics and limitations such as annotation cost, differences between training and real-world scenes, and privacy in video.

## 7. Learning Reflection

Through this project, I learned the differences between semantic segmentation and instance segmentation. Semantic segmentation assigns a class label to every pixel, while instance segmentation also separates individual objects of the same class.

I also learned about key segmentation models, including FCN, Mask R-CNN, and SAM. Drawing the illustration in Goodnotes helped me see how two touching cars merge in semantic segmentation but stay separate in instance segmentation.

One common misconception is that SAM knows what object it segments; in fact, it outputs class-agnostic masks without class names [4].

From the Mask R-CNN paper [2], I verified that it adds a parallel mask branch to Faster R-CNN and uses RoIAlign to avoid coordinate rounding and keep masks pixel-aligned.

This project helped me understand how segmentation supports real-world applications, such as urban scene benchmarks and real-time background replacement in Google Meet.

## 8. AI and Source Use

ChatGPT was used to assist with page organization, technical explanations, resource identification, and English writing. All references, DOIs, URLs, and technical information were verified against original research papers and official documentation. Figure 1 was independently created by the author using Goodnotes. 

---

---

[← Previous: Section 2](section-2.md) |
[Back to Homepage](README.md) |
[Next: Section 4 →](section-4.md)

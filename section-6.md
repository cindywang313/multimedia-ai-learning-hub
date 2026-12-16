
# Section 6 – Applications, Evaluation, and Limitations

**Author:** 陳妤恩

**Student ID:** 1120365

---

## 1. Introduction and Technical Explanation

- Accuracy and Task-Specific Evaluation Metrics:
  AI performance must be evaluated using appropriate metrics based on the specific task. Accuracy measures the proportion of correct predictions among all predictions, while Precision, Recall, and F1-score provide additional information about classification performance. For object detection and image segmentation, IoU and mAP are commonly used to evaluate localization and prediction quality. Speech recognition systems use Word Error Rate (WER) to measure transcription errors. Therefore, a single metric cannot fully represent the performance of every multimedia AI system.
  (https://scikit-learn.org/stable/modules/model_evaluation.html)
  
- Robustness:
  Robustness refers to the ability of an AI system to maintain reliable performance under different conditions. Multimedia AI systems may encounter changes in lighting, image quality, background noise, accents, or unexpected input data. These environmental changes can affect the accuracy of image recognition, object detection, and speech recognition. To improve robustness, AI systems should be tested under various conditions rather than only using ideal testing environments. Continuous monitoring and additional testing can help identify performance problems after deployment.
  (https://www.nist.gov/itl/ai-risk-management-framework)
  
- AI Bias:
  AI bias occurs when an AI system produces unfair or unequal results for different groups of people. One possible cause is an unbalanced or unrepresentative training dataset, which may cause the model to perform better for some groups than others. For example, facial recognition systems may show different error rates across demographic groups. Bias can affect image recognition, speech recognition, and other AI applications. To reduce bias, developers should use diverse datasets, evaluate model performance across different groups, and regularly review potential unfair outcomes.
  (https://doi.org/10.6028/NIST.SP.1270)
  (https://pages.nist.gov/frvt/html/frvt_demographics.html)
  
- Privacy:
  Privacy is an important concern when AI systems collect, process, and store personal information. Multimedia AI applications may use facial images, voice recordings, videos, and other sensitive data for training or prediction. If personal information is collected or processed without appropriate protection, it may lead to data leakage, unauthorized access, or misuse. Developers should apply data protection measures, limit unnecessary data collection, and obtain appropriate consent when required. Privacy protection should be considered throughout the development and deployment of AI systems.
  (https://ico.org.uk/media/for-organizations/documents/4022261/how-to-use-ai-and-personal-data.pdf)
  (https://www.nist.gov/itl/ai-risk-management-framework)
  
- Copyright:
  Copyright is an important legal issue in multimedia AI, especially in generative AI applications. AI models may be trained using images, videos, music, and written materials that are protected by copyright. This raises questions about whether copyrighted materials can be used for AI training and who owns the copyright of AI-generated content. The legal treatment of AI-generated works and training data may vary across countries and jurisdictions. Developers and users should consider licensing requirements, copyright permissions, and intellectual property risks when using AI-generated or training materials.
  (https://www.wipo.int/publications/en/details.jsp?id=4713&plang=EN&)
  (https://copyright.gov/AI/)
  
- Real-World Deployments:
  Real-world deployment refers to the use of AI systems in practical environments rather than only in research or testing environments. Multimedia AI is widely applied in areas such as autonomous driving, medical imaging, facial recognition, voice assistants, and automatic speech transcription. Before deployment, AI systems should be tested to evaluate their accuracy, reliability, safety, and potential risks. After deployment, continuous monitoring is also necessary because real-world conditions may change and unexpected problems may occur. Successful deployment requires not only good model performance but also appropriate data protection, human oversight, and risk management.
  (https://www.nist.gov/itl/ai-risk-management-framework)
  (https://www.nist.gov/publications/challenges-monitoring-deployed-ai-systems-center-ai-standards-and-innovation)
  
- AI Failure Cases:
  AI failure cases refer to situations in which an AI system produces incorrect, unreliable, or unexpected results. For example, image recognition systems may misclassify objects when images contain unusual lighting, visual noise, or adversarial modifications. Speech recognition systems may also produce incorrect transcripts when recordings contain background noise or unfamiliar accents. These failures may result from limitations in training data, model design, or unexpected input conditions. To reduce failures, AI systems should undergo extensive testing, robustness evaluation, and continuous monitoring, with human intervention when necessary.
  (https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-2e2025.pdf)
  (https://pages.nist.gov/frvt/html/frvt_demographics.html)


## 2. Technical Illustration

### Multimedia AI Evaluation Workflow

The following workflow illustrates the main stages of a multimedia AI system, from input data to evaluation and improvement.

<img src="mermaid-diagram-2026-12-16-084838.png"
     alt="Multimedia AI Evaluation Workflow"
     style="width:100%; max-width:800px; height:auto;">
## 3. Technical Comparison

### Task-Specific Evaluation Metrics Comparison

Different AI tasks require different evaluation metrics to measure their performance. The following table compares commonly used evaluation metrics for different AI applications.

| AI Task | Evaluation Metrics | Purpose |
|---|---|---|
| Image Classification | Accuracy, Precision, Recall, F1-score | Measure classification performance |
| Object Detection | IoU, mAP | Measure object localization and detection performance |
| Image Segmentation | IoU, Dice Score | Measure pixel-level segmentation accuracy |
| Speech Recognition | WER, CER | Measure transcription errors |
| Audio Classification | Accuracy, F1-score | Measure sound classification performance |
| Image Generation | FID, CLIPScore | Evaluate image quality and text-image alignment |

## 4. Real-World Applications

### Application 1: Autonomous Driving

**Real-world Example: Waymo**

**AI Technology:**
- Computer Vision
- Object Detection
- Sensor Fusion
- Machine Learning

**Application:**

Waymo uses AI and multiple sensors, including cameras, LiDAR, and radar, to understand the surrounding environment.

Object detection helps identify pedestrians, vehicles, and traffic signs. Sensor fusion combines information from different sensors to support real-time driving decisions.

**Advantages:**
- Reduces the need for human drivers.
- Provides real-time environmental perception.
- Helps improve driving efficiency and road safety.

**Limitations:**
- Complex road conditions may challenge the perception system.
- Sensor performance may be affected by environmental conditions.
- Unusual traffic situations may require more advanced decision-making.

**References:**
- Waymo Driver: (https://waymo.com/waymo-driver/)
- Waymo Safety Research: (https://waymo.com/safety/research/)
### Application 2: Speech Recognition

**Real-world Example: Google Meet**

**AI Technology:**
- Speech Recognition
- Natural Language Processing (NLP)
- Automatic Speech-to-Text

**Application:**

Google Meet uses speech recognition technology to convert spoken language into text in real time.

This feature provides live captions during online meetings and helps users understand conversations more easily.

**Advantages:**
- Helps people with hearing difficulties follow conversations.
- Makes online meetings easier to understand.
- Supports multiple languages.

**Limitations:**
- Background noise may affect recognition accuracy.
- Different accents and speaking speeds may cause transcription errors.
- Technical terms and unclear pronunciation may be difficult to recognize correctly.

**Evaluation Metrics:**
- Word Error Rate (WER)
- Character Error Rate (CER)

**References:**
- Google Meet Live Captions:
  (https://support.google.com/meet/answer/15077804)
- Google Meet Accessibility:
  (https://support.google.com/meet/answer/16175468)
## 5. Curated Learning Resources

### Resource 1— Classification Evaluation

- Title:Model Evaluation: Quantifying the Quality of Predictions
- Author / Organization: Scikit-learn Developers
- Type and Year: Official Documentation, continuously updated
- DOI / URL: https://scikit-learn.org/stable/modules/model_evaluation.html?utm_source
- Supported Concept: Accuracy, Precision, Recall, F1-score
- Learning Value: Explains how to evaluate classification models using different metrics.

### Resource 2— Object Detection Evaluation

- Title: Microsoft COCO Dataset
- Author / Organization: Microsoft and COCO Contributors
- Type and Year: Dataset and Evaluation Benchmark, 2014 onward
- DOI / URL: https://cocodataset.org/
- Supported Concept: Object Detection, IoU, mAP
- Learning Value: Provides a widely used benchmark for understanding object detection performance.

### Resource 3— Speech Recognition Evaluation

- Title: Automatic Speech Recognition Evaluation
- Author / Organization: Hugging Face
- Type and Year: Online Learning Course, continuously updated
- DOI / URL: https://huggingface.co/learn/audio-course/chapter5/evaluation
- Supported Concept: Speech Recognition, WER
- Learning Value: Explains how speech recognition systems are evaluated using error rates.

### Resource 4— AI Robustness and Risk

- Title:  AI Robustness and Risk
- Author / Organization: National Institute of Standards and Technology (NIST)
- Type and Year: Technical Framework, 2023
- DOI / URL: https://doi.org/10.6028/NIST.AI.100-1
- Supported Concept: Robustness, Trustworthiness, AI Risks
- Learning Value: Provides a framework for identifying, assessing, and managing AI risks.

### Resource 5— AI Copyright

- Title: Generative AI and Intellectual Property
- Author / Organization: World Intellectual Property Organization (WIPO)
- Type and Year: Official Online Resource
- DOI / URL: https://www.wipo.int/about-ip/en/frontier_technologies/ai/
- Supported Concept: Copyright, Generative AI, Intellectual Property
- Learning Value: Introduces intellectual property issues related to artificial intelligence.

## 6. Related Learning Modules

### Section 1 – Fundamentals of Multimedia AI

[Explore Section 1](section-1.html)

This section introduces the fundamental concepts of AI, machine learning, deep learning, datasets, training, and inference. These concepts provide the foundation for understanding all multimedia AI applications.

### Section 2 – Image Classification and Object Detection

[Explore Section 2](section-2.html)

Image classification and object detection use AI to recognize images and identify objects. Their performance can be evaluated using Accuracy, Precision, Recall, F1-score, IoU, and mAP.

### Section 3 – Image Segmentation and Visual Understanding

[Explore Section 3](section-3.html)

Image segmentation provides more detailed visual information by identifying individual pixels. Metrics such as IoU and Dice Score are used to evaluate segmentation performance.

### Section 4 – Speech and Audio Intelligence

[Explore Section 4](section-4.html)

Speech recognition converts spoken language into text and uses Word Error Rate (WER) and Character Error Rate (CER) to evaluate transcription accuracy.

### Section 5 – Generative AI for Multimedia

[Explore Section 5](section-5.html)

Generative AI creates new multimedia content, such as images and videos. Evaluation metrics such as FID and CLIPScore help assess generated content quality.

These five modules demonstrate different multimedia AI technologies. Section 6 connects these technologies through evaluation metrics, real-world applications, and limitations.

## 7. Learning Reflection

- Key Learning Points:

I learned that different multimedia AI tasks require different evaluation metrics. For example, classification uses Accuracy and F1-score, object detection uses mAP and IoU, and speech recognition uses WER.

- Limitation or Misconception:

I previously thought that higher accuracy always meant a better AI model. However, accuracy alone may not reflect model performance, especially when datasets are imbalanced. AI systems can also be affected by bias, privacy risks, and environmental conditions.

- Verified Technical Claim:

According to the NIST AI Risk Management Framework (2023), trustworthy AI requires consideration of validity, reliability, safety, security, and fairness throughout the AI lifecycle.


## 8. AI and Source Use

AI tools, including ChatGPT, were used to assist with understanding technical concepts, organizing research materials, and improving English writing.

Technical information was referenced from official documentation, research publications, and recognized organizations such as Scikit-learn, COCO, Hugging Face, and NIST.

The information was reviewed and cross-checked against the original sources before being included in this section.

All diagrams and comparison tables created for this section were prepared for educational purposes.
[← Previous: Section 5](section-5.md) |
[Back to Homepage](README.md)

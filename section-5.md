---
layout: default
title: "Section 5 – Generative AI for Multimedia"
---

# Section 5 – Generative AI for Multimedia

**Author:** 陳妍安

**Student ID:** 1130412

---

## 1. Introduction and Technical Explanation

- AI Image Generation
AI Image Generation is a technology that uses artificial intelligence to create new images based on learned patterns and user instructions. Users can enter text descriptions, called prompts, and the AI model generates images that match the descriptions. It is commonly used in digital art, advertising, and creative design.

- AI Video Generation
AI Video Generation uses artificial intelligence to create video sequences based on text descriptions or other input conditions. Unlike image generation, video generation must consider motion and temporal consistency between frames. For example, AI can generate a video of a person walking along a beach based on a text prompt.

- Diffusion Models
Diffusion Models are generative AI models that learn to create new content through a process of adding and removing noise.

The process has two main stages:
1. Forward Process: Random Gaussian noise is gradually added to an original training image until it becomes nearly pure noise.
2. Reverse Process: A trained model learns to gradually remove noise, starting from random noise and generating a meaningful new image.
This process allows AI models to generate realistic images based on patterns learned during training.

- Text-Conditioned Generation
Text-Conditioned Generation refers to generating images or videos based on text instructions provided by users. The text prompt guides the AI model by describing objects, actions, styles, and scenes.

For example, the prompt "A white cat sitting under a cherry blossom tree" provides visual conditions for the model to generate an image. This technology allows users to create multimedia content through natural language.

- Generative AI vs. Recognition AI
Generative AI focuses on creating new content, while Recognition AI focuses on analyzing existing data and identifying its features.

For example, Generative AI can create a new cat image from a text prompt, whereas Recognition AI can identify whether an existing image contains a cat. Both technologies are important in multimedia applications.

## 2. Technical Illustration

### Generative AI Workflow

<img width="441" height="530" alt="Generative AI workflow" src="https://github.com/user-attachments/assets/c329fcd6-9d0f-42f5-aa6d-0952bd111247" />

The generative AI workflow begins with a user-provided text prompt. The text encoder converts the description into numerical representations. The diffusion model then uses the text conditions to guide the denoising process and generates the final multimedia output.

## 3. Technical Comparison

### Generation and Recognition Task Comparison

Generative AI and Recognition AI perform different tasks. Generation creates new multimedia content, while Recognition analyzes existing multimedia data to identify objects or extract information.

| Comparison | Generation | Recognition |
|---|---|---|
| Purpose | Create new content | Identify existing content |
| Input | Text or other conditions | Images, videos, or audio |
| Output | New images or videos | Labels or classification results |
| Main Technology | Diffusion Models, GANs | CNNs, Vision Transformers |
| Example | Text-to-Image Generation | Image Classification |
| Application | Digital Art, Video Creation | Face Detection, Object Recognition |

**Sources:** [Latent Diffusion Models](#resource-2) and [Section 2 – Image Classification and Object Detection](section-2.html).

## 4. Real-World Applications

### Application 1 – Stable Diffusion

Stable Diffusion is an example of an AI image generation model based on Latent Diffusion Models. It allows users to generate images from text prompts and supports creative applications such as digital art, advertising design, and visual content production.
See the [Latent Diffusion research paper](#resource-2). By providing different text descriptions, users can generate various visual styles and creative concepts. This technology can help designers explore ideas and produce visual materials more efficiently.

<img width="1420" height="947" alt="AI-generated futuristic smart city" src="https://github.com/user-attachments/assets/80b5c986-5deb-45d4-b372-3dd029078bcd" />
I used an AI image generation tool to create a futuristic smart city by entering a text prompt. The AI interpreted the text description and generated a digital image. This demonstrates text-conditioned image generation, where the prompt guides the AI model to create visual content.

### Application 2 – Imagen Video

Imagen Video is a research system developed by Google for generating high-definition videos from text descriptions. It uses diffusion models to create video content and applies additional models to improve spatial and temporal resolution.
See the [Imagen Video research paper](#resource-4). For example, users can provide a description of a scene, and the model generates a corresponding video sequence. This research demonstrates the potential of generative AI in video production, entertainment, and creative multimedia applications.


(<https://kling.ai/app/creations/grid?ac=11&project=959905708987383841&slotId=959905757783916565&materialId=328858670528666>)

I uploaded the AI-generated city image and used an image-to-video tool to generate a short video. I entered a motion prompt describing camera movement, flying cars, moving clouds, and city lights. The AI generated motion based on the input image and text description. This demonstrates AI video generation and image-conditioned generation.

## 5. Curated Learning Resources

### Resource 1

- Title: Denoising Diffusion Probabilistic Models
- Author / Organization: Jonathan Ho, Ajay Jain, Pieter Abbeel
- Type and Year: Academic Research Paper, 2020
- DOI / URL: <https://doi.org/10.48550/arXiv.2006.11239>
- Supported Concept: Diffusion Models, Forward Process, Reverse Process.
- Learning Value: This paper explains the basic principles of diffusion models and how images can be generated through iterative denoising.

### Resource 2

- Title: High-Resolution Image Synthesis with Latent Diffusion Models
- Author / Organization: Robin Rombach et al.
- Type and Year: Academic Conference Paper, CVPR 2022
- DOI / URL: <https://doi.org/10.1109/CVPR52688.2022.01042>
- Supported Concept: Latent Diffusion Models, Text-conditioned Image Generation.
- Learning Value: This paper explains how diffusion models operate in latent space and how text conditions guide image generation.

### Resource 3

- Title: Video Diffusion Models
- Author / Organization: Jonathan Ho et al.
- Type and Year: Academic Conference Paper, NeurIPS 2022
- DOI / URL: <https://arxiv.org/abs/2204.03458>
- Supported Concept: Video Generation, Video Diffusion, Temporal Consistency.
- Learning Value: This paper introduces diffusion models for video generation and helps readers understand the challenges of generating continuous video frames.

### Resource 4

- Title: Imagen Video: High Definition Video Generation with Diffusion Models
- Author / Organization: Jonathan Ho et al.
- Type and Year: Research Paper, 2022
- DOI / URL: <https://arxiv.org/abs/2210.02303>
- Supported Concept: Text-to-Video Generation, Video Diffusion.
- Learning Value: This research demonstrates how text-conditioned diffusion models can generate high-definition videos through multiple generation and enhancement stages.

### Resource 5

- Title: Text-to-Image — Diffusers Documentation
- Author / Organization: Hugging Face
- Type and Year: Official Technical Documentation, continuously updated
- DOI / URL: <https://huggingface.co/docs/diffusers/using-diffusers/conditional_image_generation>
- Supported Concept: Text-to-Image, Prompts, Conditional Generation.
- Learning Value: This documentation provides practical explanations and examples of how text prompts are used to guide image generation models.

## 6. Related Learning Modules

- [Fundamentals of Multimedia AI](section-1.html)
Generative AI is built on machine learning and deep learning techniques. Understanding the fundamentals of multimedia AI helps explain how models learn from training data and generate new content. These basic concepts provide the foundation for understanding diffusion models and text-conditioned generation.
  
- [Applications, Evaluation, and Limitations](section-6.html)
Generative AI is widely used in multimedia applications, including image and video generation. However, generated content must be evaluated in terms of quality, consistency, and reliability. Understanding its limitations, such as copyright issues and visual errors, is important for responsible AI development and application.

## 7. Learning Reflection

Through this project, I learned how generative AI creates images and videos based on text descriptions. I gained a better understanding of diffusion models, especially the forward and reverse processes. I also learned how text prompts guide AI models to generate multimedia content. Before studying this topic, I mainly associated AI with recognizing and analyzing information. However, I now understand that AI can also create new content. I found that these technologies have great potential in digital art, education, and video production. At the same time, I realized that generative AI still faces challenges, such as image quality, temporal consistency, and computational costs. This project helped me understand both the advantages and limitations of multimedia AI.

**Verified technical claim:** The [Denoising Diffusion Probabilistic Models paper](#resource-1) describes learning a reverse diffusion process that progressively denoises samples.

## 8. AI and Source Use

1. <https://wan2.video/free-ai-video-generator>
2. <https://online.visual-paradigm.com/app/diagrams/#diagram:proj=0&id=1&type=Flowchart&width=11&height=8.5&unit=inch>
3. <https://chatgpt.com/>
4. <https://kling.ai/app/creations/grid?ac=11&project=959905708987383841&slotId=959905757783916565&materialId=328858670528666>


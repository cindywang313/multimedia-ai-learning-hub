
# Section 4 – Speech and Audio Intelligence

**Author:** 林侑禛  
**Student ID:** 1130439

---

## 1. Introduction and Technical Explanation

### How Does AI Understand Sound?

Audio intelligence uses machine learning to analyze speech and other sounds. Different tasks answer different questions: **speech recognition** asks *what was said*, **sound classification** asks *what type of sound occurred*, and **speaker recognition** asks *who is speaking* or whether two recordings belong to the same person.

### Three Audio AI Tasks

**Speech recognition**, also known as automatic speech recognition (ASR), converts spoken audio into text. For example, OpenAI's Whisper can transcribe speech and supports multilingual speech processing [1].

**Sound classification** assigns labels such as *dog barking*, *rain*, or *siren* to audio. Google's pretrained YAMNet model predicts scores for 521 audio-event classes [2].

**Speaker recognition** analyzes speaker-specific voice characteristics. Speaker verification checks whether a recording matches a claimed speaker. SpeechBrain provides a pretrained ECAPA-TDNN system for this task [3].

### Spectrograms and Pretrained Models

A waveform shows how signal amplitude varies over time. A **spectrogram** shows how frequency content changes over time; its horizontal axis represents time, its vertical axis represents frequency, and its color typically represents magnitude or power. Spectrograms can be computed with the short-time Fourier transform (STFT) [4]. Some audio AI systems use spectrogram-based features, while others process waveforms directly. **Pretrained models** allow developers to use previously learned audio representations without training a system from the beginning [2, 5].

## 2. Technical Illustration

### A Simplified Audio AI Processing Pipeline

```mermaid
flowchart TD
    A[Recorded audio] --> B[Digital waveform]
    B --> C[Optional preprocessing and feature extraction]
    C --> D[Pretrained audio model]
    D --> E[Speech recognition: text]
    D --> F[Sound classification: event labels]
    D --> G[Speaker verification: match score]
```

*Figure 1. Student-adapted conceptual diagram, prepared with AI assistance based on References [1]–[4]. The processing stages vary by model; spectrogram extraction is not always required.*

## 3. Technical Comparison

| Feature | Speech Recognition | Sound Classification | Speaker Recognition / Verification |
|---|---|---|---|
| Main question | What was said? | What sound occurred? | Who spoke / does the voice match? |
| Typical input | Speech recording | Speech or environmental audio | Speech recording(s) |
| Typical output | Transcribed text | Sound-event labels or scores | Speaker identity or matching score |
| Example | Whisper | YAMNet | SpeechBrain ECAPA-TDNN |
| Example application | Transcription | Environmental sound monitoring | Voice verification |

*Table 1. Compiled from References [1]–[3].*

## 4. Real-World Applications

### Application 1 – Audio Transcription

A speech recognition system can convert recorded interviews, lectures, and meetings into searchable text. Whisper provides an example of a pretrained ASR model designed to transcribe speech [1]. Transcriptions still require review because recognition errors may occur.

### Application 2 – Environmental Sound Detection

Sound classifiers can identify events such as a siren, a barking dog, or laughter in a recording. TensorFlow demonstrates how pretrained YAMNet predicts audio event classes and how its embeddings can be reused in another classification task [2, 5]. These examples show potential applications, not results from our own experiment.

## 5. Curated Learning Resources

### Resource 1 – Whisper Research Paper

- **Title:** Robust Speech Recognition via Large-Scale Weak Supervision
- **Author / Organization:** Alec Radford et al., OpenAI
- **Type and Year:** Research paper, 2023 (original preprint 2022)
- **DOI / URL:** https://arxiv.org/abs/2212.04356
- **Supported Concept:** Automatic speech recognition and pretrained speech models.
- **Learning Value:** Explains the research behind Whisper and how large-scale training supports speech recognition.

### Resource 2 – YAMNet Tutorial

- **Title:** Sound classification with YAMNet
- **Author / Organization:** TensorFlow
- **Type and Year:** Official technical tutorial, online documentation
- **DOI / URL:** https://www.tensorflow.org/hub/tutorials/yamnet
- **Supported Concept:** Audio-event classification with a pretrained model.
- **Learning Value:** Demonstrates sound-label predictions and the model's 521 sound classes.

### Resource 3 – Speaker Verification Model

- **Title:** Speaker Verification with ECAPA-TDNN embeddings on Voxceleb
- **Author / Organization:** SpeechBrain
- **Type and Year:** Official model documentation, online resource
- **DOI / URL:** https://huggingface.co/speechbrain/spkrec-ecapa-voxceleb
- **Supported Concept:** Speaker embeddings and speaker verification.
- **Learning Value:** Shows a practical pretrained model for comparing speaker identities.

### Resource 4 – Spectrogram Fundamentals

- **Title:** Frequency and time-frequency analysis
- **Author / Organization:** librosa documentation contributors
- **Type and Year:** Official software documentation, online tutorial
- **DOI / URL:** https://librosa.org/doc/main/auto_tutorials/01-intro/02-frequency.html
- **Supported Concept:** Fourier transforms, STFT and spectrograms.
- **Learning Value:** Explains how frequency representations complement time-domain waveforms.

### Resource 5 – Transfer Learning Example

- **Title:** Transfer learning with YAMNet for environmental sound classification
- **Author / Organization:** TensorFlow
- **Type and Year:** Official technical tutorial, online documentation
- **DOI / URL:** https://www.tensorflow.org/tutorials/audio/transfer_learning_audio
- **Supported Concept:** Reusing pretrained audio embeddings for another task.
- **Learning Value:** Provides a documented practical case of transfer learning with YAMNet.

## 6. Related Learning Modules

- **[Section 1 – Fundamentals of Multimedia AI](section-1.md):** Training, inference and pretrained models are introduced there; these concepts explain how audio models such as Whisper and YAMNet are developed and used.
- **[Section 6 – Applications, Evaluation, and Limitations](section-6.md):** Audio tasks need different evaluation measures, and real-world recordings introduce challenges such as noise and changes in speakers or recording environments.

## 7. Learning Reflection

Through this section, I learned that audio AI includes several different tasks. Speech recognition converts spoken language into text, sound classification identifies events in the recording, and speaker verification compares voice characteristics. I had previously studied frequency analysis in electrical engineering, so the connection between the short-time Fourier transform and spectrograms was especially useful to me. It helped me understand why a sound signal may be examined in both the time and frequency domains. I also learned that a pretrained model can support a practical application without being trained from the beginning. One possible misunderstanding is that every audio AI model requires a spectrogram; some models accept waveforms directly. TensorFlow's YAMNet documentation confirms that pretrained models can classify many kinds of audio events [2].

## 8. AI and Source Use

ChatGPT was used to help organize the page, explain concepts, draft English wording, and propose the diagram. Technical claims and model descriptions were checked against the referenced research paper and official documentation. The final wording and diagram should be reviewed and adapted by the student before submission.

---

---

[← Previous: Section 3](section-3.md) |
[Back to Homepage](README.md) |
[Next: Section 5 →](section-5.md)

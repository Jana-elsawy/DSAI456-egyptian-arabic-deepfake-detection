# Spotting Cloned Voices: Deepfake Speech Detection for Egyptian Arabic Scam Calls

## Project Overview

Voice cloning and AI-generated speech have made it increasingly difficult to distinguish real human voices from synthetic ones. This creates serious risks, particularly in voice-based scams where attackers impersonate family members to manipulate victims into sending money.

This project aims to develop a deepfake speech detection system specifically designed for **Egyptian Arabic scam calls**. The system analyzes audio recordings and predicts whether the speech is real or AI-generated, providing an explainable prediction through audio heatmaps.

Our main research focus is investigating how well deepfake detection models generalize to unseen speakers and voice-generation systems.

## Research Objectives

- Develop a deepfake speech detection system for Egyptian Arabic.
- Compare AASIST and wav2vec 2.0 / XLS-R-based detection models.
- Evaluate model performance on seen and unseen voice generators.
- Investigate cross-generator generalization and model limitations.
- Provide explainable predictions using audio heatmaps.
- Build a web-based demo for uploading or recording audio clips.

## Models

We plan to investigate the following architectures:

- **AASIST:** Audio Anti-Spoofing using Integrated Spectro-Temporal Graph Attention Networks.
- **wav2vec 2.0 / XLS-R:** Multilingual speech representations combined with an anti-spoofing classification backend.

The project includes zero-shot baseline evaluation and fine-tuning experiments using Egyptian Arabic speech.

## Dataset Sources

The project uses a combination of public Arabic speech datasets and consent-based recordings.

| Dataset | Purpose |
|---|---|
| Casablanca (Egyptian subset) | Real Egyptian Arabic speech |
| Custom recordings | Real speech and voice-cloning references |
| ArFake | Out-of-domain evaluation |
| Arabic_Audio_Deepfake | Additional labeled Arabic audio |
| ASVspoof 2019 LA | English baseline evaluation |

Synthetic speech will be generated using systems including XTTS-v2, MMS-TTS, ArTST, FishSpeech, and VITS.

Private recordings and consent documents will not be publicly distributed.

## Methodology

1. **Data Collection:** Collect real Egyptian Arabic speech and prepare consent-based recordings.
2. **Synthetic Audio Generation:** Generate cloned and synthetic speech using selected TTS and voice-cloning systems.
3. **Audio Preprocessing:** Prepare audio clips for model training and evaluation.
4. **Model Development:** Implement and compare AASIST and wav2vec 2.0 / XLS-R-based detectors.
5. **Model Evaluation:** Measure Equal Error Rate (EER) and cross-generator performance differences.
6. **Explainability:** Generate heatmaps to highlight audio regions influencing model predictions.
7. **Web Demo:** Develop an interface for uploading or recording audio and displaying detection results.

## Evaluation Metrics

- Equal Error Rate (EER).
- Cross-generator EER drop.
- Performance on unseen speakers.
- Performance on unseen generators.
- Error analysis and model explainability.

## Web Demo

The planned web application allows users to upload or record an audio clip and receive:

- Real or Fake prediction.
- Confidence score.
- Audio waveform.
- Explainability heatmap highlighting suspicious audio regions.

## Team Members

| Member | Student ID | Main Responsibility |
|---|---|---|
| Farah Ahmed | 202300267 | Data collection, synthetic audio generation, and preparation |
| Jana Mahmoud | 202301597 | Web demo and model integration |
| Soha Essam | 202300335 | Evaluation, explainability, and error analysis |

Model development and experimentation are shared among all team members.

## Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Librosa
- Scikit-learn
- Docker
- Git and GitHub

## Project Status

Currently in development. Model implementation, training, evaluation, and demo integration are part of the ongoing project work.

## Reproducibility

The final submission will include:

- Source code.
- Trained model checkpoints.
- Pinned Python dependencies.
- Evaluation scripts.
- Training curves and error analysis.
- Docker configuration and execution instructions.

The final Docker image will support CPU-only evaluation without requiring model training at runtime.

## Course

DSAI 456 – Speech Recognition  
Zewail City of Science and Technology  
Fall 2026


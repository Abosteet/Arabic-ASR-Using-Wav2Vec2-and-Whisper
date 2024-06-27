# Arabic ASR Using Wav2Vec2 and Whisper 🎙️

> Fine-tuning of five Arabic Automatic Speech Recognition models using Wav2Vec2 and Whisper architectures on the Arabic Speech Corpus and Common Voice 17.0 datasets, developed as part of a graduation project for an Arabic Braille Printer system.

---

## 📌 Overview

Arabic is a morphologically rich and low-resource language for ASR tasks. This project explores fine-tuning state-of-the-art speech recognition models on two Arabic datasets to build a robust ASR component for an Arabic Braille Printer system.

Five models were fine-tuned and evaluated using Word Error Rate (WER) and Character Error Rate (CER). The Final Model was deployed as an interactive Hugging Face Space.

---

## 🔍 Key Results

| Model | Dataset | Best WER | Best Step |
|-------|---------|----------|-----------|
| Wav2Vec2-XLSR-53 (ASC Model) | Arabic Speech Corpus | 0.2169 | 500 |
| Wav2Vec2-XLS-R-300M | Arabic Speech Corpus | 0.2982 | 600 |
| Wav2Vec2-XLSR-53 (Final Model) | Arabic Speech Corpus + Common Voice 17.0 | **0.4493** | 1500 |
| Whisper Small | Common Voice 17.0 | 50.71% | 400 |
| Whisper Medium | Arabic Speech Corpus | 5.26% | 200 |
| Whisper Large v3 (PEFT/LoRA) | Common Voice 17.0 | N/A | N/A |

> Note: Wav2Vec2 WER is reported as a decimal (lower is better), while Whisper WER is reported as a percentage.

> The Final Model ranked **2nd on PapersWithCode** Speech Recognition on Common Voice Arabic benchmark.

---

## 🗂️ Project Structure

```
Arabic-ASR-Using-Wav2Vec2-and-Whisper/
│
├── 📁 data_preparation/
│   ├── data_preparation_for_Arabic_Speech_Corpus.ipynb
│   ├── data_preparation_for_Common_Voice_17_0.ipynb
│   └── Check_audio_files_existence_for_ASR_datasets.ipynb
│
├── 📁 fine_tuning/
│   ├── Wav2Vec2_XLSR_53_models_fine_tuning.ipynb
│   ├── xls_r_300m_fine_tuning_on_ASC.ipynb
│   ├── Whisper_small_fine_tuning_on_Common_Voice_17_0.ipynb
│   ├── Whisper_medium_fine_tuning_on_ASC.ipynb
│   └── Whisper_large_v3_fine_tuning_on_Common_Voice.ipynb
│
└── 📁 inference/
    └── Final_Wav2Vec2_XLSR_53_model_inference.ipynb
```

---

## ⚙️ Data Preparation

### Arabic Speech Corpus
- Downsampled audio from 48 kHz to 16 kHz using librosa
- Re-labeled transcriptions using META Seamless M4T-V2 model to replace inaccurate Buckwalter labels
- Cleaned transcriptions by removing special characters and digits
- Created Arabic vocabulary list of 33 characters for CTC training

### Common Voice 17.0
- Converted mp3 files to wav format and downsampled to 16 kHz
- Removed irrelevant metadata columns
- Cleaned and normalized transcriptions
- Created matching Arabic vocabulary list

---

## 🤖 Models

### Wav2Vec2-XLSR-53 (ASC Model)
Fine-tuned `facebook/wav2vec2-large-xlsr-53` on 700 samples from the Arabic Speech Corpus using CTC.

### Wav2Vec2-XLS-R-300M
Fine-tuned `facebook/wav2vec2-xls-r-300m` on 700 samples from the Arabic Speech Corpus.

### Wav2Vec2-XLSR-53 (Final Model)
Two-stage fine-tuning: the best checkpoint from the ASC Model was further fine-tuned on 8,000 samples from Common Voice 17.0, ranking **2nd on PapersWithCode** Common Voice Arabic benchmark.

### Whisper Small
Fine-tuned `openai/whisper-small` on 8,000 samples from Common Voice 17.0 using Seq2Seq training with EarlyStoppingCallback.

### Whisper Medium
Fine-tuned `openai/whisper-medium` on 700 samples from the Arabic Speech Corpus using Seq2Seq training with EarlyStoppingCallback.

### Whisper Large v3 (PEFT/LoRA)
Fine-tuned `openai/whisper-large-v3` (1550M parameters) on 8,000 samples from Common Voice 17.0 using PEFT with LoRA adapters, training only 1% of total parameters on a T4 GPU (16 GB VRAM).

---

## 🛠️ Tools and Libraries

| Tool | Usage |
|------|-------|
| **Hugging Face Transformers** | Model loading, fine-tuning, and inference |
| **Hugging Face Datasets** | Dataset loading and preprocessing |
| **huggingsound** | Simplified Wav2Vec2 fine-tuning pipeline |
| **PEFT** | Parameter-efficient fine-tuning with LoRA |
| **librosa** | Audio resampling and analysis |
| **META Seamless M4T-V2** | Arabic transcription re-labeling |
| **Weights and Biases** | Training metrics tracking and visualization |
| **Gradio** | Interactive demo deployment |
| **Google Colab (T4 GPU)** | Training environment |

---

## 📊 Training Details

- **Optimizer:** AdamW with learning rate 2.3e-4 (Wav2Vec2) and 1e-5 (Whisper)
- **Batch size:** 1 per device with gradient accumulation of 16 steps
- **Evaluation metric:** Word Error Rate (WER) and Character Error Rate (CER)
- **Experiment tracking:** Weights and Biases

🔗 [View interactive training visualizations on W&B](https://wandb.ai/abdelrahmanabosteet/Graduation_project)

---

## 🚀 Deployed Model

[![Hugging Face Space](https://img.shields.io/badge/🤗%20Hugging%20Face-The%20Arab%20XLSR%20Wav2Vec2-blue)](https://huggingface.co/spaces/Abosteet/The-Arab-XLSR-Wav2Vec2)

---

## 📂 Datasets

| Dataset | Description | Size |
|---------|-------------|------|
| [Arabic Speech Corpus](https://en.arabicspeechcorpus.com/) | MSA Arabic speech recordings with orthographic transcriptions | 1.8 hours |
| [Common Voice 17.0](https://huggingface.co/datasets/fsicoli/common_voice_17_0) | Crowd-sourced multilingual speech dataset | 9.3 hours (Arabic) |

---

## 🔗 Part of a Larger Project

This ASR component is part of the **Arabic Braille Printer** graduation project, a complete system that converts spoken Arabic into Braille output using a CNC-based hardware printer. The full system includes hardware design, G-code generation, a desktop GUI, and this ASR module.

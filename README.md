# Vision Language Model Fine-Tuning using QLoRA for Document-to-Markdown Generation

This project fine-tunes **Qwen2-VL-2B-Instruct** using **QLoRA (Quantized Low-Rank Adaptation)** for the task of converting document images into structured Markdown.

The model learns to understand document layouts, headings, lists, equations, and formatting directly from images and generate clean Markdown outputs.

---

# Features

* Vision Language Model (VLM) fine-tuning
* 4-bit QLoRA training for memory efficiency
* Document image → Markdown generation
* Multimodal ChatML data formatting
* Gradient accumulation + mixed precision training
* Validation and visualization pipeline
* Gradio deployment app

---

# Model

Base Model:
Qwen/Qwen2-VL-2B-Instruct

Fine-Tuning Technique:
QLoRA (PEFT)

---

# Dataset

Nougat Training Dataset Example:
https://www.kaggle.com/datasets/zphilip/nougat-training-dataset-example

---

# Tech Stack

* PyTorch
* Hugging Face Transformers
* PEFT (QLoRA)
* BitsAndBytes
* Gradio
* Kaggle T4×2 GPUs

---

# Training Configuration

| Parameter             | Value |
| --------------------- | ----- |
| Batch Size            | 1     |
| Gradient Accumulation | 8     |
| Learning Rate         | 1e-4  |
| LoRA Rank             | 8     |
| Epochs                | 3     |
| Quantization          | 4-bit |
| Mixed Precision       | BF16  |

---

# Pipeline

1. Load document image + markdown pairs
2. Convert dataset into ChatML format
3. Apply QLoRA adapters
4. Fine-tune Qwen2-VL
5. Generate Markdown from unseen images
6. Compare generated vs ground-truth outputs
7. Deploy using Gradio

---

# Results

The fine-tuned model successfully generates structured Markdown from unseen document images while preserving:

* headings
* bullet points
* equations
* document structure
* formatting hierarchy

Validation loss consistently decreased during training, demonstrating successful adaptation of the VLM to document understanding tasks.

---

# Visualization

The notebook includes:

* Input document image
* Ground truth markdown
* Generated markdown comparison
* Training/validation loss curves

---

# Gradio App

The deployment app allows users to:

* Upload document images
* Generate Markdown instantly
* Preview rendered Markdown

---

# Future Improvements

* Larger dataset training
* Higher image resolutions
* Better table reconstruction
* OCR-aware hybrid pipeline
* Comparison between zero-shot and fine-tuned outputs

---

# Author

Hamna Asif


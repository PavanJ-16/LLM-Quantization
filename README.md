# LLM Quantization Playground

This repository contains a Jupyter Notebook to demonstrate quantization of Large Language Models (specifically `Qwen/Qwen2.5-3B-Instruct`) into Int8 and Int4 formats using `bitsandbytes` and `transformers`.

## Notebook

You can run the notebook directly in Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1rGAaV0G0r72C_cNFDKy45eW1mAhOadxI?usp=sharing)

## Features
- **Baseline (FP16)**: Measure model size and GPU usage.
- **Int8 Quantization**: Load in 8-bit and measure efficiency.
- **Int4 Quantization**: Load in 4-bit (NF4) for maximum efficiency.
- **Inference & Save**: Verify model works and save quantized weights.

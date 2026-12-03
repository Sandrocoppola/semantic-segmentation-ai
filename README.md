# Semantic Segmentation & Explainable AI

Comparative deep learning study on pixel-level semantic segmentation, transfer learning and model interpretability.

**Academic team project · University of Naples Federico II · 2025/2026**

**Authors:** Alessia Abbagnano, Vincenzo Astarita, Alessandro Coppola, Emanuele Di Donna.

## Overview

The project investigates how segmentation architectures learn, generalize across datasets and represent visual features.

| Approach | Experiment |
| --- | --- |
| U-Net | Training from scratch on Cityscapes; hybrid-loss iteration |
| DeepLabV3 / ResNet-50 | Fine-tuning on Cityscapes |
| U-Net transfer learning | Adaptation from Cityscapes to COCO-Stuff 2017 |
| SAM 2 | Zero-shot evaluation of a foundation model |
| Activation Maximization | Interpretation of learned encoder, bottleneck and decoder features |

## Evaluation

The study compares mean Intersection over Union (mIoU), training and validation loss, predicted masks and confusion matrices. The technical report includes experimental setup, analysis and limitations.

## Documentation

- [Technical report (PDF)](technical-report.pdf) — full project methodology and results, in Italian.

This repository is a **documentation portfolio**. Training notebooks, source code, model weights and datasets are not included in the supplied materials. No runnable implementation is provided here.

## Datasets

Cityscapes and COCO-Stuff 2017; obtain datasets from their official sources subject to their terms.

## Attribution

Collaborative university work. The original report credits all four authors. Individual task allocation is not specified here.

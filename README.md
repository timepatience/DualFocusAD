# DualFocus-AD

**DualFocus-AD: Text-Guided Dual-Path Scoring with Pointwise-Preserving Visual Injection for Zero-Shot Anomaly Detection**

## Status

Our manuscript is currently **under review**.  
The code, pretrained models, and related resources are being organized and will be released after the review process is completed.

## Overview

DualFocus-AD is a lightweight zero-shot anomaly detection framework designed to enhance cross-domain anomaly localization through asymmetric semantic-visual collaboration within a single frozen CLIP backbone.

It addresses key challenges in zero-shot anomaly detection, including:

- insufficient fine-grained localization in text-guided anomaly scoring,
- sensitivity of visual anomaly responses to domain shifts and non-anomalous structures,
- unrestricted semantic-visual fusion that may alter established anomaly responses,
- efficient cross-domain generalization without additional visual encoders.

The framework integrates:

- a frozen text scoring path that provides a transferable semantic reference,
- text-guided visual anchoring for image-conditioned local evidence extraction,
- pointwise-preserving visual injection through agreement-weighted non-negative corrections,
- separate training and inference fusion strategies for dense optimization and constrained collaboration,
- decoupled image-level scoring that preserves the frozen semantic scorer.

## Repository Plan

This repository will include:

- training and inference code
- pretrained model checkpoints
- data preparation scripts
- cross-domain evaluation scripts
- anomaly map visualization tools
- ablation and diagnostic analysis scripts
- usage instructions

## Citation

If you find this work relevant, please consider citing our paper after publication.  
The citation information will be updated here once the manuscript is accepted.

# Image Pre-processing Benchmarking & RVG-CLAHE for Real-Time Bird Detection (YOLO11)

A systematic computer vision research and evaluation pipeline developed in Python and PyTorch. Using nest-box surveillance camera footage, this repository benchmarks seven image pre-processing techniques alongside a custom-designed **RVG-CLAHE (RGB Variance-Guided CLAHE)** algorithm to optimize object detection accuracy and real-time inference latency under low-illumination and noisy conditions.

### Project Status: Completed (Private Source Code)
This document summarizes the experimental pipeline—including data augmentation, multi-filter pre-processing, reproducible model training, and latency/IoU evaluation. To protect proprietary code, the source repository is kept private and documented here for technical review.

---

### 📊 Key Experimental Highlights (Unseen External Test Set B, $N = 115$)
To rigorously test out-of-distribution generalization beyond the training environment (Dataset A: 1,840 augmented train / 124 val / 124 test images), eight independently trained **YOLO11 nano** models were evaluated on a challenging external test set with varying lighting and motion blur:

- **Top F1-Score & Precision (Proposed RVG-CLAHE):** Achieved the highest **F1-Score of 0.783** (+18.8% over the 0.659 un-preprocessed baseline), **Precision of 0.994**, **Recall of 0.646**, and **Mean IoU of 0.574** at an optimal confidence threshold (`0.435`).
- **Real-Time Feasibility Maintained:** Total pipeline latency (pre-processing + inference) for RVG-CLAHE averaged **63.08 ms/frame**, satisfying the real-time surveillance benchmark of **< 66.67 ms (15 FPS)** while reducing model inference time (`26.32 ms` vs. `31.29 ms` baseline) via background suppression.
- **Highest Overall mAP (Standard CLAHE):** Standard CLAHE recorded the highest **mAP50 (0.816)** and **mAP50-95 (0.607)** across confidence thresholds, proving that luminance-correction methods consistently outperform spatial smoothing filters (`Gaussian` F1: `0.615`, `Bilateral` F1: `0.654`) that degrade fine plumage textures.

| Pre-processing Method | Precision | Recall | F1-Score | mAP50 | mAP50-95 | Mean IoU | Total Latency (ms) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **No Pre-processing (Baseline)** | 0.751 | 0.587 | 0.659 | 0.662 | 0.465 | 0.530 | 32.29 |
| **Histogram Equalisation** | 0.885 | 0.566 | 0.691 | 0.714 | 0.522 | 0.496 | 45.01 |
| **CLAHE** | 0.945 | 0.602 | 0.735 | **0.816&nbsp;★** | **0.607&nbsp;★** | 0.527 | 47.70 |
| **Gaussian Filter** | 0.662 | 0.575 | 0.615 | 0.661 | 0.425 | 0.495 | 35.19 |
| **Grayscale Conversion** | 0.759 | 0.584 | 0.660 | 0.708 | 0.544 | 0.567 | 33.99 |
| **Bilateral Filter** | 0.851 | 0.531 | 0.654 | 0.708 | 0.543 | 0.461 | 129.70 |
| **Sobel Filter** | 0.847 | 0.593 | 0.697 | 0.694 | 0.487 | 0.465 | 55.33 |
| **RVG-CLAHE (Proposed)** | **0.994&nbsp;★** | **0.646&nbsp;★** | **0.783&nbsp;★** | 0.754 | 0.591 | **0.574&nbsp;★** | 63.08 |

### 📈 Visual Comparison: Baseline vs. RVG-CLAHE

![RVG-CLAHE Comparison](assets/rvg_clahe_comparison.png)

*Comparison on a challenging low-contrast frame from External Test Set B: the un-preprocessed baseline fails to detect the bird (left, ground truth in green), whereas RVG-CLAHE selectively enhances high-variance target tiles while suppressing background clutter, enabling accurate detection (right, prediction in red).*

---

### 🏗️ Experimental Pipeline Architecture

```text
[Raw Nest-Box Surveillance Images & Custom YOLO Annotations]
       │
       ▼
[Data Augmentation & Label Verification (augmentation.py / check_labels.py)]
 ├─ Expands Dataset A training split (372 ──► 1,840 images) via flips & 90° rotations
 └─ Clips normalized YOLO coordinates [1e-6, 1 - 1e-6] & visually verifies bounding boxes
       │
       ▼
[Configurable Image Pre-processing Engine (preprocess.py / vgc.py)]
 ├─ Standard Filters: YCrCb Luminance Equalisation/CLAHE, Gaussian, Grayscale, Bilateral, Sobel
 └─ Proposed RVG-CLAHE: PyTorch tensor tile unfolding, RGB variance masking, & 2D conv expansion
       │
       ▼
[Deterministic YOLO11n Training (train.py / trainer.py)]
 └─ Fixed random seed (42), CUDNN determinism, batch size 14, early stopping (patience=7)
       │
       ▼
[Multi-Metric Evaluation & Error Diagnostics (evaluate.py / evaluator.py / drawing.py)]
 ├─ Computes Precision, Recall, F1, mAP50/75/50-95, per-image IoU, and stage-wise latency (JSON)
 └─ Generates side-by-side Ground Truth (Green) vs. Prediction (Red) overlays for failure analysis
```

---

### 🧠 Core Methodology & Analytical Design

1. **RGB Variance-Guided CLAHE (`vgc.py`)**
   - **Problem Addressed:** Applying standard CLAHE globally enhances background nest textures alongside the target bird, increasing false positives and visual clutter.
   - **Tensor-Based Selective Enhancement:** Divides input images into a `16 × 16` grid using `torch.Tensor.unfold`, identifies the top `30%` highest RGB-variance tiles (where birds are most likely located), and iteratively expands candidate masks (`loop_count=3`) using `F.conv2d` neighborhood scoring with distinct thresholds for center, edge, and corner tiles before applying histogram clipping (`clip=2.0`) exclusively to masked regions.
2. **Bias Mitigation & Data Quality Control (`augmentation.py`, `check_labels.py`)**
   - **Positional Bias Correction:** Because birds predominantly appeared in the lower frame of Dataset A, randomized horizontal/vertical flips and 90-degree rotations (`albumentations`) were applied to prevent spatial overfitting  and improve generalization on external test sets.
   - **Annotation Hygiene:** Excluded ambiguous morphological features (e.g., nestlings and thin legs overlapping background twigs) and enforced coordinate boundary clipping to eliminate training label corruption.
3. **Rigorous Reproducibility & Latency Profiling (`trainer.py`, `evaluator.py`)**
   - Enforced deterministic execution across Python, NumPy, and PyTorch/CUDA (`seed=42`) to ensure fair cross-method comparison.
   - Decoupled pre-processing time from model inference latency (`latency.json`) and evaluated per-image IoU distributions (`iou_per_image.json`, penalizing missed detections as `0.0` IoU) to capture both localization precision and recall failures.

---

### 🛠️ Tech Stack & Repository Structure

- **Language & Deep Learning:** Python 3.12, PyTorch 2.5, Ultralytics YOLO11 (`yolo11n.pt`)
- **Computer Vision & Data:** OpenCV 4.12, Albumentations, NumPy 1.26, PyYAML

```text
├── assets/
│   └── rvg_clahe_comparison.png  # Visual comparison of baseline vs. RVG-CLAHE
├── train.py                      # Entry point for deterministic YOLO11 model training
├── trainer.py                    # Trainer wrapper enforcing CUDNN determinism and seed control
├── evaluate.py                   # End-to-end evaluation runner (YOLO val, IoU, latency, & overlays)
├── evaluator.py                  # Custom IoU calculator, JSON metrics logger, and latency profiler
├── preprocess.py                 # Batch dataset pre-processing and label synchronization script
├── preprocessor.py               # Modular image filter pipeline (YCrCb CLAHE, Sobel, Bilateral, VGC)
├── vgc.py                        # PyTorch implementation of the proposed RVG-CLAHE algorithm
├── augmentation.py               # Albumentations pipeline with YOLO bounding-box boundary clipping
├── check_labels.py               # Visual sanity-check tool for verifying YOLO label alignment
├── drawing.py                    # Ground-truth vs. prediction bounding-box overlay renderer
├── utility.py                    # Label parsers, coordinate rescalers, and dynamic YAML generators
├── config.py                     # Centralized dataclasses for pre-processing, training, & eval configs
├── data.yaml                     # Training/validation dataset configuration
├── datatest_val.yaml             # Test dataset configuration for standard YOLO validation
├── datatest_IoU.yaml             # Test dataset configuration for per-image IoU evaluation
├── yolo11n.pt                    # Pretrained YOLO11 nano base weights
└── README.md                     # Project documentation and experimental results
```

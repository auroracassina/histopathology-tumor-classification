# histopathology-tumor-classification
Computational pathology pipeline for histopathological tumor subtype classification using deep learning and machine learning.

# Automated and Interpretable Pipeline for Histopathological Characterization of Tumors

Bachelor's thesis in Biomedical Engineering, Politecnico di Milano (A.Y. 2025–26), developed in a team of 3.

# Overview
Colorectal cancer is diagnosed through histopathological analysis, a
labour-intensive process subject to inter-observer variability. This project
proposes a two-stage pipeline that combines the accuracy of deep learning for
locating regions of interest with the transparency of machine learning for the
final classification, so that the descriptors behind each decision remain
traceable.

## Dataset
[EBHI-Seg](https://doi.org/10.6084/m9.figshare.21540159.v1): 2,228 H&E-stained
colorectal histopathology images with manually annotated masks, in six
diagnostic categories: normal, polyp, low-grade intraepithelial neoplasia
(LGIN), high-grade intraepithelial neoplasia (HGIN), serrated adenoma and
adenocarcinoma. The classes are strongly imbalanced (from 58 to 795 images per
class).
Shi et al., *Front. Med.* 10:1114673 (2023), licensed under CC BY 4.0.

## Pipeline
**1. Segmentation (deep learning)**
A U-Net performs binary segmentation of the pathological tissue, producing a
pixel-wise probability map that is thresholded into a mask and compared with
the manual annotation.

- **Preprocessing:** images resized to 256 × 256 pixels and normalised to
  [0, 1]; ground-truth masks converted to binary.
- **Data split:** stratified 70% / 15% / 15% into training, validation and test
  sets, preserving the class distribution.
- **Data augmentation (training set only):** horizontal flips, random 90°
  rotations, Gaussian noise and colour jitter, plus a custom weight for the
  adenocarcinoma class, which is the hardest to segment.
- **Hyperparameter optimisation:** Optuna search over 50 trials, exploring
  learning rate (10⁻⁵ to 10⁻³), batch size, optimiser (Adam, RMSprop, SGD),
  activation function (ReLU, Leaky ReLU) and loss function (Dice loss, BCE,
  weighted BCE, focal loss). Each trial started from scratch, with early
  stopping and checkpointing on the validation loss.
- **Selected configuration:** Adam optimiser, learning rate 9.1 × 10⁻⁴, batch
  size 8, ReLU activation and focal loss, which handles the imbalance between
  tissue structures and background by focusing on harder regions such as
  irregular glandular borders. The model was then retrained with this
  configuration.
- **Evaluation:** Dice coefficient and training/validation loss curves
  monitored at every epoch, plus qualitative comparison of predicted and
  ground-truth masks on validation and test images.

**2. Quantitative feature extraction**
Descriptors are computed only inside the segmented regions (after cleaning the
masks by removing small objects and holes) and grouped in families:
- **Morphometric:** area, perimeter, eccentricity, solidity, circularity and
  other shape measures, summarised with statistics across objects
- **Intensity and gradient:** grayscale statistics and Sobel filter responses
- **Chromatic:** statistics in RGB and HSV colour spaces and channel ratios
- **Texture:** GLCM, GLRLM, Local Binary Patterns and Gabor filters

**3. Classification (machine learning)**
- **Models:** Random Forest, SVM and XGBoost, each optimised independently
  with Optuna under the same validation protocol.
- **Data leakage control:** patient-aware splits, so that images from the same
  patient never appear in both training and test sets; the test set was used
  only once, for the final evaluation.
- **Ablation study:** comparison of the descriptor families to assess the
  contribution of morphological, chromatic, intensity and texture information.
- **Final model:** XGBoost, selected on internal validation results. Specialised
  binary detectors were also tested but did not change the final test
  predictions.

# Results

# Segmentation
- Validation Dice coefficient up to 0.945, validation loss ≈ 0.073
- Stable training with a train–validation loss gap of ≈ 0.005, with no
  evident overfitting

# Classification (held-out test set, XGBoost)
- Accuracy 0.748 · Balanced accuracy 0.628
- Weighted F1 0.740 · Macro F1 0.534
- Highest recall for adenocarcinoma (0.88) and LGIN (0.87); HGIN, normal tissue
  and serrated adenoma were harder to discriminate, consistent with their
  limited representation and with the morphological overlap along the
  dysplastic continuum

# My contribution
I developed the segmentation stage: U-Net implementation, data preparation and
augmentation, hyperparameter optimisation with Optuna, training, and evaluation
through Dice coefficient, loss curves and qualitative analysis of the masks.
The classification stage was developed by a teammate, and the final evaluation
and conclusions were carried out jointly by the three of us.

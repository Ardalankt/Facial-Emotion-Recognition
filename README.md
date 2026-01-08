# Facial Emotion Recognition on FER2013

This project implements and compares two Convolutional Neural Network (CNN) models for **facial emotion recognition** using the **FER2013** dataset:

- **Baseline CNN**
- **VGG-style CNN**

The goal is to classify facial expressions into **7 emotions**:
`angry, disgust, fear, happy, neutral, sad, surprise`.

---

## Dataset

- **FER2013**
- Grayscale facial images (48×48)
- Split into training, validation, and test sets
- Data augmentation and **TenCrop evaluation** are used to improve robustness

---

## Models

### 1. Baseline CNN

- Lightweight CNN architecture
- Used as a performance reference

### 2. VGG-style CNN

- Deeper architecture inspired by VGG
- Batch Normalization + Dropout
- Better feature extraction and generalization

<img src="images/VGG.png" width="500">

---

## Training Setup

- Optimizer: **SGD** (momentum=0.9, Nesterov)
- Learning Rate: **0.01**
- Scheduler: **ReduceLROnPlateau**
- Loss: **CrossEntropyLoss**
- Best model saved based on **validation accuracy**

---

## Results (Test Set)

### Classification Report

<img src="images/Classification-Report.png" width="500">

### Baseline CNN Confusion Matrix

<img src="images/baseline-CNN.png" width="500">

### VGG CNN Confusion Matrix

<img src="images/VGG-style-CNN.png" width="500">

### Overall Accuracy

| Model        | Accuracy   |
| ------------ | ---------- |
| Baseline CNN | **64.25%** |
| VGG CNN      | **69.34%** |

---

### Classification Performance

#### Baseline CNN

- Strong on **happy** and **surprise**
- Weak on **fear** and **sad**
- Tends to confuse neutral/sad/fear

#### VGG CNN

- Consistent improvement across all classes
- Significant gains in:

  - angry
  - fear
  - sad

- Better class balance and higher macro F1-score

| Metric      | Baseline CNN | VGG CNN   |
| ----------- | ------------ | --------- |
| Macro F1    | 0.629        | **0.683** |
| Weighted F1 | 0.639        | **0.691** |

---

## Confusion Matrix Insights

- Both models perform best on **happy**
- Most confusion occurs between:

  - fear ↔ sad
  - neutral ↔ sad

- VGG CNN reduces these confusions compared to the baseline

---

## Conclusion

- The **VGG-style CNN** clearly outperforms the baseline
- Deeper architecture improves generalization on FER2013
- Results align well with reported FER baselines in literature

---

## Limitations

- Training was performed on an M1 MacBook without CUDA acceleration, limiting the number of training epochs
- Additional training on GPU hardware is expected to further improve VGG performance

## Reference

This project is inspired by and partially follows the methodology described in:

> **Y. Khaireddin and Z. Chen**, _Facial Emotion Recognition: State of the Art Performance on FER2013_, 2021.
> [https://www.researchgate.net/publication/351476658_Facial_Emotion_Recognition_State_of_the_Art_Performance_on_FER2013](https://www.researchgate.net/publication/351476658_Facial_Emotion_Recognition_State_of_the_Art_Performance_on_FER2013)

The paper proposes a **VGG-style CNN architecture**, aggressive **data augmentation**, and **SGD with learning rate scheduling**, achieving state-of-the-art performance on the FER2013 dataset.

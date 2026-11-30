<div align="center">

<img src="header.svg" width="100%"/>

<p>
  <img src="https://img.shields.io/badge/YOLO11s-Ultralytics-1FC8FF?style=for-the-badge&labelColor=050607"/>
  <img src="https://img.shields.io/badge/Python-PyTorch-B65CFF?style=for-the-badge&logo=pytorch&logoColor=white&labelColor=050607"/>
  <img src="https://img.shields.io/badge/GPU-Tesla%20T4-1FC8FF?style=for-the-badge&logo=nvidia&logoColor=white&labelColor=050607"/>
    <a href="https://colab.research.google.com/github/HilalMemisoglu/head-detection-yolo11/blob/main/head_detection_train.ipynb">
    <img src="https://img.shields.io/badge/Open%20in-Colab-B65CFF?style=for-the-badge&logo=googlecolab&logoColor=white&labelColor=050607"/>
  </a>
</p>

<b>Detecting human heads where bodies disappear in the crowd.</b><br/>
Trained on 3 public datasets · leakage-free splits · tested on unseen videos and venues

</div>

<br/>

<p align="center">
  <img src="results/sample_predictions.png" width="100%"/>
</p>

## Highlights

<table align="center">
  <tr>
    <td align="center" width="33%"><h1>0.962</h1><sub>mAP50 on <b>SCUT-HEAD B</b></sub></td>
    <td align="center" width="33%"><h1>0 / 756</h1><sub>test images with a near-duplicate in training</sub></td>
    <td align="center" width="33%"><h1>45K+</h1><sub>labeled heads in the test sets</sub></td>
  </tr>
</table>

## Pipeline

```mermaid
flowchart LR
    A[SCUT-HEAD<br/>CroHD<br/>RPEE]:::data --> B[Convert to<br/>YOLO format]
    B --> C[Perceptual hash<br/>+ union-find groups]
    C --> D[Split by video<br/>and venue]
    D --> E{Leakage<br/>check}:::check
    E -->|0 duplicates| F[Train<br/>YOLO11s]:::model
    F --> G[Evaluate on<br/>held-out sets]:::model

    classDef data fill:#1FC8FF,stroke:#1FC8FF,color:#050607
    classDef check fill:#B65CFF,stroke:#B65CFF,color:#ffffff
    classDef model fill:#050607,stroke:#1FC8FF,color:#1FC8FF
```

## Results

| Test set | Images | Heads | Precision | Recall | mAP50 | mAP50-95 |
|:--|:--:|:--:|:--:|:--:|:--:|:--:|
| 🏫 **SCUT-HEAD B** | 209 | 3,330 | 0.938 | 0.912 | **0.962** | 0.568 |
| 👥 **CroHD** (HT21-04) | 100 | 16,321 | 0.774 | 0.739 | 0.749 | 0.212 |
| 🚉 **RPEE** (unseen venues) | 446 | 25,862 | 0.856 | 0.680 | 0.758 | 0.412 |

<details>
<summary><b>📈 Training curves</b></summary>
<br/>

Training stopped early at **epoch 98**. The best validation mAP50-95 (0.557) came at **epoch 73**, and the following 25 epochs showed no improvement.

An earlier 50-epoch run scored slightly higher on SCUT-HEAD B (0.978 mAP50) but lower on CroHD (0.720) and RPEE (0.757). The 100-epoch model was kept because it handles dense crowds better.

<img src="results/results.png" width="100%"/>
</details>

## Data leakage check

> [!WARNING]
> The **official dataset splits leak**: many test images have a near-identical frame in the training set, so scores reported on them are inflated.
>
> | Official split | Test images with a near-duplicate in training |
> |:--|:--:|
> | SCUT-HEAD A | **497 / 500** |
> | SCUT-HEAD B | 14 / 500 |
> | RPEE | **209 / 294** (all 64 test videos also appear in training) |

> [!TIP]
> With my re-split, **0 near-duplicates** were found across all three test sets.

<details>
<summary><b>🔍 How the check and the split work</b></summary>
<br/>

- **Fingerprint:** each image is reduced to a 64-bit DCT perceptual hash. Two images count as near-duplicates when the Hamming distance is ≤ 6.
- **Grouping:** near-duplicate SCUT-B images are linked with union-find, and each group goes entirely to train, val or test.
- **CroHD:** split by video. HT21-04 is held out entirely. Every 10th frame is used.
- **RPEE:** split by venue. DMSA and DMWW are held out entirely.
- **Positive control:** 30 resized, brightened and JPEG-compressed copies per test set were all flagged (30/30), so the check does catch altered duplicates.

</details>

## Datasets

| | Dataset | Scenes | Source |
|:--:|:--|:--|:--|
| 🏫 | **SCUT-HEAD** (A + B) | Classrooms, streets | [GitHub](https://github.com/HCIILAB/SCUT-HEAD-Dataset-Release) |
| 👥 | **CroHD / HT21** | Very dense crowds, top-down | [MOTChallenge](https://motchallenge.net/data/Head_Tracking_21/) |
| 🚉 | **RPEE-Heads** | Railway platforms, event entrances | [FZ Jülich](https://doi.org/10.34735/ped.2024.2) |

> [!NOTE]
> Datasets are not included in this repo; the notebook downloads them. From CroHD, all labeled heads are kept, including partially occluded ones (classes 1–4). Fully occluded heads (visibility 0) are excluded.

## Training setup

<table>
  <tr><td><b>Model</b></td><td>YOLO11s, COCO-pretrained</td><td><b>Image size</b></td><td>960</td></tr>
  <tr><td><b>Epochs</b></td><td>max 100 · early stopping (patience 25)</td><td><b>Batch</b></td><td>8</td></tr>
  <tr><td><b>Train / val</b></td><td>4,683 / 424 images</td><td><b>Max detections</b></td><td>1000 per image</td></tr>
</table>

## Quick start

```text
1. Click "Open in Colab" above
2. Run all cells: download data → build splits → leakage check → train → evaluate
3. Models and results are saved to Google Drive
```

## What's next

- [ ] **Small heads in CroHD** (mAP50-95 0.21): train at 1280 px or use SAHI tiled inference
- [ ] **RPEE recall** (0.68): try YOLO11m and more varied training scenes
- [x] Leakage-free evaluation across videos and venues

<br/>

<div align="center">

**Hilal Memişoğlu** · Software Engineering @ Istanbul Aydın University

<a href="https://github.com/HilalMemisoglu"><img src="https://img.shields.io/badge/GitHub-HilalMemisoglu-1FC8FF?style=flat-square&logo=github&labelColor=050607"/></a>

</div>

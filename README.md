# Automated Highlight Detection in PUBG Mobile Gameplay Using Multimodal Deep Learning

**Author:** Safaiyat Jamil  
**Institution:** International University of Business Agriculture and Technology (IUBAT), Dhaka, Bangladesh  
**Core Architecture:** Fine-tuned **X-CLIP-B/16** (Video) + Fine-tuned **PANNs CNN14** (Audio) with validation-locked calibrated Late Fusion (`late_fusion_v2_cal`)

---

## Project Overview

This thesis builds and validates an end-to-end multimodal pipeline that classifies fine-grained gameplay events in raw PUBG Mobile recordings (`background`, `kill`, `death`, `knockdown`, `grenade_throw`) and automatically renders timestamp-badged highlight reels using an audio-guided coarse-to-fine inference engine.

### Key Results at a Glance
- **Best Test Accuracy (`N = 890`):** **89.33%** (`late_fusion_v2_cal`, `+21.46 pp` over the Stage 3A 3-seed frozen video baseline of `67.87%`)
- **Binary Highlight Detection AUC:** **99.62%**
- **Total Classification Errors:** Reduced from **200 → 95** (`-52.5%`); fine-grained `kill ↔ knockdown` confusions reduced from **133 → 73** (`-45.1%`)
- **Full-Match Benchmark (2 maps, 26.6 min raw → 10.9 min reels):** **59.0%** footage removed, **30/33 (90.9%)** pooled held-out test events captured, **0.940** average full-match event F1
- **Unseen Out-of-Domain Generalization (Tacaz Gaming, `05:45–10:45`):** **2.32× real-time** GPU inference, **66.3%** compression (`5.0m → 101s`), **10/10** generated clips manually verified valid

---

## Google Drive Artifacts (View-Only)

Large files (raw gameplay videos, `.pt` model checkpoints, cached features, and rendered `.mp4` highlight reels) are hosted on Google Drive under view-only access:

- **Main Project Archive (`PUBG_Thesis`):** [Open Google Drive Folder (View-Only)](https://drive.google.com/drive/folders/1ahfWd5dswSeLJhfZeM8hBjMIuydllKkv?usp=sharing)
- **Final Thesis Pack (`fig1–fig7`, CSVs, Markdown tables, ZIP):** [outputs/final_thesis_pack](https://drive.google.com/drive/folders/1rtnLX87UjPzpP-VT3_60HDc-avdAMwRj)
- **In-Domain Highlight Reels (`livik_006`, `erangel_001`):** [outputs/stage4_highlights](https://drive.google.com/drive/folders/1gGRxwsrQXks0So_zZiD__2UaoZNhtpUG)
- **Unseen Out-of-Domain Demo Reel (Tacaz Gaming):** [outputs/stage4_unseen](https://drive.google.com/drive/folders/1yrTk6XGPCNT7zqIZsouD1r6yl3pdiETP)
- **Stage 3D-v2 Fusion & Calibration Configs:** [outputs/stage3d_v2_xclip_ft](https://drive.google.com/drive/folders/1XT6Nb4rZMaTJKypEJ-nkMGpSEAE-ZKmV)
- **Fine-Tuned Model Checkpoints (`.pt`):** [checkpoints](https://drive.google.com/drive/folders/1RLCNAy_aHQAiEv6R0yHplllmo6vRMatV)
- **Dataset Splits (`train.csv`, `test.csv`):** [splits](https://drive.google.com/drive/folders/1gB2fhX2TGJ__9KKipePX8ZpwPKE0Dlli)
- **Raw Gameplay Videos (60 matches):** [raw_videos](https://drive.google.com/drive/folders/1voI8gUPAb3ME-6_KKb2ds4nGhrGUBQ23)
- **Unseen Test Input Video:** [unseen_test](https://drive.google.com/drive/folders/16h4AttTqAfENLH566nM5whOX9BMnfss5)

### External References
- **Unseen OOD Source Video:** [Tacaz Gaming — *BEST START AT POCHINKI - 33 KILLS 1vs4 | PUBG MOBILE*](https://youtu.be/CYHVZNmOlEU) (20m 31s, 2020 HUD, raw in-game audio)
- **Video Backbone:** [microsoft/xclip-base-patch16-zero-shot (Hugging Face)](https://huggingface.co/microsoft/xclip-base-patch16-zero-shot)
- **Audio Backbone:** [PANNs CNN14 — `audioset_tagging_cnn` (GitHub)](https://github.com/qiuqiangkong/audioset_tagging_cnn)

---

## Dataset Summary

- **Total Videos:** **60** PUBG Mobile gameplay matches across **8 maps** (`Erangel`, `Livik`, `Miramar`, `Vikendi`, `Sanhok`, `Karakin`, `Rondo`, `Nusa`)
- **Total Labeled Clips:** **4,448** clips split **80/20** into `train.csv` (**3,558**) and `test.csv` (**890**)
- **Input Windows:**
  - **Video:** `1.0s` clips (32 frames sampled at `224×224`) for X-CLIP-B/16
  - **Audio:** `2.0s` mono waveforms centered on each video window (`16 kHz`) for PANNs CNN14
- **Target Classes (5):** `background`, `kill`, `death`, `knockdown`, `grenade_throw`
- **Split Note:** The 60-match `train.csv` / `test.csv` split is clip-level (individual matches contribute distinct timestamped clips to both splits). Out-of-domain generalization is therefore evaluated separately on the completely unseen **Tacaz Gaming** video (zero overlap, different creator, HUD layout, and audio mix).

---

## Repository Structure

```text
pubg-multimodal-highlight-detection/
├── README.md
├── configs/
│   └── stage3d_v2_fusion_and_calibration.json
├── splits/
│   ├── train.csv                                    # 3,558 labeled training clips
│   └── test.csv                                     # 890 labeled test clips
├── notebooks/
│   ├── 01_audit_and_extract.ipynb
│   ├── 02_stage3a_3b_frozen_and_cv.ipynb
│   ├── 03_cache_audio_for_panns.ipynb
│   ├── 04_stage3c_panns_finetuning.ipynb
│   ├── 05_stage3d_v1_xclip_finetuning.ipynb
│   ├── 06_stage3d_v2_final_fusion.ipynb
│   ├── 07_stage4_highlight_generator.ipynb
│   └── 08_thesis_tables_and_figures.ipynb
└── results/
    ├── final_thesis_pack/                           # fig1–fig7 (300 DPI), CSVs, thesis_tables_markdown.md
    └── stage4_timelines/                            # livik_006, erangel_001, and unseen Tacaz timeline PNGs"# pubg-multimodal-highlight-detection" 

# PUBG Mobile Multimodal Highlight Detection — Final Thesis Metrics

## Table 1: Cross-Stage Test Accuracy (N = 890)
| Stage             | Model            |   Test_Acc | Note                              |
|:------------------|:-----------------|-----------:|:----------------------------------|
| 3A (Frozen)       | video_only       |     0.6787 | Frozen X-CLIP-B/16                |
| 3A (Frozen)       | audio_only       |     0.7169 | Frozen PANNs CNN14                |
| 3A (Frozen)       | feature_fusion   |     0.7753 | Concat + MLP (3-seed)             |
| 3A (Frozen)       | modality_attn_v2 |     0.7753 | Stage 3B gated-concat baseline    |
| 3A (Frozen)       | late_fusion      |     0.7157 | Weighted prob average             |
| 3C (PANNs FT)     | video_only       |     0.6787 | Frozen X-CLIP-B/16                |
| 3C (PANNs FT)     | audio_only       |     0.7674 | Fine-tuned PANNs CNN14            |
| 3C (PANNs FT)     | feature_fusion   |     0.7888 | Concat + MLP (3-seed)             |
| 3C (PANNs FT)     | modality_attn_v2 |     0.7809 | Attention gating (3-seed)         |
| 3C (PANNs FT)     | late_fusion      |     0.7865 | Weighted prob average             |
| 3D-v1 (X-CLIP v1) | video_only       |     0.8124 | Fine-tuned X-CLIP v1              |
| 3D-v1 (X-CLIP v1) | audio_only       |     0.7674 | Fine-tuned PANNs CNN14            |
| 3D-v1 (X-CLIP v1) | feature_fusion   |     0.8281 | Concat + MLP (3-seed)             |
| 3D-v1 (X-CLIP v1) | modality_attn_v2 |     0.827  | Attention gating (3-seed)         |
| 3D-v1 (X-CLIP v1) | late_fusion      |     0.8348 | Weighted prob average             |
| 3D-v2 (Final)     | video_only       |     0.864  | X-CLIP v2 (val_WF1 + 4x death OS) |
| 3D-v2 (Final)     | audio_only       |     0.7674 | Fine-tuned PANNs CNN14            |
| 3D-v2 (Final)     | feature_fusion   |     0.8584 | Concat + MLP (3-seed)             |
| 3D-v2 (Final)     | modality_attn_v2 |     0.8551 | Attention gating (3-seed)         |
| 3D-v2 (Final)     | late_fusion      |     0.8899 | Uncalibrated (0.46 V / 0.54 A)    |
| 3D-v2 (Final)     | late_fusion_cal  |     0.8933 | Val-calibrated (0.46 V / 0.54 A)  |

## Table 2: Stage 3D-v2 Per-Class F1
| Model                 |   background |   kill |   death |   knockdown |   grenade_throw |
|:----------------------|-------------:|-------:|--------:|------------:|----------------:|
| video_only_xclip_v2   |       0.9664 | 0.745  |       0 |      0.7313 |          0.9333 |
| audio_only_panns_ft   |       0.9144 | 0.6237 |       0 |      0.6217 |          0.7227 |
| late_fusion_v2        |       0.9788 | 0.795  |       0 |      0.7667 |          0.95   |
| feature_fusion_v2     |       0.9651 | 0.7249 |       0 |      0.7301 |          0.9421 |
| modality_attn_v2      |       0.9627 | 0.7258 |       0 |      0.7202 |          0.9421 |
| late_fusion_v2_cal    |       0.9788 | 0.804  |       0 |      0.7731 |          0.95   |
| feature_fusion_v2_cal |       0.9651 | 0.7234 |       0 |      0.7315 |          0.9421 |
| modality_attn_v2_cal  |       0.9639 | 0.7301 |       0 |      0.723  |          0.9421 |

## Table 3: Error Reduction Progression
| Stage             |   Total_Errors |   Kill_Knock_Errors |
|:------------------|---------------:|--------------------:|
| 3A (Frozen)       |            200 |                 133 |
| 3C (PANNs FT)     |            195 |                 129 |
| 3D-v1 (X-CLIP v1) |            147 |                 106 |
| 3D-v2 (Uncal)     |             98 |                  76 |
| 3D-v2 (Cal)       |             95 |                  73 |

## Table 4: Stage 4 End-to-End Highlight Generation
| Video             |   Raw_s |   Reel_s |   Compression_pct |   Clips |    RTF | Note                          |
|:------------------|--------:|---------:|------------------:|--------:|-------:|:------------------------------|
| livik_006.mp4     |   468.3 |      270 |              42.3 |      19 | nan    | Test Recall 100.0% | F1 0.970 |
| (In-Domain)       |         |          |                   |         |        |                               |
| erangel_001.mp4   |  1128   |      384 |              66   |      38 |   1.77 | Test Recall 81.3% | F1 0.911  |
| (In-Domain)       |         |          |                   |         |        |                               |
| Tacaz 05:45–10:45 |   300   |      101 |              66.3 |      10 |   2.32 | 10/10 Clips Verified Valid    |
| (Unseen OOD)      |         |          |                   |         |        |                               |

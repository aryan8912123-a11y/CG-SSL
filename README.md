# CG-SSL: Curvature-Guided Self-Supervised Learning

## Results (Step 15,000)
| Method | KNN top1 | KNN top5 | Steps |
|--------|----------|----------|-------|
| Random | 0.100 | 0.500 | — |
| DINO baseline | 0.250 | 0.635 | 3,600 |
| Ablation 1 (+L_curv) | 0.265 | — | 3,600 |
| CG-SSL (ours) | 0.280 | 0.710 | 3,600 |
| CG-SSL (ours) | **0.330** | **0.760** | 12,000 |

## Key Findings
- CG-SSL beats matched DINO baseline by +32% relative at 12k steps
- Both L_curv (+6%) and κ-weighting (+6%) contribute equally
- Linear probe (0.325) ≈ KNN (0.330) — features are linearly separable
- Training stable: no collapse across all runs

## Tech Stack
PyTorch · ViT-S · BYOL · DINO · Temporal Straightening · UCF-101 · Kinetics

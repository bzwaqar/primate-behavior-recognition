# Results (held-out test videos)

| Model | Top-1 | Mean class acc | Macro-F1 |
|---|---|---|---|
| R3D-18 video, 1 epoch | 0.896 | 0.527 | 0.511 |
| R3D-18 video, 5 epochs | 0.913 | 0.462 | 0.498 |
| ViTPose keypoints + GRU (3 seeds) | 0.872 +/- 0.003 | 0.362 +/- 0.001 | 0.369 +/- 0.003 |

Notes
- The 1-epoch run trained on the train split only; the 5-epoch and pose runs trained on train+val.
- Test set: 1,905 clips from held-out videos. Rare classes have very few test clips (running 3, climbing_down 7, climbing_up 12), so their scores are noisy.
- The data is chimpanzees, so this is primate behavior recognition, not monkey behavior recognition.

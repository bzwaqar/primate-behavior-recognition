# Primate Behavior Recognition: Video vs. Pose-Based Deep Learning on ChimpBehave

This project compares two deep learning approaches for recognizing primate behavior from video, using the public ChimpBehave dataset: 9,187 short clips of zoo-housed chimpanzees labeled with seven behaviors (sitting, standing, walking, hanging, climbing up, climbing down, running).

**Approach 1: video model.** A 3D ResNet (R3D-18) pretrained on Kinetics-400 is fine-tuned on the clips. A class-weighted loss offsets the strong imbalance, since about 77% of clips show sitting.

**Approach 2: pose-based model.** A pretrained ViTPose++ model extracts 17 body keypoints from 8 frames per clip, and a small bidirectional GRU classifies the keypoint sequences.

**Evaluation.** Clips are split by source video, so no video appears in both training and test sets. Results on held-out videos:

| Model | Top-1 | Mean class acc | Macro-F1 |
|---|---|---|---|
| R3D-18 video, 5 epochs | 0.913 | 0.462 | 0.498 |
| ViTPose keypoints + GRU (3 seeds) | 0.872 | 0.362 | 0.369 |

The video model beat the pose-based model, most clearly on mean class accuracy. Both fail on rare behaviors (hanging, climbing, running), which have only a handful of test clips.

**Limitations.** The data is chimpanzees, not monkeys. The pose models were not trained on chimpanzees, so keypoints are approximate. Several test classes contain fewer than 15 clips, so their scores are noisy.

## Repository contents
- `notebooks/` - the Kaggle notebook (data download, split, video model, pose extraction, pose classifier, demo)
- `results/` - results table and demo video

## Dataset
ChimpBehave (Fuchs et al.): https://github.com/MitchFuchs/ChimpBehave. The dataset is not included here. Please follow its license and citation requirements.

Built with PyTorch, Hugging Face Transformers, OpenCV and scikit-learn, and trained on Kaggle GPUs.

# Reproduction: TB detection with VGG16

Paper: Mirugwe A, Tamale L, Nyirenda J. JMIRx Med 2025;6:e66029. https://doi.org/10.2196/66029

## Data and setup
- Kaggle TB Chest X-ray Database: 3,500 normal and 700 TB images.
- Split 70/10/20, stratified, seed 42.
- VGG16 pretrained on ImageNet, convolution layers frozen, new classifier head.
- 256x256 input, 15 epochs, batch 32, Adam (learning rate 0.001).
- Colab T4 GPU, training time 5.3 minutes. Versions are in env/versions.txt.

## How to run
Run notebooks 01,02 & 03 in order in Google Colab with a T4 GPU.

## Results on the test set (840 images)
| Metric | Paper | Ours | Gap |
|---|---|---|---|
| Accuracy | 99.40 | 99.40 | 0.00 |
| Precision | 97.90 | 100.00 | +2.10 |
| Recall | 98.60 | 96.43 | -2.17 |
| F1-score | 98.30 | 98.18 | -0.12 |
| AUC, (precision + recall) / 2 | 98.25 | 98.22 | -0.03 |
| AUROC from probabilities | not reported | 99.94 | |

## Differences from the paper
- Our model made 5 errors, all missed TB cases, with no false alarms.
- Precision and recall are just over our 2-point target.
- Possible causes (not tested): the paper gives no split, seed, VGG16 learning rate or frozen layers & uses different software and hardware.
- The paper's VGG16 AUC equals (precision + recall) / 2, so we compare it with the same calculation.
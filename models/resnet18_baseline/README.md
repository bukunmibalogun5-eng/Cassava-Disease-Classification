# Baseline ResNet18

This folder contains the baseline ResNet18 training notebook for the cassava leaf disease classification study.

## Notebook
- [resnet18_baseline.ipynb](resnet18_baseline.ipynb)

## Run
Open the notebook in Kaggle or Google Colab. Ensure the dataset is mounted at:
`/kaggle/input/datasets/nirmalsankalana/cassava-leaf-disease-classification/data`

If using Colab, change `DATA_DIR` in the configuration cell to the mounted dataset directory.

## Protocol
- Stratified 70/15/15 split, random state 42
- RGB images resized to 224x224
- ImageNet normalization
- Horizontal flip and 10-degree rotation for training only
- Training-subset inverse-frequency class weights
- Pretrained torchvision ResNet18, Adam (1e-4), batch size 32, 10 epochs
- Best checkpoint selected by validation accuracy
- Test set is reserved and not evaluated

Outputs are saved under `/kaggle/working/resnet18_baseline/`.

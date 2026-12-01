# Cassava Leaf Disease Classification

An experimental deep-learning project exploring cassava leaf disease classification with **AlexNet** and metaheuristic hyperparameter optimization using **Particle Swarm Optimization (PSO)** and **Grey Wolf Optimization (GWO)**.

The current research objective is to investigate whether optimizer-guided hyperparameter tuning can substantially improve validation performance, with a target improvement of up to 10% in validation accuracy.

## Project status

The baseline AlexNet, PSO-AlexNet, and GWO-AlexNet experiments have been implemented and trained. The optimization experiments have not yet achieved the targeted 10% validation-accuracy improvement. Further optimizer exploration and tuning are ongoing.

## Dataset

The project uses the [Cassava Leaf Disease Classification dataset on Kaggle](https://www.kaggle.com/datasets/nirmalsankalana/cassava-leaf-disease-classification).

It contains five classes:

- Cassava bacterial blight
- Cassava brown streak disease
- Cassava green mottle
- Healthy
- Cassava mosaic disease

The dataset contains 21,397 images and is imbalanced, with cassava mosaic disease representing the largest class.

**Dataset distinction:** The dataset used here is not identical to the dataset described in the reference paper, *Development of an Optimized Convolutional Neural Network for the Detection of Some Cassava Diseases*. In particular, the disease categories differ. This project should therefore be understood as an experiment inspired by the research direction, not an exact reproduction of the paper.

## Experimental setup

The dataset was split into training, validation, and test subsets using a stratified 70/15/15 split with random state 42:

| Subset | Images |
|---|---:|
| Training | 14,977 |
| Validation | 3,210 |
| Test | 3,210 |

The image pipeline uses RGB images resized to 224 × 224 pixels and normalized using ImageNet mean and standard deviation. Training augmentation includes random horizontal flipping and random rotation. Class-weighted cross-entropy loss is used to address class imbalance.

The models are based on pretrained AlexNet, with the final classification layer adapted to the five cassava classes. Training uses the Adam optimizer.

## Experiments

### 1. Baseline AlexNet

The baseline model was fine-tuned for 10 epochs. It provides the reference point for assessing the effects of hyperparameter optimization.

Notebook: [Baseline AlexNet notebook](cassava-cnn-baseline.ipynb)  
*Update this filename if the baseline notebook is stored under a different name in the repository.*

### 2. PSO-AlexNet

Particle Swarm Optimization was used to search for suitable values for:

- Learning rate
- Dropout rate
- Weight decay

The search used 5 particles, 6 iterations, and 2 training epochs per candidate. The selected hyperparameters were then used for a separate 10-epoch final training run.

Notebook: [PSO-AlexNet notebook](cassava-cnn-particleswarmoptimization.ipynb)

### 3. GWO-AlexNet

Grey Wolf Optimization was used to search the same three hyperparameters. The search used 5 wolves, 6 iterations, and 2 training epochs per candidate, followed by a separate 10-epoch final training run.

Notebook: [GWO-AlexNet notebook](cassava-cnn-greywolfoptimization.ipynb)

## Current validation results

The following are validation results from the completed experiments. They are not test-set results.

| Experiment | Best validation macro F1 | Validation accuracy at the recorded checkpoint |
|---|---:|---:|
| Baseline AlexNet | 58.28% | 74.77% |
| PSO-AlexNet | 58.37% | 73.30% |
| GWO-AlexNet | 59.47% | 74.92% |

For GWO-AlexNet, the best validation macro F1 and the 74.92% validation accuracy were both recorded at epoch 9. The PSO accuracy shown is the recorded accuracy associated with its best-validation-macro-F1 checkpoint.

These results are preliminary. The experiments have not yet undergone a common final test-set evaluation, and further optimization methods are being investigated. No claim of a 10% validation-accuracy improvement is made at this stage.

## Repository contents

- cassava-cnn-particleswarmoptimization.ipynb — PSO-AlexNet experiment.
- cassava-cnn-greywolfoptimization.ipynb — GWO-AlexNet experiment.
- Baseline AlexNet notebook — baseline training experiment (see the notebook filename in the repository).

## Tools and libraries

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Kaggle Notebooks

## Next research direction

The next stage is to investigate another optimizer with stronger evidence of effectiveness for neural-network hyperparameter optimization, with the specific aim of improving validation accuracy. The current validation results will serve as reference points for that investigation.

## Reference

Salahudeen, S. A., Adeosun, O. O., Akinola, O. O., Fagbote, O. O., & Atiba, T. J. (2025). *Development of an Optimized Convolutional Neural Network for the Detection of Some Cassava Diseases*. Advance Journal of Science, Engineering and Technology, 10(1).

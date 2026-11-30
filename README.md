# Machine Learning-Based Quantum Error Correction Decoding

## Overview

This project investigates machine learning-based decoding for a rotated surface code using spatiotemporal detector events. Classical Minimum-Weight Perfect Matching (MWPM) decoding is used as a benchmark to evaluate the performance of different neural network architectures.

The main objective is to investigate whether deep learning models can learn decoding patterns from detector measurement data and approach the performance of a conventional MWPM decoder.

## Methodology

The project uses the following approaches:

- **Stim:** Surface-code circuit simulation and detector-event sampling.
- **PyMatching:** Classical MWPM decoding.
- **Logistic Regression:** Machine learning baseline.
- **Convolutional Neural Networks (CNNs):** Learning spatial and temporal patterns from detector events.
- **Weighted CNN:** CNN trained with class weighting.
- **Improved CNN (Architecture 2):** An improved neural network architecture for decoding.

### Simulation Configuration

| Parameter | Configuration |
|---|---|
| Quantum error-correcting code | Rotated surface code |
| Code distance | 3 |
| Number of rounds | 5 |
| Noise model | Depolarizing noise |
| Physical error probability | 0.01 |
| Number of shots | 200,000 |
| Number of detector events | 40 |

## Results

### Decoder Performance Comparison

| Decoder | Test LER | Test Accuracy |
|---|---:|---:|
| MWPM (Classical) | **4.2600%** | **95.7400%** |
| Original CNN | 6.3875% | 93.6125% |
| Weighted CNN | 9.6000% | 90.4000% |
| Improved CNN | 4.5300% | 95.4700% |

The Improved CNN substantially outperformed the Original CNN and Weighted CNN in this experiment. Its logical error rate approached the MWPM result, although MWPM retained the lower test LER.

### Statistical Comparison

A paired McNemar test was performed to compare the Improved CNN with MWPM.

- McNemar statistic: 7.6531
- p-value: 0.00567
- Significance level: 0.05

The result indicates a statistically significant difference in the paired error outcomes. Further investigation of discordant decoding outcomes is needed to understand the origin of this significance.

## Dataset

The `data/` directory contains:

- `X_physical_error.npy`: Detector-event input data.
- `Y_logical_error.npy`: Logical-error labels.

The dataset contains 200,000 samples and 40 detector-event features per sample.

## Project Structure

```text
surface-code-ml-decoder/
│
├── data/
│   ├── X_physical_error.npy
│   └── Y_logical_error.npy
│
├── surface-code-ml-decoder.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone or download this repository.
2. Install the required Python packages.
3. Open `surface-code-ml-decoder.ipynb` using Jupyter Notebook.
4. Run the notebook cells in sequence.

## Limitations and Future Work

This study focuses on one code distance, one noise model, and one physical error probability for the main decoder comparison.

Future work may include:

- Evaluating different code distances.
- Testing additional physical error probabilities.
- Investigating different noise models.
- Analyzing discordant decoding outcomes to understand the McNemar test result.
- Exploring the generalization and scalability of neural network-based decoders.

## Tools and Libraries

Python, NumPy, Stim, PyMatching, TensorFlow/Keras, scikit-learn, Matplotlib, and Jupyter Notebook.

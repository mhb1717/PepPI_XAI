# PepPI-XAI: Explainable Protein Language Modeling for Peptide-Protein Interaction Prediction with Sparse Concept Learning

**Authors:** Muhammad Hussain, Viet Thanh Nguyen, Dinh Quy Nguyen, Iqra Batool, and Quang Thai Ho.

[![GitHub](https://img.shields.io/badge/GitHub-PepPI--XAI-black)](https://github.com/mhb1717/PepPI_XAI)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25128704.svg)](https://doi.org/10.5281/zenodo.25128704)

## Overview

PepPI-XAI is an explainable deep learning framework for peptide–protein interaction prediction that integrates pretrained protein language models with sparse concept learning. The framework employs evolutionary scale modeling (ESM2), sparse autoencoders (SAEs), and a multilayer perceptron (MLP) classifier to investigate predictive performance, model interpretability, and generalization across sequence similarity conditions.

PepPI-XAI incorporates concept-level and residue-level explainability to investigate the molecular features associated with predicted peptide–protein interactions.

## Framework Architecture

![PepPI-XAI Framework](figures/PepPI_XAI_Framework.png)

**Figure 1. Overview of the PepPI-XAI computational framework.** The framework consists of four principal components:

- **Sequence encoding:** Extraction of 1,280-dimensional peptide and protein embeddings from ESM2 layers 28–33.
- **Sparse concept learning:** Construction of 5,120-dimensional paired representations and their transformation into a 420-dimensional sparse latent space.
- **Interaction prediction:** MLP-based classification and evaluation using cross-validation, independent benchmarks, and homology-disjoint data partitions.
- **Explainable AI:** Integrated Gradients, concept ablation, physicochemical associations, residue perturbation, and structural interface validation.

## Key Features

- Pretrained ESM2-650M protein language model.
- Multi-layer representation analysis across layers 28–33.
- Sparse autoencoder-based concept learning.
- Fold-specific preprocessing and model training.
- Stratified five-fold cross-validation with multiple random seeds.
- Peptide-cold, protein-cold, and both-cold homology-disjoint evaluation.
- Random and hard-negative sampling strategies.
- Direct embedding, PCA, autoencoder, and sparse autoencoder comparisons.
- Sparse representation sensitivity analysis.
- Concept-level and residue-level explainability.
- Cross-layer concept alignment and cross-seed attribution stability.
- Structural interface validation.
- Matched benchmark comparison with reconstructed HGT-PepPI.

## Repository Organization

| Directory or file | Description |
|---|---|
| `notebooks/` | Model development, training, evaluation, and figure generation |
| `scripts/` | Additional computational and validation analyses |
| `figures/` | Framework illustration and publication figures |
| `exploratory/` | Extended exploratory analyses |
| `SOURCE_MANIFEST.csv` | Mapping between original and publication source filenames |
| `CITATION.cff` | Citation metadata |
| `README.md` | Project documentation |

## Benchmark Datasets

The framework uses the following peptide–protein interaction datasets:

| Dataset | Purpose |
|---|---|
| `Train_Sequences.fasta` | Model training and cross-validation |
| `Test167.fasta` | Independent benchmark evaluation |
| `Test251.fasta` | Independent benchmark evaluation |
| `Test1440.fasta` | Independent benchmark evaluation |

The original benchmark datasets can be obtained from their corresponding publications. Computationally generated negative samples are distinguished from experimentally established non-interactions.

## Installation and Execution

PepPI-XAI is implemented in Python using PyTorch and is designed for execution in a GPU-enabled environment, such as Google Colab.

### Main Dependencies

- Python
- PyTorch
- ESM2 / fair-esm
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Biopython
- Matplotlib
- Seaborn
- Joblib
- MMseqs2
- NCBI BLAST+

Additional dependencies are specified in the corresponding notebooks.

### Running PepPI-XAI

1. Clone the repository:

   `git clone https://github.com/mhb1717/PepPI_XAI.git`

2. Obtain the benchmark FASTA files from their original distributions.

3. Configure the project directory and dataset paths in the computational notebooks.

4. Enable GPU acceleration.

5. Execute the training and evaluation notebook.

6. Run the additional validation and explainability analyses.

7. Generate publication figures using the corresponding saved experimental results.

The resumable implementation supports checkpoint-based execution to avoid repeating completed computations.

## Model Configuration

| Parameter | Configuration |
|---|---|
| Protein language model | ESM2-650M |
| Pretrained model | `esm2_t33_650M_UR50D` |
| Evaluated layers | 28–33 |
| Sequence embedding dimension | 1,280 |
| Paired representation dimension | 5,120 |
| Default SAE latent dimension | 420 |
| Default sparsity coefficient | 0.001 |
| Maximum peptide length | 50 residues |
| Maximum protein length | 800 residues |
| Cross-validation | Five-fold |
| Random seeds | 42, 123, 2026 |

The repository includes multiple experimental configurations. The corresponding run settings should be retained when reproducing manuscript results.

## Explainable Artificial Intelligence

PepPI-XAI provides complementary approaches for investigating model predictions:

- Integrated Gradients with zero

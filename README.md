# PepPI-XAI: Explainable Protein Language Modeling for Peptide-Protein Interaction Prediction with Sparse Concept Learning

Authors: Muhammad Hussain, Viet Thanh Nguyen, Dinh Quy Nguyen, Iqra Batool, Quang Thai Ho.

Repository: https://github.com/mhb1717/PepPI_XAI
Archive DOI (author supplied): https://doi.org/10.5281/zenodo.25128704

## Code organization
See `SOURCE_MANIFEST.csv` for original filenames. Notebooks are supplied as research code with cell outputs removed. RunA uses 25 SAE epochs, 80 classifier epochs and batch size 256. The resumable revision and HGT scripts may use a different run configuration. Do not combine runs without checking manuscript provenance. The extended analyses notebook is exploratory, not a claim of manuscript inclusion.

## Execution
Use a GPU-enabled Google Colab environment. Inspect each notebook configuration and replace the Google Drive root with your own project directory. Obtain Train_Sequences.fasta, Test167.fasta, Test251.fasta and Test1440.fasta from the original benchmark distribution. The notebooks include installation cells; scripts may require definitions from the corresponding notebook session. HGT reconstruction requires the original released checkpoint, ProtT5 embeddings and BLAST tools. The original graph and checkpoint training membership are unverified. Test167 balanced evaluation uses computational decoys, not experimental negatives.

## Archive contents and limitations
This package contains source code only. It does not include trained checkpoints, final result tables, exact split assignments, cluster files or benchmark data. Obtain these from the authors' final run and archive them separately where redistribution is permitted. The code has not been executed or independently validated for this packaging step. Figure generation requires the matching saved results. The DOI and repository contents have not been independently verified. No license is assigned here without author approval.

### Conda Environment Setup

Create a conda environment with the required dependencies:

```bash
conda create -n oma-comparative-pipeline
conda activate oma-comparative-pipeline

# Install bioinformatics tools
conda install -c bioconda omark

# Install R and required packages
conda install -c conda-forge r-base
```

### Python Package Requirements

```bash
pip install omamer
```

### Conda Environment Setup

Create a conda environment with the required dependencies:

```bash
conda create -n oma-comparative-pipeline
conda activate oma-comparative-pipeline

# Install bioinformatics tools
conda install -c bioconda omark
conda install -c conda-forge ncbi-datasets-cli

### Python Package Requirements

```bash
pip install omamer
```

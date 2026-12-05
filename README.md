# Comparative Evaluation of Supervised Machine Learning Algorithms for Ovarian Cancer Classification
Biomedical AI course project compares logistic regression, RBF SVM, KNN, and random forest for classifying ovarian tissue samples from gene expression data. The goal is to test how classification performance changes as the number of selected microarray features decreases and where we might be able to optimize a pipeline like this.
# Clinical Context 
Ovarian Cancer (OC) is often diagnosed late stage due to  nonspecific symptoms and limitations in existing diagnostic approaches. Identifying informative transcriptomic features could reduce the amount of molecular information needed for tissue classification and help inform future diagnostic applications.
# Dataset 
The dataset used is from the GEO databasse: [GSE66957](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66957). It has 69 ovarian tissue samples; 57 primary ovarian carcinomas and 12 normal. Series matrix contains 60,607 microarray features. A feature is an array measurement identified by an `ID_REF` and can map to a gene, share a gene target with another feature, or represent an array control.
# Quick Start
## Installation
This project was developed using Python 3.12.4 (Anaconda distribution).
Clone the repository and install the required dependencies:

git clone https://github.com/allehel/BME_AI_OC_Classifier_Project.git
cd BME_AI_OC_Classifier_Project
python -m pip install -r requirements.txt

Requirements:
- Python 3.12.4
- Standard CPU-based computer
- No GPU acceleration required
- Internet access for initial dataset acquisition and dependency installation
- Expected runtime: hardware-dependent; the full analysis includes 140 classifier fits during feature reduction alone. Runtime approx 5 min. 
# Step by Step Guide 
- Data loading and preprocessing --> Expression matrix and sample metadata
- Data Visualization --> Expression boxplots and PCA plot 
- Model training and feature reduction --> Cross-validation performance tables
- Feature reccurence analysis --> Selected probe-set IDs and selection frequency
- Final model evaluation --> Training and holdout testing metrics
- Biological investigation --> Selected feature expression comparisons 
## Data access
1. Access the GSE66957 dataset through NCBI GEO: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66957
2. Download the Series Matrix File (GSE66957_series_matrix.txt.gz).
3. Place the compressed file in the main repository directory. The file does not need to be uncompressed.
## Run the Analysis
Launch Jupyter Notebook from repository directory (VS code)
Open 01_OvarianCancerClassifier.ipynb and select Run All Cells.
## Results Summary 
Four classifiers were evaluated using ANOVA F-statistic-based feature selection and five-fold stratified cross-validation. Feature counts of 100, 50, 25, 10, 5, 2, and 1 were investigated.

All four classifiers correctly classified all 14 holdout samples. The most consistently selected feature, merck-NM_006103_at, maps to WFDC2, which encodes HE4, an established OC biomarker.

The small sample size, class imbalance, and lack of external validation limit the generalizability of these results.

For reproducibility, a random state of 42 was used for dataset splitting, cross-validation, and random forest training. Feature selection and scaling were performed within classifier pipelines, and zero overlapping sample IDs were confirmed between development and holdout datasets.
## Project Structure
- README.md --> Project documentation 
- requirements.txt --> Python dependencies 
- 01_OvarianCancerClassifier.ipynb --> Data prep, model training, feature selection, and evaluation
- figures/ --> The analysis figure outputs from code
## Author
ALL -- UF, BME
## Dependencies 
- pandas 2.2.3
- NumPy 2.1.1
- Matplotlib 3.9.2
- scikit-learn 1.5.2
- Jupyter 1.1.1
- Notebook 7.2.2
- ipykernel 6.29.5
All package versions are specified in requirements.txt.

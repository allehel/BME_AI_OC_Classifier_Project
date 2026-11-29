# Comparative Evaluation of Supervised Machine Learning Algorithms for Ovarian Cancer Classification
Biomedical AI course project compares logistic regression, RBF SVM, KNN, and random forest for classifying ovarian tissue samples from gene expression data. The goal is to test how classification performance changes as the number of selected microarray features decreases and where we might be able to optimize a pipeline like this.
# Dataset 
The dataset used is from the GEO databasse: [GSE66957](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66957). It has 69 ovarian tissue samples; 57 primary ovarian carcinomas and 12 normal. Series matrix contains 60,607 microarray features. A feature is an array measurement identified by an `ID_REF` and can map to a gene, share a gene target with another feature, or represent an array control.
## Run the notebook

1. Open the repository folder in VS Code.
2. In your Python or Conda environment, install the notebook dependencies.

   bash
   python -m pip install pandas matplotlib scikit-learn ipykernel

3. Download the [compressed GEO series matrix](https://ftp.ncbi.nlm.nih.gov/geo/series/GSE66nnn/GSE66957/matrix/GSE66957_series_matrix.txt.gz) and place `GSE66957_series_matrix.txt.gz` in the same folder of the notebook. Keep the file compressed.
4. Open the `.ipynb` notebook in VS Code, choose the kernel for that environment, and run the cells from top to bottom. Run with the notebook folder as the working directory so the relative dataset path resolves.

#### General Info

This Wiki page describes the first steps of the Khaliq-2022 data processing

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 12th of October 2022

#### Data Source

The raw data was found in the paper [Refining colorectal cancer classification and clinical stratification through a single-cell atlas](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-022-02677-z#Abs1) Khaliq 2022 and downloaded from [this link.](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE200997)

The data was downloaded in the format of UMIs countmatrix and metadata, so the first step was to create an anndata file. The anndata file will be uploaded to the Helmholtz Cluster in the folder /lustre/groups/talaveralopez/Colorectal_cancer/Anndata/Khaliq-2022

#### Data Quality Check

After the creation of anndata file, the quality metrics were calculated and visualized. 
![Khaliq-2022-quality-metrics](https://user-images.githubusercontent.com/103033237/195304985-d5133406-629a-4908-8dfa-da8221822f94.png)

Additionally, as data also contains normal control samples, therefore we have also visualized only tumour sample quality metrics.
![Khaliq-2022-only-tumor](https://user-images.githubusercontent.com/103033237/195305541-b686b24c-ff72-44ea-8c5f-58bf466faae8.png)

We have checked all quality metrics by samples (only tumor samples).
![Khaliq-2022-QC-by-sample-only-tumor](https://user-images.githubusercontent.com/103033237/195309698-1f9b87c5-34e0-4b79-9b7d-a02e71132a0e.png)

We have checked all quality metrics by location (only tumor samples).
![Khaliq-2022-QC-only-tumor-by-location](https://user-images.githubusercontent.com/103033237/195310373-30dce8d7-45c3-452e-a163-e1f179a1c1d2.png)

We have checked all quality metrics by MSI status (only tumor samples).
![Khaliq-2022-QC-by-MSI-status](https://user-images.githubusercontent.com/103033237/195310831-e21c5a1f-c8a7-4d14-9e05-147531dd4e96.png)

Running UMAP to check on the correlations between QC metrics and samples:
![Khaliq-uncorrected-UMAp](https://user-images.githubusercontent.com/103033237/195997203-f7558fb6-2bc9-455d-a3e0-bc16961834e1.png)


#### Doublets identification with scrublet

We have checked the dataset on doublets presence with a scrublet package. The scrublet package simulated doublets in the Khaliq-2022 dataset and revealed such details:
Automatically set threshold at doublet score = 0.53
Detected doublet rate = 0.4%
Estimated detectable doublet fraction = 17.2%
Overall doublet rate:
	Expected   = 10.0%
	Estimated  = 2.5%

![Khaliq-2022-doublets](https://user-images.githubusercontent.com/103033237/195996555-c16f14e2-30b7-471b-9370-0c20b65e0432.png)
Histogram comparing observed doublets VS simulates doublets

![Khaliq-2022-scrublet](https://user-images.githubusercontent.com/103033237/195996591-4db0980f-8c08-4d4b-bf71-7d843e132ab0.png)
Comparing observed doublets VS simulates doublets

![Khaliq-2022-doublet-score-UMAP](https://user-images.githubusercontent.com/103033237/195996601-f68bc521-a44b-4e74-a5d5-dcc9bfde8274.png)
UMAP with doublets 

#### Cell-Cycle Scoring and Regression

We have identified cells that are going through the S and G2M phases of the cell cycle using score_genes_cell_cycle function in scanpy and list of genes from regev_lab_cell_cycle_genes.txt 
![Khaliq-2022-cell-cycle-score](https://user-images.githubusercontent.com/103033237/195999664-1d4a6fcf-4e02-480b-b407-4ac4b9f03b01.png)

#### Sex covariates
We have identified sex covariates in our dataset:
![Khaliq-22-sex-cov](https://user-images.githubusercontent.com/103033237/198560080-60214c62-4637-4f4f-a4d9-812d616dce53.png)

![Khaliq-2022-sex-cov](https://user-images.githubusercontent.com/103033237/198560102-5dc89ff2-f1d4-4395-8e96-9223ba6491d3.png)


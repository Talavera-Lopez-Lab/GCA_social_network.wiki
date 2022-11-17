#### General Info

This Wiki page describes the first steps of the Joanito-2022 data processing.

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 25th of October 2022

#### Data Source

The raw data was found in the paper [Joanito-2022]( https://www.nature.com/articles/s41588-022-01100-4) and then requested from itan.lab.sg@gmail.com and downloaded from the Synapse archive from [this link.](https://www.synapse.org/#!Synapse:syn26844071/wiki/615389).

The data was downloaded in the 5ha format and CSV metadata. The first step was to create an anndata file. The anndata file will be uploaded to the Helmholtz Cluster.

#### Basic Quality Check

Before the QC analysis, the normal (healthy) control samples were filtered out. 

Visualization of basic QC metrics:
![Joanito-2022-QC](https://user-images.githubusercontent.com/103033237/198568034-4a93a4e8-3304-4ad7-aa07-96b9f82455cd.png)

Visualization of basic QC metrics by cell type:
![Joanito-2022-by-cell-type](https://user-images.githubusercontent.com/103033237/198568142-01409cc0-6d3e-42b6-80db-37d60d4e4b32.png)

Visualization of basic QC metrics by MSS:
![Joanito-2022-QC-by_MSS](https://user-images.githubusercontent.com/103033237/198568214-cd800ac7-8a01-45ab-958b-ff761fb3c2ce.png)

Visualization of basic QC metrics by colon part:
![Joanito-2022-QC-by-colon-part](https://user-images.githubusercontent.com/103033237/198568388-b2845edd-4775-485a-a0fe-aedaaa9baf13.png)

Visualization of basic QC metrics by tumour stage:
![Joanito-2022-QC-by-tumor-stage](https://user-images.githubusercontent.com/103033237/198568410-3056e614-b124-4fbf-880b-b5c781aa542a.png)

Visualization of basic QC metrics by the patient:
![Joanito-2022-n-genes-by-sample](https://user-images.githubusercontent.com/103033237/198568462-b9aa90a3-5a0e-40e5-96fc-032acc7c888d.png)
![Joanito-2022-counts-by-sample](https://user-images.githubusercontent.com/103033237/198568478-48d5ca80-7932-4753-85a4-aa43856a84b6.png)
![Joanito-2022-mt-by-sample](https://user-images.githubusercontent.com/103033237/198568500-837076ff-edad-46b3-b2fa-aa44964cb167.png)

**Conclusion:** Besides requesting the raw data, authors have already filtered this data in some unusual way (probably by the percentage of mitochondrial genes in different cell types). We should take this fact into account in our further analysis. 

#### Sex Covariate
![Joanito-2022-sex-cov](https://user-images.githubusercontent.com/103033237/198569112-b8516d60-cb73-44a2-81e2-0bda82288127.png)
![Joanito-22-sex-cov](https://user-images.githubusercontent.com/103033237/198569131-da8a1657-26b0-45bf-95e4-ff72db975974.png)
**Conclusion:** seems normal :)

#### Filtering

We have filtered the data by the gene numbers (200 < genes by counts < 4000): 
![Joanito-2022-filtered-by-genes](https://user-images.githubusercontent.com/103033237/198569434-08350a37-92f3-4076-9209-87f990fa08a1.png)
![Joanito-2022-filtered-by-genes2](https://user-images.githubusercontent.com/103033237/198569464-91d4c51d-abc5-4339-93dd-5032ea7816bf.png)

Then we have also filtered the data by the counts numbers (total counts < 20000): 
![Joanito-filtered-by-counts(20K)](https://user-images.githubusercontent.com/103033237/202478172-33af2aa9-ae38-4359-8474-6a029ca65602.png)
![Joanito-filtered-by-counts(20K)2](https://user-images.githubusercontent.com/103033237/202478229-0202a4fa-3b0a-4e4b-9032-2719ff76be13.png)


#### UMAP

We have created UMAP plots with filtered data
UMAP by quality parameters:
![Joanito-UMAP-QC](https://user-images.githubusercontent.com/103033237/202478491-45359c36-f512-4c77-ba87-686eb136cbfd.png)

UMAP by patients and samples:
![Joanito-UMAP-patients](https://user-images.githubusercontent.com/103033237/202478631-1c64903c-91ad-413e-a59f-5856a07688c7.png)

UMAP by cell type:
![Joanito-UMAP-cells](https://user-images.githubusercontent.com/103033237/202478707-32c0cb93-40b5-425c-b83c-f7ed0ba901ec.png)

UMAP by other parameters:
<img width="660" alt="Screenshot 2022-11-17 at 15 53 00" src="https://user-images.githubusercontent.com/103033237/202479024-f66bcf16-9f9b-4f42-8c01-b054e21e39a5.png">

<img width="733" alt="Screenshot 2022-11-17 at 15 53 21" src="https://user-images.githubusercontent.com/103033237/202479133-f994da87-3f27-4e38-adc6-cf15bf1507d5.png">

UMAP did not reveal any correlations between quality parameters and other parameters.


#### Doublets identification

We have checked the dataset on doublets presence with a scrublet package. The scrublet package simulated doublets in the Joanito-2022 dataset and revealed such details: 
Automatically set threshold at doublet score = 0.53
Detected doublet rate = 0.4%
Estimated detectable doublet fraction = 34.0%
Overall doublet rate:
	Expected   = 10.0%
	Estimated  = 1.0%
Elapsed time: 1149.6 seconds
![Joanito-scrublet](https://user-images.githubusercontent.com/103033237/202479724-f630d0d4-4ca3-4e38-be6b-eabaac2de8ff.png)
Histogram comparing observed doublets VS simulates doublets

![Joanito-filtered-by-counts(20K)](https://user-images.githubusercontent.com/103033237/202479833-f3adca9d-1a1c-485c-a36f-c05b69d01b99.png)
Comparing observed doublets VS simulates doublets

![Joanito-scrublet-umap](https://user-images.githubusercontent.com/103033237/202479908-e2eee010-de25-4c51-82c8-b02122f797d7.png)
UMAP with doublets

#### Cell-Cycle Scoring and Regression
We have identified cells that are going through the S and G2M phases of the cell cycle using score_genes_cell_cycle function in scanpy and list of genes from regev_lab_cell_cycle_genes.txt

![Joanito_S-score](https://user-images.githubusercontent.com/103033237/202480073-2ddd1e94-1ceb-431a-af2f-ee5c895bab74.png)
![Joanito-G2M-score](https://user-images.githubusercontent.com/103033237/202480104-7c953b9b-f973-42de-839e-f55a2890fd90.png)

#### Sex covariates
We have identified sex covariates in our dataset:
![Joanito-2022-sex-cov](https://user-images.githubusercontent.com/103033237/202480334-22430c3a-0a0b-4bc9-9d09-2ccb398cee06.png)
![Joanito-22-sex-cov](https://user-images.githubusercontent.com/103033237/202480352-d0994540-fe32-448b-85f6-b8da03b695a9.png)

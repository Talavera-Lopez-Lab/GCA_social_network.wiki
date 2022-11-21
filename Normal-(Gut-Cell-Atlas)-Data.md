#### General Info

This Wiki page describes the first steps of the Gut Cell Atlas data processing

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 18th of October 2022

#### Data Source

The raw data can be downloaded from Gut Cell Atlas [at this link](https://www.gutcellatlas.org/#datasets)

The data was downloaded as anndata file. 

The data was uploaded on the Helmholtz cluster in the folder /lustre/groups/talaveralopez/Colorectal_cancer/Anndata/Gut_cell_atlas_raw.h5ad


#### Filtering unwanted data

Prior quality check, we filtered out Pediatric Crohn's Disease samples and lymph node samples.

#### Data Quality Check

After filtering out unwanted data, we calculated and visualised Quality Check metrics.
![Normal-QC](https://user-images.githubusercontent.com/103033237/196389878-c6f41c60-be4c-4167-b7de-d70e759d9d2a.png)

We have also calculated and visualised QC metrics by condition.
![Normal-QC-by-region](https://user-images.githubusercontent.com/103033237/196398330-e7e92bd4-be41-4ea0-b5b5-0441ec6a0ed3.png)

QC metrics by samples:
![Control-QC-n_genes_by_counts](https://user-images.githubusercontent.com/103033237/196390546-016b731e-96ed-4f7a-b9f6-be80b9313417.png)
![Normal-QC-total-counts](https://user-images.githubusercontent.com/103033237/196390564-8ae509e1-61a4-449a-8de2-c3f9a78cbe53.png)
![Normal-QC-mito](https://user-images.githubusercontent.com/103033237/196390597-d8d586bb-6be4-4fa5-a984-a09fd8a62cad.png)
![Normal-QC-ribo](https://user-images.githubusercontent.com/103033237/196390624-02dd2e48-8c74-49b6-a403-d5502f19fc55.png)
QC metrics by intestine region:
![Normal-QC-by-region](https://user-images.githubusercontent.com/103033237/196390791-b55f4e06-e55a-4539-b27e-714b3c06a6c7.png)

QC analysis revealed that data should be cleaned. There are too many mito genes, especially in adult samples. And there also are too much variability across samples.

#### Filtering

The first filtering step was to filter by gene number. We filtered out cells with more than 4000 genes and less than 200. Our dataset, before filtering, had 381,967 cells, and after filtering by gene number, it had 361,296 cells.

QC of filtered by gene data
![Normal-filtered-by-gene](https://user-images.githubusercontent.com/103033237/196415409-8f1b4ebc-082c-438d-8675-a6cd8c85a17d.png)

QC of filtered by gene data, visualization by condition
![Normal-filtered-by-gene-diagnosis](https://user-images.githubusercontent.com/103033237/196417611-943d4432-4e02-4ab6-aa5a-2b038cf0fb11.png)

QC of filtered by gene data, visualization by intestine region 
![Normal-filtered-by-gene-region](https://user-images.githubusercontent.com/103033237/196417508-2484ba24-cbb2-4823-bb4c-124297ea4fdb.png)

 QC of filtered by gene data, visualization by samples:
![Normal-filtered-by-gene-by-samples-genes](https://user-images.githubusercontent.com/103033237/196418606-b822d0c4-f5f6-4f49-bfce-884157bfb8b2.png)
![Normal-filtered-by-gene-by-samples-counts](https://user-images.githubusercontent.com/103033237/196418634-2b191682-e94e-4e1d-af30-008dcfaab1c4.png)
![Normal-filtered-by-gene-by-samples-mito](https://user-images.githubusercontent.com/103033237/196418645-37ceb3e8-7f2c-477f-b164-e6e3e5d845ed.png)
![Normal-filtered-by-gene-by-samples-ribo](https://user-images.githubusercontent.com/103033237/196418672-b87e3395-9274-476f-b669-ac4bceb0138c.png)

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

Then we have also filtered the data by the counts numbers (total counts < 3000): 
![Joanito-2022-filtered-by-genes_and_counts](https://user-images.githubusercontent.com/103033237/198569630-32d0770a-ecd9-4db7-9ced-2bfb2d313abf.png)
![Joanito-2022-filtered-by-genes_and_counts2](https://user-images.githubusercontent.com/103033237/198569648-c8a7fb11-ee4b-4c19-886d-47681627d442.png)



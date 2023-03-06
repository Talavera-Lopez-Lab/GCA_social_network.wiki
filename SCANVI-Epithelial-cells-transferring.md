This Wiki page intends to describe the preparation process of the cells reference map.

## Input Dataset Description and Preprocessing
The input dataset consists of cells from Gut Cell Atlas, Wang-2022 stem cells (adult), and healthy and non-inflamed stem cells from the Smillie dataset (adult).  
The following script initially processed the Gut Cell Atlas dataset to eliminate disease and poor-quality cells:  
```
#Remove Pediatric Crohn Disease
control_ad_clean = control_ad[~control_ad.obs['Diagnosis'].isin(['Pediatric Crohn Disease']),:]. 
#Deleting the lymph node samples  
control_ad_clean = control_ad_clean[~control_ad_clean.obs['Region'].isin(['lymph node']),:]  
#Adding percentage of ribosomial genes  
control_ad_clean.var['ribo'] = control_ad_clean.var_names.str.startswith(("RPS","RPL"))  # annotate the group of ribosomal genes as 'ribo'  
sc.pp.calculate_qc_metrics(control_ad_clean, qc_vars=['ribo'], percent_top=None, log1p=False, inplace=True)  
#Filtering by genes  
control_ad_clean = control_ad_clean[control_ad_clean.obs.n_genes_by_counts < 5000, :]  
control_ad_clean = control_ad_clean[control_ad_clean.obs.n_genes_by_counts > 200, :]  
#Filtering by counts  
control_ad_clean = control_ad_clean[control_ad_clean.obs.total_counts < 50000, :]  
```

After that, only Epithelial (including the Stem cells) were filtered for further analysis. 

Stem Cells from Wang and Smillie dataset were renamed into 'Epithelial' in the 'CellType' column and "Stem Cell" into 'Integrated_05' column (column with cell states).

All epithelial cell states:
![Epithelial_cells_all_states](https://user-images.githubusercontent.com/103033237/220728703-f72b69a7-fd50-4863-b935-34c49e7b51be.png)

Then "I cells (CCK+)", "D cells (SST+)", "L cells (PYY+)", "K cells (GIP+)", "EC cells (NPW+)", "β cells (INS+)", "N cells (NTS+)" were renamed into 'Minor_enteroendocrine_cells' because the abundance of these cell states are low (less than 200 cells).

2 Germ cells were deleted.

All epithelial cell states after preprocessing:
![Epithelial_cells_all_donors](https://user-images.githubusercontent.com/103033237/220729451-a7ca49a1-1e99-42fe-a403-77360e640889.png)

## Reference and query datasets description:

The dataset was subset with Geosketch. 
TA (transit-amplifying cells), Enterocytes and Colonocytes were subset to 10,000 cells.

Final reference dataset:
![Reference_epithelial_after_gs](https://user-images.githubusercontent.com/103033237/220729884-3fef08d6-dff1-4f79-9eb8-4250c5c2ed71.png)

Query dataset:
![Query_epithelial](https://user-images.githubusercontent.com/103033237/220729989-61d064b3-1bff-450f-b105-3dcfde0b6579.png)

## Transferring labels from the reference dataset to the rest of the Gut Cell Atlas epithelial cells dataset:
For label transferring, the scANVI model was used. The used parameters are:
``` 
scvi.model.SCVI.setup_anndata(adata, batch_key = 'Sample_ID', labels_key = "seed_labels", layer = 'counts')  
scvi_model = scvi.model.SCVI(adata, n_latent = 50, n_layers = 3, dispersion = 'gene-batch', gene_likelihood = 'nb')  
scvi_model.train(100)  

scanvi_model = scvi.model.SCANVI.from_scvi_model(scvi_model, 'Unknown')  
scanvi_model.train(25)  
```

The results of the scANVI model:  
![scanvi_umap_epithelial_cells](https://user-images.githubusercontent.com/103033237/220715649-2002b231-4488-4edd-96fe-0ba558cd6c72.png)
1. C-scANVI - predicted labels  
2. Original labels (Integrated-05) 
3. Epithelial cells vs stem cells from Smilie and Wang datasets
4. Datsets (reference or query)  
4. Diagnosis (adult, fetal, pediatric, non-inflamed adult)  
5. Study (Gut Cell Atlas, Wang, Smillie)  

## Model validation
Comparing original cell types and predicted cell types:  
| Cell Type                          | Original Cell Number | Predicted cell label |
|:-----------------------------------|:---------------------|:---------------------|
|TA                                  |47,700                |43,288                |
|Enterocyte                          |32,745                |26,427                |
|Colonocyte                          |13,729                |15,348                |
|Proximal progenitor                 |8,580                 |12,001                |
|Stem cells                          |6,909                 |10,554                |
|BEST4+ epithelial                   |4,400                 |5,563                 |
|Goblet cell                         |3,965                 |6,933                 |
|BEST2+ Goblet cell                  |2,925                 |NA                    |
|Paneth                              |2,911                 |6,363                 |
|Distal progenitor                   |2,775                 |3,621                 |
|Stem Cell (Wang+Smillie)            |2,508                 |NA                    |
|Tuft                                |688                   |706                   |
|Minor_enteroendocrine_cells         |629                   |1,631                 |
|Microfold cell                      |430                   |NA                    |
|EC cells (TAC1+)                    |387                   |NA                    |
|EECs                                |371                   |NA                    |
|Progenitor (NEUROG3+)               |292                   |NA                    |
|M/X cells (MLN/GHRL+)               |268                   |NA                    |
|CLDN10+ cells                       |223                   |NA                    |

Heatmaps for model validation:
![scanvi_validation_heatmap_epithelial](https://user-images.githubusercontent.com/103033237/220719980-263b3ea2-ea86-48f9-8688-d3cef614eddd.png)

Models accuracy: 0.04246611545286367

# Changing the number of highly variable genes

All parameters remained the same, except for the batch key that was changed from sample id to donor id. 
Epithelial cells Batch key
![Epithelial_cells_Batch_key](https://user-images.githubusercontent.com/103033237/223070277-6dfd6e04-9270-4726-9a3c-74ca644ead6c.png)

### 3000 HVGs

UMAP with epithelial cells transferring with 3000 HVGs. 
![Epithelial_cells_UMAP_HGV_3K](https://user-images.githubusercontent.com/103033237/223070526-57cc04ff-b31e-4899-ad75-199fe780ccf3.png)
1. C-scANVI - predicted labels  
2. Original labels (Cell States) 
3. Cell Types
4. Datsets (reference or query)
5. Diagnosis (adult, fetal, pediatric, non-inflamed adult) 
6. Study (Gut Cell Atlas, Wang, Smillie) 
7. Donor ID

Validation Heatmap:
![Epithelial_cells_Heatmap_HGV_3K](https://user-images.githubusercontent.com/103033237/223071168-7d40fe39-1353-4166-bb74-c6f02f66c872.png)

### 5000 HVGs

UMAP with epithelial cells transferring with 5000 HVGs. 
![Epithelial_cells_UMAP_HGV_5K](https://user-images.githubusercontent.com/103033237/223071495-5acea460-a8f9-40d3-a6f6-686bcdbf79a2.png)
1. C-scANVI - predicted labels  
2. Original labels (Cell States) 
3. Cell Types
4. Datsets (reference or query)
5. Diagnosis (adult, fetal, pediatric, non-inflamed adult) 
6. Study (Gut Cell Atlas, Wang, Smillie) 
7. Donor ID

Validation Heatmap:
![Epithelial_cells_Heatmap_HGV_5K](https://user-images.githubusercontent.com/103033237/223071425-d15f5e06-5e6c-4e34-90b3-4ba541b73294.png)

### 7000 HVGs

UMAP with epithelial cells transferring with 7000 HVGs. 
![Epithelial_cells_UMAP_HGV_7K](https://user-images.githubusercontent.com/103033237/223071685-cccb3247-8474-456e-abd0-ab3a98434c9a.png)
1. C-scANVI - predicted labels  
2. Original labels (Cell States) 
3. Cell Types
4. Datsets (reference or query)
5. Diagnosis (adult, fetal, pediatric, non-inflamed adult) 
6. Study (Gut Cell Atlas, Wang, Smillie) 
7. Donor ID

Validation Heatmap:
![Epithelial_cells_Heatmap_HGV_7K](https://user-images.githubusercontent.com/103033237/223071644-c871e26b-5c15-4bd6-bc2d-e13e2542b245.png)


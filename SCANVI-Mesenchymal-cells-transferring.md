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
After that, only Mesenchymal and external Stem cells were filtered for further analysis. 

All mesenchymal cell states:
![All_mesenchymal_cell_states](https://user-images.githubusercontent.com/103033237/223076882-a92b0288-7340-4c7f-9a06-dee096b36c52.png)

Germ cells were deleted.

All mesenchymal cell states after preprocessing:
![All_mesenchymal_cell_states_after_filtering](https://user-images.githubusercontent.com/103033237/223076962-170e8f3c-a34e-4581-8156-0f55bbf921d8.png)

## Reference and query datasets description:

The dataset was subset with Geosketch. 
Mesoderm 2 (ZEB2+), Mesoderm 1 (HAND1+), SMC (PLPP2+), Stromal 3 (C7+) and Stromal 1 (ADAMDEC1+) were subseted to 10,000 cells.

Final reference dataset:
![Mesenchymal_cells_after_geosketch_subset](https://user-images.githubusercontent.com/103033237/223077362-54596881-54e1-4d7b-be38-ff6d3ca9e5f0.png)

Query dataset:
![mesenchymal_query](https://user-images.githubusercontent.com/103033237/223077595-ab0118ba-a3ae-4d39-a194-6b8208644243.png)

## Transferring labels from the reference dataset to the rest of the Gut Cell Atlas mesenchymal cells dataset:

Prior to the label transfer, the 3000 highly variable genes were identified with the seurat_v3 model. The batch key is 'Donor_ID'.

For label transferring, the scANVI model was used. The used parameters are:
``` 
scvi.model.SCVI.setup_anndata(adata, batch_key = 'Donor_ID', labels_key = "seed_labels", layer = 'counts')  
scvi_model = scvi.model.SCVI(adata, n_latent = 50, n_layers = 3, dispersion = 'gene-batch', gene_likelihood = 'nb')  
scvi_model.train(100)  

scanvi_model = scvi.model.SCANVI.from_scvi_model(scvi_model, 'Unknown')  
scanvi_model.train(25)  
```

The results of the scANVI model:  
![Mesenchymal_UMAP](https://user-images.githubusercontent.com/103033237/223078466-00ec04b7-52b9-4c40-97e5-ea2de395fc7c.png)
1. C-scANVI - predicted labels  
2. Original labels (Cell States) 
3. Cell Types
4. Datsets (reference or query)
5. Diagnosis (adult, fetal, pediatric, non-inflamed adult) 
6. Study (Gut Cell Atlas, Wang, Smillie) 
7. Donor ID

## Model validation
Comparing original cell types and predicted cell types:    
| Cell Type                          | Original Cell Number | Predicted cell label |
|:-----------------------------------|:---------------------|:---------------------|
|Mesoderm 2 (ZEB2+)                  |34,731                |31,763                |
|Mesoderm 1 (HAND1+)                 |29,399                |27,197                |
|SMC (PLPP2+)                        |13,156                |13,456                |
|Stromal 3 (C7+)                     |12,412                |13,291                |
|Stromal 1 (ADAMDEC1)                |11,296                |14,841                |
|cycling stromal                     |8,751                 |10,080                |
|Stromal 2 (NPY+)                    |6,715                 |6,802                 |
|SMC (PART1/CAPN3+)                  |5,714                 |6,247                 |
|myofibroblast (RSPO2+)              |5,634                 |6,469                 |
|Stromal 2 (CH25H+)                  |5,608                 |5,859                 |
|Immature pericyte                   |4,511                 |5,557                 |
|Stromal 3 (KCNN3+)                  |4,402                 |5,147                 |
|Transitional Stromal 3 (C3+)        |3,636                 |3,801                 |
|Contractile pericyte (PLN+)         |2,634                 |2,764                 |
|Stem_Cells_ext                      |2,508                 |3,001                 |
|Stromal 1 (CCL11+)                  |1,728                 |NA                    |
|ICC                                 |1,404                 |NA                    |
|Mesothelium                         |1,034                 |2,018                 |
|angiogenic pericyte                 |994                   |NA                    |
|Mesothelium (RGS5+)                 |869                   |NA                    |
|Pericyte                            |275                   |NA                    |
|myofibroblast                       |248                   |NA                    |
|FDC                                 |177                   |NA                    |
|T reticular                         |158                   |NA                    |
|mLN Stroma (FMO2+)                  |129                   |NA                    |
|mLTo                                |123                   |NA                    |
|Mesothelium (PRG4+)                 |25                    |NA                    |
|Stromal 4 (MMP1+)                   |20                    |NA                    |

Heatmaps for model validation:
![Mesenchymal_heatmap](https://user-images.githubusercontent.com/103033237/223083404-8f90790d-6c29-4400-ba7d-6c9876a64567.png)

Models accuracy: 0.025515973542734043
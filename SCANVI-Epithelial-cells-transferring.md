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

## Reference and query datasets description:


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

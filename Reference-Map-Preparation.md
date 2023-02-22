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
## Cell types visualisation  
Cell types from all donors:
![All_donors_cell_types](https://user-images.githubusercontent.com/103033237/219064302-cf7878a4-5b7c-4ae9-9bba-98ea68f496f0.png)

Considering the difference between cell types availability in adult, fetal, and pediatric data, I decided to split the dataset by the donor's age and visualise each age group separately.

Adult cell types: 
![Adult_cell_types](https://user-images.githubusercontent.com/103033237/219064548-4a0e2718-2771-4e72-a372-0985a7d8ce74.png)

Fetal cell types:
![Fetal_cell_types](https://user-images.githubusercontent.com/103033237/219064627-225cf9ca-e163-445c-b014-9d8eda3c943c.png)

Pediatric cell types:
![Pediatric_cell_types](https://user-images.githubusercontent.com/103033237/219064711-964832de-118e-4b8b-8138-429e0afc179b.png)

## Data subset with Geosketch:

### Adult data set  
The adult dataset was subset by such parameters: Epithelial cell - 10,000; Plasma cells - 10,000. And other cell types were left in their initial quantity.

Adult dataset after Geosketch subset:
![Adult_after_gs](https://user-images.githubusercontent.com/103033237/219085042-44881314-5b6a-48a8-958a-ed6d96aad432.png)

The fetal dataset was subset by parameters: Epithelial cell - 10,000; Mesenchymal cells - 10,000; Neuronal - 9000. And other cell types were left in their initial quantity.

Fetal dataset after Geosketch subset:
![Fetal_after_gs](https://user-images.githubusercontent.com/103033237/219085275-d2dbc520-352a-41f8-9047-fda950f16250.png)

The pediatric dataset was left in its initial condition. 

All three datasets together:
![Final_reference](https://user-images.githubusercontent.com/103033237/219086017-ec27abf3-6cfb-4b9c-9cd3-018453d7042b.png)

## Transferring labels from the reference dataset to the rest of the Gut Cell Atlas dataset

For label transferring, the scANVI model was used. The used parameters are:
``` 
scvi.model.SCVI.setup_anndata(adata, batch_key = 'Sample_ID', labels_key = "seed_labels", layer = 'counts')  
scvi_model = scvi.model.SCVI(adata, n_latent = 50, n_layers = 3, dispersion = 'gene-batch', gene_likelihood = 'nb')  
scvi_model.train(100)  

scanvi_model = scvi.model.SCANVI.from_scvi_model(scvi_model, 'Unknown')  
scanvi_model.train(25)  
```

The results of the scANVI model:  
![UMAP_scANVI](https://user-images.githubusercontent.com/103033237/219612105-b5f1bec0-ecbd-4c47-924d-c14358314747.png)
1. C-scANVI - predicted labels  
2. Original labels  
3. Datsets (reference or query)  
4. Diagnosis (adult, fetal, pediatric, non-inflamed adult)  
5. Study (Gut Cell Atlas, Wang, Smillie)  

Additionally, the second model was trained a little longer with such parameters:
``` 
scvi.model.SCVI.setup_anndata(adata, batch_key = 'Sample_ID', labels_key = "seed_labels", layer = 'counts')  
scvi_model = scvi.model.SCVI(adata, n_latent = 50, n_layers = 3, dispersion = 'gene-batch', gene_likelihood = 'nb')  
scvi_model.train(150)  

scanvi_model = scvi.model.SCANVI.from_scvi_model(scvi_model, 'Unknown')  
scanvi_model.train(50)  
```

The results of the scANVI model (longer training):  
![UMAP_after_scanvi_150](https://user-images.githubusercontent.com/103033237/219618851-079dd736-8c7e-4a5a-ad2f-89d01074d96b.png)
1. C-scANVI - predicted labels  
2. Original labels  
3. Datsets (reference or query)  
4. Diagnosis (adult, fetal, pediatric, non-inflamed adult)  
5. Study (Gut Cell Atlas, Wang, Smillie)  

## Model validation

Comparing original cell types and predicted cell types:  
| Cell Type       | Original Cell Number | Predicted cell label (short training) | Predicted cell label (long training)  |
|:----------------|:---------------------|:--------------------------------------|:--------------------------------------|
|Mesenchymal      |155,794               |155,469                                |155,760                                |
|Epithelial       |129,929               |101,610                                |104,018                                |
|Neuronal         |17,594                |17,721                                 |17,671                                 |
|T cells          |17,394                |17,417                                 |17,413                                 |
|Plasma cells     |16,445                |47,136                                 |44,713                                 |
|Endothelial      |13,082                |13,184                                 |13,167                                 |
|B cells          |11,381                |11,465                                 |11,384                                 |
|Myeloid          |9,820                 |9,856                                  |9,842                                  |
|Stem Cell        |2,508                 |NA                                     |NA                                     |
|Red blood cells  |1,346                 |1,435                                  |1,325                                  |

I also prepared heatmaps for models validation:  

Shorter training:  
![Model_100_validation](https://user-images.githubusercontent.com/103033237/219631911-cc0be8ef-170d-495f-aef3-b4e661e038fd.png)

Longer training:  
![Model_150_validation](https://user-images.githubusercontent.com/103033237/219632024-ca6534d3-f596-4c34-8e54-30100c466030.png)

Models accuracy:  
Shorter training - Acc: 0.8625820359026147  
Longer training - Acc: 0.8694513353566413

# Model 2 - the same model but with modified reference dataset
For the second model, the reference dataset was modified in order to achieve greater accuracy. The number of plasma cells was reduced from 10,000 to 2,000. The data subset was performed with GeoSketch. 

Cell types abundance in the reference dataset (all donors age):
![Reference_all_donors_2_less_plasma](https://user-images.githubusercontent.com/103033237/220599424-956d6020-8198-4ed7-a576-4dc80727af17.png)

Query dataset:
![Query_2_less_plasma](https://user-images.githubusercontent.com/103033237/220600102-6a8828f8-3f70-4545-beda-21a6fd2eab43.png)

For label transferring, the scANVI model was used. The used parameters are:
``` 
scvi.model.SCVI.setup_anndata(adata, batch_key = 'Sample_ID', labels_key = "seed_labels", layer = 'counts')  
scvi_model = scvi.model.SCVI(adata, n_latent = 50, n_layers = 3, dispersion = 'gene-batch', gene_likelihood = 'nb')  
scvi_model.train(100)  

scanvi_model = scvi.model.SCANVI.from_scvi_model(scvi_model, 'Unknown')  
scanvi_model.train(25)  
```
The results of the scANVI model:
![UMAP_scanvi_less_plasma](https://user-images.githubusercontent.com/103033237/220712098-0538a895-0bc6-4be3-8934-c8df96bc4e4f.png)
1. C-scANVI - predicted labels  
2. Original labels  
3. Datsets (reference or query)  
4. Diagnosis (adult, fetal, pediatric, non-inflamed adult)  
5. Study (Gut Cell Atlas, Wang, Smillie)

## Model validation

Comparing original cell types and predicted cell types:  
| Cell Type       | Original Cell Number | Predicted cell label |
|:----------------|:---------------------|:---------------------|
|Mesenchymal      |155,794               |155,759               |
|Epithelial       |129,929               |136,185               |
|Neuronal         |17,594                |17,622                |
|T cells          |17,394                |17,377                |
|Plasma cells     |16,445                |12,613                |
|Endothelial      |13,082                |13,121                |
|B cells          |11,381                |11,413                |
|Myeloid          |9,820                 |9,836                 |
|Stem Cell        |2,508                 |NA                    |
|Red blood cells  |1,346                 |1,367                 |

Heatmaps for model validation:
![UMAP_scanvi_less_plasma](https://user-images.githubusercontent.com/103033237/220713015-7773d575-cd90-45c3-b527-95d204907bf6.png)

Models accuracy: 0.9348429094067835
This Wiki page intends to describe the preparation process of the cells reference map.

### Input Dataset Description and Preprocessing
The input dataset consists of cells from Gut Cell Atlas, Wang-2022 stem cells (adult), and healthy and non-inflamed stem cells from Smillie dataset (adult).  
The Gut Cell Atlas dataset was initially processed by the following script in order to eliminate disease and poor-quality cells:  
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
### Cell types visualization  
Cell types from all donors:
![All_donors_cell_types](https://user-images.githubusercontent.com/103033237/219064302-cf7878a4-5b7c-4ae9-9bba-98ea68f496f0.png)

Considering the difference between cell types availability in adult, fetal, and pediatric data, I decided to split dataset by the donors age and visualise each age group separately.

Adult cell types: 
![Adult_cell_types](https://user-images.githubusercontent.com/103033237/219064548-4a0e2718-2771-4e72-a372-0985a7d8ce74.png)

Fetal cell types:
![Fetal_cell_types](https://user-images.githubusercontent.com/103033237/219064627-225cf9ca-e163-445c-b014-9d8eda3c943c.png)

Pediatric cell types:
![Pediatric_cell_types](https://user-images.githubusercontent.com/103033237/219064711-964832de-118e-4b8b-8138-429e0afc179b.png)

### Data subset with Geosketch:
10,000 cells were used for Geosketch in each dataset.

Adult dataset after Geosketch subset:
![Adult_after_gs](https://user-images.githubusercontent.com/103033237/219067978-c14052e5-6d97-4e67-ab0b-eb1635edff1f.png)

Fetal dataset after Geosketch subset:
![Fetal_after_gs](https://user-images.githubusercontent.com/103033237/219068143-c6a67cda-88e5-4f21-9296-91917d002800.png)

Pediatric dataset after Geosketch subset:
![Pediatric_after_gs](https://user-images.githubusercontent.com/103033237/219068362-5faaaf89-e45e-4c10-add9-c9a080f701c9.png)


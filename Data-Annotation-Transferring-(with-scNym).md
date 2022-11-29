# General Info
This Wiki page describes the annotation transferring from Gut Cell Atlas data to Joanito-2022 colorectal cancer data using the scNym package.

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 29th of November 2022

This Wiki page contains two sections: 
* Transferring annotation from three random adult donors from the Gut Cell Atlas dataset to Joanito-2022 colorectal cancer data
* Transferring annotation of all donors from the Gut Cell Atlas dataset to Joanito-2022 colorectal cancer data

# Three donors
Transferring annotation from three random adult donors from the Gut Cell Atlas dataset to Joanito-2022 colorectal cancer data

## Preparation of Gut Cell Atlas Data
Gut Cell Atlas data were first filtered by such parameters:
* Deleting Pediatric Crohn's Disease cells
* Deleting cells from lymph node
* Filtering by gene number (deleting cells with less than 200 and more than 5000 genes)
* Filtering by counts number (deleting cells with more than 50000 genes)
* Three donors were chosen: A33 (414C), A34 (417C), and A32 (411C).

## Three donors' data description
Cell types in the three chosen donors
![Three_doonors_cell_atlas](https://user-images.githubusercontent.com/103033237/204663664-bd97b468-f750-42cf-bbee-086b79cfb682.png)

Cell types in each donor separately
![Cell_types_by_donors](https://user-images.githubusercontent.com/103033237/204663847-8bc79c5f-1271-4814-bf7c-be10904f10be.png)

Cell types in each donor separately (stacked plot)
![Cell_types_by_donors_stacked](https://user-images.githubusercontent.com/103033237/204663913-02b48fda-12c1-4f18-a630-d76a4d1aaf9d.png)

Cell types in the three chosen donors:  
Epithelial      59661   
Plasma cells    12903   
Mesenchymal      4420  
Endothelial      3697  
Myeloid          1299   
T cells           682  
B cells           543  
Neuronal          183  

## Preparation of Joanito Data
Joanito data were first filtered by such parameters:
* Deleting non-tumour samples
* Filtering by gene number (deleting cells with less than 200 and more than 4000 genes)
* Filtering by counts number (deleting cells with more than 20000 genes)

## Preparation of both datasets for scNym

* The 'domain_label' columns were added to both datasets. The column contains "target_" or "train_" + sample name. The data is categorical.
* Additionally, I added the 'cell_states' column to both datasets, which contains cell types from the reference dataset and "Unlabeled" from query datasets
* The reference and query datasets were merged
* The extra columns were deleted
* The data was logP1 normalized

## Model training and prediction

The model was trained with such parameters:  
scnym.api.scnym_api(  
    adata = REF_QUERY,  
    task = 'train',  
    groupby = 'cell_states',  
    domain_groupby='domain_label',  
    out_path = 'path',  
    config = 'new_identity_discovery',  
)  

The labels prediction was performed with such parameters:  
scnym.api.scnym_api(  
    adata=REF_QUERY,  
    task='predict',  
    key_added='scNym',  
    trained_model='path',  
    out_path='path/.scnym_output',  
    config='new_identity_discovery',  
)  

## Model's results
UMAP with both datasets that contain: a) labels predicted by scNym, b) scNym confidence, c) initial cell types from Gut Cell Atlas, d) reference and query objects, e) initial cell types from Joanito data (to check the scNym prediction)
![3donors_to_joanito_umap2](https://user-images.githubusercontent.com/103033237/204667796-0fa06faf-8742-4b39-a418-93031ec8414e.png)  

Cell types predicted by scNym (both objects):   
Epithelial      191842   
Plasma cells     25127   
Mesenchymal       9426   
Myeloid           5227   
Endothelial       2327   
Neuronal             8   
B cells              2   

Cell types predicted by scNym (only query objects):   
Epithelial      121967  
Plasma cells     13638  
Mesenchymal       8327  
Myeloid           5106  
Endothelial       1526  
Neuronal             7 


 
# General Info
This Wiki page describes the annotation transferring from Gut Cell Atlas data to Joanito-2022 colorectal cancer data using the scNym package.

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 29th of November 2022

This Wiki page describes transferring annotation of all donors from the Gut Cell Atlas dataset to Joanito-2022 colorectal cancer data

## Preparation of Gut Cell Atlas Data
Gut Cell Atlas data were first filtered by such parameters:
* Deleting Pediatric Crohn's Disease cells
* Deleting cells from lymph node
* Filtering by gene number (deleting cells with less than 200 and more than 5000 genes)
* Filtering by counts number (deleting cells with more than 50000 genes)

## Gut Cell Atlas data description
Cell types in the dataset
![GCA_cell_types](https://user-images.githubusercontent.com/103033237/205052765-be74bf32-3be4-4907-9b4e-dd3f51b36168.png)

Cell types in the dataset:  
Mesenchymal        155794  
Epithelial         129929  
Neuronal            17594  
T cells             17394  
Plasma cells        16445  
Endothelial         13082  
B cells             11381  
Myeloid              9820  
Red blood cells      1346  

Cell types in each donor separately
![GCA_cell_types_by_donor](https://user-images.githubusercontent.com/103033237/205052807-747fe504-45f2-43f4-a58b-9b36c859e061.png)

Cell types in each donor separately (stacked plot)
![GCA_cells_by_donor_stacked](https://user-images.githubusercontent.com/103033237/205052870-7e5f642f-e0e3-4304-a8a4-e409ab46d0df.png)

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
UMAP with both datasets that contain:  
a) labels predicted by scNym,  
b) scNym confidence,  
c) initial cell types from Gut Cell Atlas,  
d) reference and query objects,  
e) initial cell types from Joanito data (to check the scNym prediction)
![UMAP_GCA_to_Joanito](https://user-images.githubusercontent.com/103033237/205055291-a5b87764-e94c-41b7-a5cd-08f09d3840b9.png)

Cell types predicted by scNym (both objects):  
Mesenchymal        441890  
Epithelial          81326  
Plasma cells          136  
Red blood cells         4  

Cell types predicted by scNym (only query objects):  
Mesenchymal     143406  
Epithelial        7134  
Plasma cells        31  
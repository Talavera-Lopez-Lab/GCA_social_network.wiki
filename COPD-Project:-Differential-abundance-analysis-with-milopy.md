This Wiki page describes the differential abundance testing on single-cell data using k-nearest neighbor graphs package `milopy`.

**Created by:** Anna Maguza

**Date:** 30th March 2023

## Data description:
The input anndata file was prepared by Dr Carlos Talavera-López and contained cells from the four groups of patients healthy_control, COPD_control, healthy_iav, and COPD_iav. Additionally, the data has cell types based on the SCANVI prediction and leiden clustering. Furthermore, the column with samples were created by merging donor and patient's group columns.  

## Goal of the task

The goal was to analyse the change in the cell types among 4 different conditions: healthy_control, COPD_control, healthy_iav, and COPD_iav. To perform this task all analysis was performed by pairwise comparisons between each pair of groups. This resulted in a total of six comparisons:  

Healthy control vs. COPD  
Healthy control vs. Influenza-infected  
Healthy control vs. COPD+influenza  
COPD vs. Influenza-infected  
COPD vs. COPD+influenza  
Influenza-infected vs. COPD+influenza  

## General Pipeline Description  

1. Build KNN graph:  
`sc.pp.neighbors(adata, n_neighbors=k, n_pcs=d)`  
This line uses Scanpy's function to build a KNN graph for the given dataset using the specified number of neighbors (k) and PCA dimensions (d). The used parameters are d = 30 and k = 50 (the parameters were taken from the milopy tutorial).  

2. Construct neighborhoods:  
`milo.make_nhoods(adata, prop=0.1)`  
This step assigns cells to a set of representative neighborhoods on the KNN graph. The proportion of cells to sample as index cells is set to 0.1.  

3. Count cells in neighborhoods:  
`milo.count_nhoods(adata, sample_col="sample")`  
This step counts the number of cells from each sample in each neighborhood. The sample information is provided in the adata.obs field.  

4. Differential abundance testing with Generalized Linear Model (GLM):  
`adata.obs["stage_continuous"] = adata.obs["group"].cat.codes`  
`milo.DA_nhoods(adata, design="~stage_continuous")`  
Here, the "stage" is converted to a continuous variable for testing differential abundance over time. The differential abundance test is performed using a GLM.  

5. Visualize results on embedding:  
`milopy.utils.build_nhood_graph(adata)`  
`milopl.plot_nhood_graph(adata, alpha=0.01, min_size=2)`  
This part of the code visualizes the differential abundance results on the single-cell embedding. It builds an abstracted graph of neighborhoods, where each node represents a neighborhood, and edges indicate how many cells two neighborhoods have in common.  

6. Visualize results by cell type:  
`milopy.utils.annotate_nhoods(adata, anno_col='leiden_states')`  
`sc.pl.violin(adata.uns['nhood_adata'], "logFC", groupby="nhood_annotation", rotation=90, show=False)`  
This section of the code visualizes the differential abundance results by cell type. It assigns a cell type label to each neighborhood based on the most abundant cell type within the neighborhood. It then plots the fold changes in a violin plot, grouped by the assigned cell type label.  

## Results of the Analysis:
**Healthy control vs. COPD**
![Healthy_control_vs _COPD](https://user-images.githubusercontent.com/103033237/228841619-9707c231-a2e1-4742-b79e-c9a82166bdd5.png)

**Healthy control vs. Influenza-infected**
![Healthy control vs  Influenza-infected](https://user-images.githubusercontent.com/103033237/228841716-4838b104-f336-4ebb-a2bb-487e4a9eb806.png)

**Healthy control vs. COPD+influenza**
![Healthy control vs  COPD+influenza](https://user-images.githubusercontent.com/103033237/228841790-9d7be1ac-3e1f-46dd-991c-cf73781fbc14.png)

**COPD vs. Influenza-infected**
![COPD vs  Influenza-infected](https://user-images.githubusercontent.com/103033237/228841845-6a0e218f-6b05-413a-ab74-f61d1bde99c7.png)

**COPD vs. COPD+influenza**
![COPD vs  COPD+influenza](https://user-images.githubusercontent.com/103033237/228841938-27e19fd9-fae3-449c-9eb2-f1c2114e36cb.png)

**Influenza-infected vs. COPD+influenza**
![Influenza-infected vs  COPD+influenza](https://user-images.githubusercontent.com/103033237/228842013-4846e972-b3e8-49de-9dc3-7a31c2324ff6.png)



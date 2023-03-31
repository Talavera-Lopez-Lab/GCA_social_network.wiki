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
This line uses Scanpy's function to build a KNN graph for the given dataset using the specified number of neighbors (k) and PCA dimensions (d). The used parameters were k=20 and d=40 and were chosen after the running of the parameters optimisation notebook.   

2. Construct neighborhoods:  
`milo.make_nhoods(adata, prop=0.5)`  
This step assigns cells to a set of representative neighborhoods on the KNN graph. The proportion of cells to sample as index cells is set to 0.5 after the parameters optimization.  

3. Count cells in neighborhoods:  
`milo.count_nhoods(adata, sample_col="sample")`  
This step counts the number of cells from each sample in each neighborhood. The sample information is provided in the adata.obs field.  

4. Differential abundance testing with Generalized Linear Model (GLM):  
`adata.obs["stage_continuous"] = adata.obs["group"].cat.codes`  
`milo.DA_nhoods(adata, design="~stage_continuous")`  
Here, the "stage" is converted to a continuous variable for testing differential abundance over time. The differential abundance test is performed using a GLM.  

5. Visualize results on embedding:  
`milopy.utils.build_nhood_graph(adata)`   
This part of the code visualizes the differential abundance results on the single-cell embedding. It builds an abstracted graph of neighborhoods, where each node represents a neighborhood, and edges indicate how many cells two neighborhoods have in common.  

6. Visualize results by cell type:  
`milopy.utils.annotate_nhoods(adata, anno_col='leiden_states')`  
`sc.pl.violin(adata.uns['nhood_adata'], "logFC", groupby="nhood_annotation", rotation=90, show=False)`  
This section of the code visualizes the differential abundance results by cell type. It assigns a cell type label to each neighborhood based on the most abundant cell type within the neighborhood. It then plots the fold changes in a violin plot, grouped by the assigned cell type label.  
Additionally, some neighborhoods were labeled as "Mixed" if the fraction of cells with the top cell type label in the neighborhood is less than 0.6. In other words, it's marking those neighborhoods where the most abundant cell type makes up less than 60% of the cells. The used code is:  
`adata.uns['nhood_adata'].obs.loc[adata.uns['nhood_adata'].obs["nhood_annotation_frac"] < 0.6, "nhood_annotation"] = "Mixed"`   

## Parameters optimization  
To chose the most appropriate parameters that will cover the whole variability of the dataset but also will keep the statistical power, the parameters optimisation procedure was performed. The procedure was performed on the 'Healthy control -- COPD infected' pair as it supposed have the biggest variability.  

1. The **first set of parameters** taken from the tutorial:  
number of neighbors (k) = 30  
PCA dimensions (d) = 50  
proportion of cells to sample (prop) = 0.1  
  
**The results:**  
P-value histogram and Volcano plot:  
![parameters_opt1](https://user-images.githubusercontent.com/103033237/229138927-22dd5668-097c-454b-997b-350f9b8cc060.png)

Neighborhood size distribution:  
![opt11](https://user-images.githubusercontent.com/103033237/229138940-13c686f0-d30a-487c-bf3e-bdf138d1171f.png)

Embedding with neighborhood graph:  
![opt2](https://user-images.githubusercontent.com/103033237/229138946-bad01e96-6fe3-4995-a4c0-056ae5597650.png)

Violin plots for differential abundance results by cell type:  
![opt3](https://user-images.githubusercontent.com/103033237/229139027-ec20a13b-9374-40aa-b822-7c78e7570a63.png)

Number of neighbours with FDR < 0.05 & p-value < 0.05 & logFC > 0.5 -- 374 cells  

2. The **second set of parameters**:  
number of neighbors (k) = 20  
PCA dimensions (d) = 40  
proportion of cells to sample (prop) = 0.1  
  
**The results:**  
P-value histogram and Volcano plot:  
![opt21](https://user-images.githubusercontent.com/103033237/229139596-496b8172-6447-41a4-b298-0bb327dac521.png)

Neighborhood size distribution:  
![opt22](https://user-images.githubusercontent.com/103033237/229139624-de3e38e3-3d9a-4ded-ba15-3bf6576501d3.png)

Embedding with neighborhood graph:  
![opt23](https://user-images.githubusercontent.com/103033237/229139650-8a1db0e9-fa53-4cba-a27c-1d02040af196.png)

Violin plots for differential abundance results by cell type:  
![opt24](https://user-images.githubusercontent.com/103033237/229139663-ce4d9312-5061-4b42-9637-931906f4b974.png)

Number of neighbours with FDR < 0.05 & p-value < 0.05 & logFC > 0.5 -- 417 cells  

3. The **third set of parameters**:  
number of neighbors (k) = 30  
PCA dimensions (d) = 50  
proportion of cells to sample (prop) = 0.5  
  
**The results:**  
P-value histogram and Volcano plot:  
![opt31](https://user-images.githubusercontent.com/103033237/229140420-41359a5c-6c52-458a-ba21-f9e894f0d21d.png)

Neighborhood size distribution:  
![opt32](https://user-images.githubusercontent.com/103033237/229140435-3420db5b-5ad8-497e-a43e-23ff31c793d2.png)

Embedding with neighborhood graph: 
![opt33](https://user-images.githubusercontent.com/103033237/229140515-80990917-37e4-4a97-b995-2ced27de1fc6.png)  

Violin plots for differential abundance results by cell type:  
![opt34](https://user-images.githubusercontent.com/103033237/229140565-f8531b76-465c-42f6-8004-26297228b1f1.png)

Number of neighbours with FDR < 0.05 & p-value < 0.05 & logFC > 0.5 -- 1200 cells  

## Results of the Analysis:
**Healthy control vs. COPD control**
![healthy_ctrl_vs_copd_ctrl](https://user-images.githubusercontent.com/103033237/229141621-b330d4bb-9ca9-4174-8573-7e6d7619f072.png)

**Healthy control vs.  Healthy influenza-infected**
![healthy_ctrl_vs_healthy_iav](https://user-images.githubusercontent.com/103033237/229141711-44fdb77d-f5dd-469a-b630-7474a3c48831.png)

**Healthy control vs. COPD+influenza**
![healthy_ctrl_vs_copd_iav](https://user-images.githubusercontent.com/103033237/229141792-3a3755a3-a9be-4c31-9bb1-c5885cf9ff73.png)

**COPD control vs. Healthy influenza-infected**
![copd_ctrl_vs_healthy_iav](https://user-images.githubusercontent.com/103033237/229141885-81368c67-91c1-4f0e-9c54-8e37ee108aee.png)

**COPD control vs. COPD+influenza**
![copd_ctrl_vs_copd_iav](https://user-images.githubusercontent.com/103033237/229141972-45523732-e205-4d95-a3c9-c12157c1782d.png)

**Healthy influenza-infected vs. COPD+influenza**
![healthy_iav_vs_copd_iav](https://user-images.githubusercontent.com/103033237/229142057-da177b65-558c-40ec-9a32-b3a385f5ee4b.png)




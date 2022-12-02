# General Info
This Wiki page describes the SCVI correction for Gut Cell Atlas data and identification of the gene scores for stem cells.

Author - Anna Maguza

Location - ICB, Helmholtz Zentrum Munich

Date - 2th of December 2022

## Preparation of Gut Cell Atlas Data
Gut Cell Atlas data were first filtered by such parameters:
* Deleting Pediatric Crohn's Disease cells
* Deleting cells from lymph node
* Filtering by gene number (deleting cells with less than 50 and more than 5000 genes)
* Filtering by counts number (deleting cells with more than 50000 genes)
* Identification of highly variable genes with "seurat_v3" and batch key "sample". Additionally, I added span =1 parameter, because I had an error "ValueError: b'There are other near singularities as well. 0.090619\n'"

## SCVI correction
The chosen parameters for SCVI were 3 layers neural network, negative binomial gene likelihood and "sample" as a batch

## SCVI Results
Quality parameters:
![UMAP_1_QC](https://user-images.githubusercontent.com/103033237/205310672-98b31195-6188-4fc8-9be4-b1bec8713164.png)

Donors:
![UMAP_2_Donors](https://user-images.githubusercontent.com/103033237/205310731-5ad0fc59-1c5e-475a-b07d-212af6e3c96b.png)

Cell types:
![UMAP_3_cell_types](https://user-images.githubusercontent.com/103033237/205310766-dea9e055-5182-425a-b90e-1a471ec02436.png)

## Gene scores
To identify stem cells, I have used 80 stem cell markers that were found in the [CellMarker](http://xteam.xbio.top/CellMarker/index.jsp) database.

Used markers: 
Stem_cells_markers = ['CD24', 'DCLK1', 'LGR5', 'CD166', 'CD44', 'DCAMKL-1', 'SOX9', 'ACAD10', 'ACVR1C', 'ADH1C', 'ALDH1', 'ALK3', 'ARSE', 'ASCL2', 'ATP10B', 'BMI1', 'C16orf89', 'C6orf136', 'CD29', 'CDCA7', 'CFTR',
'CHMP4C', 'CHP2', 'CLDN15', 'CLDN18', 'CLDN2', 'CPA6', 'DAPK2', 'DDC', 'EFNA3', 'EPHB2', 'EPYC', 'EVPL', 'F2RL1', 'FBLN2', 'FOXD2-AS1', 'GATA6-AS1', 'GDF15', 'GJB1', 'GJB1', 'GOLT1A', 'GPX2', 'HNF1A', 'HSD17B2', 'ITPKC',
'LEFTY1', 'LHFPL3-AS2', 'LIPG', 'LY6G6D', 'MGST1', 'MSI1', 'MYOM3', 'Musashi-1', 'NOX1', 'OLFM4', 'PCSK9', 'PDZD3', 'PHLDA1', 'PKP2', 'PLAGL2', 'PLEKHH1', 'PPP1R1B', 'PTGDR', 'PTK7', 'RGMB', 'RNF157', 'RNF186', 'SFN', 'SLC27A2', 'SLC38A4', 'SLPI',
'SULT1B1', 'TAF4B', 'TANC1', 'TMEM171', 'TSPAN8', 'Telomerase Inhibitors', 'URB1-AS1', 'ZBED9', 'ZNF296']


From them, these genes were not found and ignored: ['CD166', 'DCAMKL-1', 'ACAD10', 'ACVR1C', 'ALDH1', 'ALK3', 'BMI1', 'C6orf136', 'CD29', 'CHMP4C', 'DAPK2', 'EFNA3', 'EPYC', 'EVPL', 'FOXD2-AS1', 'GATA6-AS1', 'HNF1A', 'ITPKC', 'LHFPL3-AS2', 'LIPG', 'LY6G6D', 'MSI1', 'MYOM3', 'Musashi-1', 'PCSK9', 'PDZD3', 'PKP2', 'PLEKHH1', 'PTK7', 'RNF157', 'SLC27A2', 'SLC38A4', 'TAF4B', 'Telomerase Inhibitors', 'URB1-AS1', 'ZBED9', 'ZNF296']

## The result of the gene score:
![UMAP_stem_cells_markers2](https://user-images.githubusercontent.com/103033237/205312006-2068d8c9-46ad-4e06-957a-cb9ca6584796.png)

Unfortunately, Stem Cells were not identified with this method :(

To check whether we have Stem cells, I made a UMAP with initial stem cells annotated by GCA authors. In this dataset, there are 6909 Stem Cells after filtering and 7914 before filtering.
![UMAP_stem_cells_2](https://user-images.githubusercontent.com/103033237/205313041-95b32b9a-a369-414f-bf88-c4563843a81e.png)



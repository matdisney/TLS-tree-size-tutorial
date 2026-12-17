# TLS-tree-size-tutorial

A Jupyter notebook tutorial (`tls_tree_size_tutorial.ipynb`) on measuring individual trees from terrestrial laser
scanning (TLS) point clouds, using four trees scanned in Epping Forest, UK. It covers:

1. **Tree size from the point cloud** – cleaning the cloud, tree height, DBH (circle fitting at 1.3 m) and crown extent.
2. **Batch processing** – measuring every tree and saving the results to a CSV.
3. **Quantitative structure models (QSMs)** – reading each tree's QSM cylinder mesh, working out the volume of the trunk
   and branches, plotting the QSM over the point cloud, and estimating above-ground biomass (AGB) from volume × wood
   density.
4. **From trees to a plot** – placing the trees at random in a simulated 1 ha plot, estimating AGB in t/ha, and viewing
   the canopy from above.

## Data

The data files are too large for GitHub. Download them from SharePoint:

**[TLS tree data (NEW_DATA)](https://liveuclac-my.sharepoint.com/:f:/g/personal/ucfamid_ucl_ac_uk/IgDXpqI7y7_fRpCSVsHnkxgqAfIchCGSXG67K1Uqp1wIvp0?e=Tizb3L)**

Put the files in a folder called `NEW_DATA` next to the notebook:

```
TLS-tree-size-tutorial/
├── tls_tree_size_tutorial.ipynb
└── NEW_DATA/
    ├── Epping_P1_T020_Tile_-1_-1_5.cloud.ply          # tree point cloud
    ├── Epping_P1_T020_Tile_-1_-1_5_trees_mesh.ply     # matching QSM (cylinder mesh)
    ├── Epping_P1_T024_Tile_-1_-1_12.cloud.ply
    ├── Epping_P1_T024_Tile_-1_-1_12_trees_mesh.ply
    ├── Epping_P1_T077_Tile_-1_0_9.cloud.ply
    ├── Epping_P1_T077_Tile_-1_0_9_trees_mesh.ply
    ├── Epping_P1_T113_Tile_0_-1_5.cloud.ply
    └── Epping_P1_T113_Tile_0_-1_5_trees_mesh.ply
```

The eight files take about 1.8 GB in total. For each tree there is:

* `*.cloud.ply` – the tree's segmented point cloud (binary PLY, coordinates in metres, z up);
* `*_trees_mesh.ply` – its QSM from `rayextract trees` in [raycloudtools](https://github.com/csiro-robotics/raycloudtools),
  saved as a triangle mesh.

To use your own data, change `DATA_DIR` and `FILE_PATTERN` in the notebook's settings cell.

## Requirements

Python 3 with `numpy`, `pandas`, `scipy`, `scikit-learn` and `matplotlib`, plus `plotly` (optional) for the
interactive 3D views. All are included in a standard Anaconda install.

## Running

Open `tls_tree_size_tutorial.ipynb` in Jupyter or VS Code and run all the cells in order. A full run takes a few minutes
and writes `tree_size_results.csv` and `qsm_results.csv` next to the notebook.

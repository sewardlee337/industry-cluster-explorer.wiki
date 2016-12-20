## Data Preparation 
Data to be processed and visualized by **Industry Cluster Explorer** is *not* hosted on this GitHub repository. Users must supply the datasets that they intend to visualize with the dashboard. 

## Required Data
To have a working dashboard for industry cluster analysis, the user needs to supply the following datasets:
* 2 CSV files containing panel data with industry cluster information from the time periods of interest (one dataset for the beginning of the time period, and one for the end).
* 1 CSV file with industry clusters labeled as "traded" or "local."
* A separate TopoJSON file containing geometry data for each geographic/administrative region to be mapped and analyzed.

### Industry Cluster Datasets

### Cluster Types Dataset

Prepare a CSV file with two columns. One should be labeled `cluster`, and contain names of the industry clusters to be analyzed. The column should be labeled `type`, and should indicate whether each industry cluster is "traded" or "local."

For example: 

| cluster                          | type   |
|----------------------------------|--------|
| Aerospace Vehicles and Defense   | traded |
| Agricultural Inputs and Services | traded |
| Apparel                          | traded |
| Automotive                       | traded |
| Biopharmaceuticals               | traded |
| Business Services                | traded |
| ...                              | ...    |

Please ensure that column headers `cluster` and `type` are labeled exactly as above (i.e. with no variation in capitalization and spacing, and with no extra characters). The values under the `type` column, "traded" and "local," should also not be capitalized. 
### TopoJSON Data

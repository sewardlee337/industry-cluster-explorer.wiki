## Folder Structure
In order to have a working dashboard, your the software directory structure should resemble the following:

```
├── bizcluster-dashboard
|   ├── scripts
|   | ├── calculated_metrics.R
|   ├── data 
|   | ├── topojson 
|   ├── server.R
|   ├── ui.R
└──
```

**Note that the folder `data` does not exist on this GitHub repository.** Prior to running the application, create the folder `data` and populate it with input data to be processed and visualized by the dashboard. Folder `data` should contain CSV files with industry cluster data, as well as one CSV file with clusters labeled as "traded" or "local". Folder `data/topojson` should contain a separate TopoJSON file for each geographic region that you want to visualize.

## Source Code Overview

Per the [typical structure of a Shiny web application](https://shiny.rstudio.com/tutorial/lesson1/), the heart of the app consists of a pair of R files located in the root directory: `server.R` and `ui.R`.

### ui.R


### server.R


### calculated_metrics.R
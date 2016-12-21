**Industry Cluster Explorer** is a software project developed by the [Taiwan Institute for Strategy and Competitiveness](http://tisc.nccu.edu.tw/) at [National Chengchi University](http://www.nccu.edu.tw/?locale=en) (NCCU) in Taipei. It is a dashboard designed to interactively visualize industry cluster data, allowing researchers and policymakers to easily surface and consume insights relating to regional economic productivity.

This project is led by and based on research conducted by Dr. Janet Tan at NCCU. It has benefited from gracious institutional and methodological support provided by the Institute for Strategy and Competitiveness at Harvard Business School.  

## Industry Cluster Research
An industry cluster is a geographic agglomeration of related industries and nearby upstream suppliers, downstream purchasers, industry associations, government agencies, and educational institutions. Economic research has indicated that there is a tight relationship between the presence of strong industry clusters and regional economic productivity. Industry clusters may be classified as "traded" or "local," depending on the size of the geographic market that they serve.

Substantial attention has been given to the theory of industry clusters since its exposition by Professor Michael Porter at Harvard Business School. Today, HBS leads the global [MOC Affiliate Network](http://www.isc.hbs.edu/resources/courses/moc-affiliate-network/pages/default.aspx) -- of which NCCU is a proud member -- to study and teach high-impact microeconomic phenomena such as industry clusters.

For more information on the theory of industry clusters, see:
* [Porter, Michael E. "Clusters and the New Economics of Competition." *Harvard Business Review* 76, no. 6 (November–December 1998): 77–90.](http://www.clustermapping.us/sites/default/files/files/resource/Clusters_and_the_New_Economics_of_Competition.pdf)
* [U.S. Cluster Mapping website](http://www.clustermapping.us/content/clusters-101)
* [HBS Institute for Strategy and Competitveness website](http://www.isc.hbs.edu/competitiveness-economic-development/frameworks-and-key-concepts/Pages/clusters.aspx)

## Software Design Overview
The **Industry Cluster Explorer** is written with the [R programming language](https://www.r-project.org/about.html), using the [Shiny web framework](https://shiny.rstudio.com/). These technologies were chosen after considering the relative tradeoffs between maximizing user experience by having a strong UI on the front-end, and maximizing collaboration opportunities by having a streamlined and widely-adopted set of tools on the back-end. Thanks to its wide adoption by statisticians and data scientists, the R language ecosystem strikes a strong balance between these priorities.

The design philosophy behind **Industry Cluster Explorer** is heavily influenced by the software extensions, coding style, and [data science workflow](http://r4ds.had.co.nz/) promoted by Hadley Wickham and [RStudio](https://www.rstudio.com/).

## Collaboration
Please consult lead developer Seward Lee (sewardlee337@gmail.com) for collaboration opportunities.
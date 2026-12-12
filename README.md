# Sanderling Counts in Santa Barbara, Califiornia
This repository contains the analysis for my EDS 222 final project on how average daily Sanderling counts in Santa Barbara are affected by average daily windspeeds, temperature, kelp counts, and site.

# Repository Contents
This repo contains all data and code necessary to eventually run a negative binomial regression on the effect of my 3 environmental variables on Sanderling count. The structure is as follows: 
    ├── .quarto
    ├── data
    ├── docs
    ├── output 
    └── reports/
        └── blog-post.qmd      
    ├── scratch   
        └── dataexploration.qmd         
    ├── quarto.yml 
    ├── .gitignore 
    ├── README.md            
  
  # Data 
  The data for this project was retrieved from the Santa Barbara Coastal LTER, at the following link: https://sbclter.msi.ucsb.edu/data/catalog/package/?package=knb-lter-sbc.51. 
  From this data repository, I downloaded 2 datasets: birdtransect and birdcount. These datasets contained timeseries data on the number of birds observed at a given time, as well as the various environmental conditions at that time. I cleaned these datasets, found the daily averages, and merged the datasets. This cleaned data is written into output and is read in in blogpost.qmd.

# Contributors
Natasha Clemencon-Charles

# References 
Geraldina Signa, Antonio Mazzola, Salvatrice Vizzini,
Seabird influence on ecological processes in coastal marine ecosystems: An overlooked role? A critical review, Estuarine, Coastal and Shelf Science, Volume 250, 2021, 107164, ISSN 0272-7714, https://doi.org/10.1016/j.ecss.2020.107164.

Sekercioğlu CH, Daily GC, Ehrlich PR. Ecosystem consequences of bird declines. Proc Natl Acad Sci U S A. 2004 Dec 28;101(52):18042-7. doi: 10.1073/pnas.0408049101. Epub 2004 Dec 15. PMID: 15601765; PMCID: PMC539768.

Santa Barbara LTER, UCSB, Accessed Nov 20th 2026. 

Czapanskiy, M. (2026). EDS 222: Statistics for environmental data science. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://eds-222-stats-f26.github.io/



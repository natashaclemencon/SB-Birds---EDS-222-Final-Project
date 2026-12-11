# Sanderling Counts in Santa Barbara, Califiornia
This repository contains the analysis for my EDS 222 final project on how average daily Sanderling counts in Santa Barbara are affected by average daily windspeeds, temperature, kelp counts, and site.

# Repository Contents
This repo contains all data and code necessary to eventually run a negative binomial regression on the effect of my 3 environmental variables on Sanderling count. The structure is as follows: 
    ├── .quarto
    ├── data
    ├── docs # tells Quarto to render your blog post into docs/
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



3. Write a `README.md` following the [MEDS README guidelines](https://ucsb-meds.github.io/README-guidelines/). It must include everything on the guidelines' "always include" list:
    - [ ] A short, descriptive title (not just the repository name)
    - [ ] A brief explanation of the repository's purpose
    - [ ] A concise description of the contents, including the repository structure (try `tree`)
    - [ ] Data access details: where the data come from and how someone else can get them to run your code
    - [ ] Authors or contributors
    - [ ] References and/or acknowledgements, including your data sources

Agenda June 8, 2020

1. get the friggin database done



Agenda May 21 2020
1. Review incompleteness
2.  If someone can point Nick to a .csv file containing all the records we want to join to the backbone (both georeferenced and not) that would be a great next step to test functionality.

Any input on these synonyms would be helpful:
old name > new name
Drepressariidae > Gelechiidae
Xenillidae > Liacaridae (see: https://link.springer.com/article/10.1134/S0013873819040183)
Nilionidae > Tenebrionidae (see: https://www.tandfonline.com/doi/abs/10.1080/08912963.2010.527159)
Erirhinidae > Brachyceridae

Ethmiidae were split between at least two families - how would you like me to handle this (e.g., leave it alone or get the genera and move each one to its current family)?

--


Agenda May 14 2020
1. review protocol for final harvest of GBIF/SCAN data (Evin and Lindsie)
2. resolve synonyms (Everyone)
3. review of gap analyses status (Lindsie and Erica)
4. comparing Conabio list with GBIF (Everyone)



Agenda May 7 2020
1. 
2. Timeline
    May 14th - New query screened
             - Phylum, Class incompleteness analyses for continent, countries, states
             - regions defined and made available
             - taxon-guild table complete
    May 21   - New Outline
             - Order and feeding guild incompleteness analyses for continent, countries, states and Phylum, Class Order 
               family  and feeding guild incompleteness analyses for regions
             - Intro, methods, figures
             - discuss other analyses
3. New query of GBIF-SCAN to include all records (
4. Update on incompleteness analyses


Agenda April 14 2020
1. Continue cleaning up 
    Combine GBIF directions and what Erica gives Nick to map synonyms 
2. Review of incompleteness analyses
     - extensions of incompleteness  - bee analyses present - future


Agenda March 26, 2020
1. Compare taxa from backbone and database
   A. All families matched
   B. Need to resolve species synonyms and correct large sample size misspellings (e.g. caraidae)
Neil, Katja and Nick are going to add to the feeding guilds spreadsheet
Erica is going to provide a list of names that do not match
Nick is going to add feeding guild codes and aquatic codes to syql database
Lindsie is going to look into incompleteness analyses


Agenda Feb 20, 2020
1. Screening database - Only specimen data, first get SCAN data and then GBIF and remove dups
   A. Summary Queries
      1. Exclude marine, extinct, non-arthropods
      2. Summarize by institution code 
      3. Summarize by class, order, family.  Resolve families by next week with GBIF taxonomy data
         get number of records that do not have scientific names and how many do not have family names
      4. Summarize by country, state/province
      5. How many total species? expecting about 110k species
   B. Documenting steps is as important as processing data.  A key goal is to lay the groundwork for future studies to more easily conduct queries.
   C. at the end create R markdown scripts to bring everything together



### Agenda Jan 28, 2020
1. Database refresh & Taxon Data
     A. Clean and Screen Occurrence database for basic statistics
         1. keep arthropod only and remove dups (Lindsie already done)
         2. Did we get all the data - compare by institution 
         3. # georeferenced
         4. # families, # species ID 
     B. Taxon Database 
         1. Remove species from taxon database - filter by family to exclude marine and NA extinct
         2. Finalize ecological codes
     C. Compare family-level numbers with taxon database 
         1. # of species per family, 
         2. match species names - how many match and how many do not
          Ask GBIF if we access through API it seems to have outdated taxonomy, for example leps were last updated in 2012.  
          Going through the front end we seem to get updated taxonomy.  Can we have GBIF process our database for quality 
           assessment. Katja says ""
     D. write scripts for ecological codes


### Agenda Jan 23, 2020
1. Databased refreshed?  
     Can we screen compiled database through GBIF "OCCURRENCES PER ISSUES AND FLAGS"?
     How does Erica analyze timelines to determine trends in digitization lag + reduced collecting?
     Is GBIF raw data or GBIF annotated or both?
     Need to match families from data download with taxon download
2. Ecological codes in one spreadsheet

    

### Agenda Dec 19, 2019
no agenda prepared but we mostly reviewed taxonomy data. 

side note, interesting paper on Coleoptera https://www.pnas.org/content/early/2019/11/12/1909655116 

### Agenda Nov 18, 2019

1. Propose a focus on specimens, excluding observational and image voucher data except for discussion 
2. Propose to move meetings to Thursdays at 11:30 EST.  
3. Review taxonomies
4. Compare and contrast incompleteness and completeness indices and any other approach. (focus on Thursday)
5. Overall question of data adequacy (quantity and quality) and the first description of North American arthropod 
   biodiversity.
     A. Bottom up view by characterizing number of species occurrences (5, 30, 100, 1000, 2000) then genus, family order?, 
        class?, ecological groups prior to 1980, after 1980
     B. Species richness distributed across space (continent, countries? vegetation regions) and time (pre and post 1980) 
        for arthropods, and lower taxonomic levels as well as ecological 
        groups. 

https://yale.zoom.us/recording/share/_HBg-KQHvfIFIhohUrlkbeALn1X3vFYXyzrogVG_V6SwIumekTziMw  

### Agenda Nov 11, 2019
Review of resources

- Github for project management, DropBox for files, G-Drive as needed, Current model is start docs in G-Drive and 
  final ones get shifted to DropBox (should we put csv's and summary sheets here?) and organize and communicate on ideas in GitHub and put R-code.

- Museum Review in DropBox for reference (i.e. what is already covered)
-longer term resources (running list of traits, status of taxa, extension of Arthropod Collections Index). This also 
 includes developing manuscript collaboratives.
Start separate data group meeting (Nick)

Adopt incompleteness index (II) from butterfly gap paper (not correlates). II can be applied both spatially and temporally. Quick review of climate tracking paper and WhereNext.

Applying traits at genus level for paper and/or longer-term resource. (Katja)

Use of Mendeley vs EndNote

https://yale.zoom.us/recording/share/cpFtYCoNmcNJRpovqeQ5tbE5Ko1FYP5zpFoRrVN5_yqwIumekTziMw  

### Agenda Nov 5, 2019

Need to update collections and will download final set by first week in December Still contemplating options, key recent review papers are in Biodiversity_NA_2020EndNote_PDFsRecent Reviews E.g., Data imputation, random and/or relative assignment of records?

Primary goal still to provide useful insightful, comprehensive review Longer term goal to set up framework for multiple publications To do list Provide family list and assign ecological functions to each family Identify methods for some basic queries (e.g., compare with global names list

### Agenda Oct 29, 2019

Four areas of the review; 1) Data quality-quantity, 2) Expected vs Observed for major taxa &amp; ecological groups, 3) Spatial coverage, and 4) Temporal coverage. 1-2 figures (can be multi pane) for each of the four sections and 1-2 supplemental tables if needed for each section. Strongly suggest that as we gather publications and thoughts, we consider additional papers. Each of these four sections could become their own paper and there questions or groups (e.g., Odonates [see examples below], Bees) will arise that have enough critical mass to warrant a dedicated publication. Anthony and I talked about also targeting two areas that would be highly relevant to GCI, the Arctic (permafrost conversion) and Carribean-SE US (Hurricanes as climate change extreme events). But neither can really be developed. Maybe emphasize Arctic in spatial map figure and maybe just present number for Caribbean (Caribbean is particularly devoid of records to document impacts). Right now we will not include Caribbean and not focus on Arctic
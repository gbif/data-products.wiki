There are over 50 issues and flags now. 
https://data-blog.gbif.org/post/issues-and-flags/

These flags are not documented or organized well on GBIF. 

Data products has attempted to categorize and organize these issues here: 
https://docs.google.com/spreadsheets/d/1_qUts4i9QwhOjUfNkiWZ98cduvL0j8AgBbLrXZ7VM8U/edit#gid=0

## Issues, flags, and warnings

**GBIF** currently does not do a good job of defining or categorizing data quality issues into **severatity buckets**. Should a user or publisher care the same amount ZERO_COORDINATE as COORDINATE_ROUNDED? (probably not). 

For convenience and because no proper definitions exists between issues, flags and warnings. We will be using term **issues** to capture all three.  

## Users and publishers 
The types of flags that are interesting for **users** will not be the same **publishers**. 

These are the proposed flags that we consider to be more **user** oriented: 

TAXON_MATCH_HIGHERRANK
COORDINATE_PRECISION_INVALID
TAXON_MATCH_NONE
TAXON_MATCH_FUZZY
COUNTRY_COORDINATE_MISMATCH
ZERO_COORDINATE
COORDINATE_INVALID

There are also many things that are not currently **issues** warnings but **should be** issues for the **typical users**: 

fossils
living specimens
occurrence status (absence)
coordinateUncertaintyInMeters > 10000 (or some value)
coordinatePrecision > 0.1 (or some value)
year < 1900 (or some value)
establishmentMeans =  "MANAGED", "INTRODUCED", "INVASIVE", "NATURALISED"
isInCluster
isOutlier
isCentroid
isZooOrHerbaria
isInOcean

These are issues mainly for **users** but not for **publishers**. Every other more issue is more **publisher** oriented. 

## Search, Downloads, Validator 

Issues appear in 3 places on GBIF: **search filter**, **downloads report**, and the **validator**.  

There are issues that appear only in the **downloads report** (related to GriSciCo):

COLLECTION_MATCH_NONE 
INSTITUTION_MATCH_FUZZY 
INSTITUTION_MATCH_NONE 
COLLECTION_MATCH_FUZZY 
INSTITUTION_COLLECTION_MISMATCH 
AMBIGUOUS_COLLECTION 
AMBIGUOUS_INSTITUTION 
OCCURRENCE_STATUS_INFERRED_FROM_BASIS_OF_RECORD

The **downloads report** is a **user** oriented area, so only issues that concern users should appear here. The **search filter** is also a **user** oriented area, so only issues that concern **users** should appear there.  

The download **yellow pills** imply to users that there might be something to do about the issues, when often nothing can be done. **Search** and **downloads** are mostly user oriented, while the validator was built for **publishers**. Most things that are interesting to flag for **publishers** and not interesting for **users**.  

Especially in the **download report**, users are confronted with a large amount of issues. Almost all of these issues have no relevance for a typical user. All of the issues are given the same visual weight and importance. 

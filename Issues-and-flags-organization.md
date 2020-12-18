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

TAXON_MATCH_HIGHERRANK<br>
COORDINATE_PRECISION_INVALID<br>
TAXON_MATCH_NONE<br>
TAXON_MATCH_FUZZY<br>
COUNTRY_COORDINATE_MISMATCH<br>
ZERO_COORDINATE<br>
COORDINATE_INVALID<br>

There are also many things that are not currently **issues** warnings but **should be** issues for the **typical users**: 

fossils<br>
living specimens<br>
occurrence status (absence)<br>
coordinateUncertaintyInMeters > 10000 (or some value)<br>
coordinatePrecision > 0.1 (or some value)<br>
year < 1900 (or some value)<br>
establishmentMeans =  "MANAGED", "INTRODUCED", "INVASIVE", "NATURALISED"<br>
isInCluster<br>
isOutlier<br>
isCentroid<br>
isZooOrHerbaria<br>
isInOcean<br>

These are issues mainly for **users** but not for **publishers**. Every other more issue is more **publisher** oriented. 

## Search, Downloads, Validator 

Issues appear in 3 places on GBIF: **search filter**, **downloads report**, and the **validator**.  

There are issues that appear only in the **downloads report** (related to GriSciCo):

COLLECTION_MATCH_NONE<br> 
INSTITUTION_MATCH_FUZZY<br> 
INSTITUTION_MATCH_NONE<br> 
COLLECTION_MATCH_FUZZY<br> 
INSTITUTION_COLLECTION_MISMATCH<br> 
AMBIGUOUS_COLLECTION<br> 
AMBIGUOUS_INSTITUTION<br> 
OCCURRENCE_STATUS_INFERRED_FROM_BASIS_OF_RECORD<br>

The **downloads report** is a **user** oriented area, so only issues that concern users should appear here. The **search filter** is also a **user** oriented area, so only issues that concern **users** should appear there.  

The download **yellow pills** imply to users that there might be something to do about the issues, when often nothing can be done. **Search** and **downloads** are mostly user oriented, while the validator was built for **publishers**. Most things that are interesting to flag for **publishers** and not interesting for **users**.  

Especially in the **download report**, users are confronted with a large amount of issues. Almost all of these issues have no relevance for a typical user. All of the issues are given the same visual weight and importance. 

COLLECTION_MATCH_NONE<br>
INSTITUTION_MATCH_FUZZY<br>
INSTITUTION_MATCH_NONE<br>
OCCURRENCE_STATUS_INFERRED_FROM_INDIVIDUAL_COUNT<br>
COUNTRY_DERIVED_FROM_COORDINATES<br>
COLLECTION_MATCH_FUZZY<br>
INSTITUTION_COLLECTION_MISMATCH<br>
TAXON_MATCH_HIGHERRANK<br>
RECORDED_DATE_INVALID<br>
REFERENCES_URI_INVALID<br>
AMBIGUOUS_COLLECTION<br>
AMBIGUOUS_INSTITUTION<br>
GEODETIC_DATUM_INVALID<br>
BASIS_OF_RECORD_INVALID<br>
COORDINATE_PRECISION_INVALID<br>
TAXON_MATCH_NONE<br>
INDIVIDUAL_COUNT_INVALID<br>
TAXON_MATCH_FUZZY<br>
TYPE_STATUS_INVALID<br>
CONTINENT_INVALID<br>
RECORDED_DATE_MISMATCH<br>
COUNTRY_COORDINATE_MISMATCH<br>
COUNTRY_INVALID<br>
ELEVATION_MIN_MAX_SWAPPED<br>
COORDINATE_UNCERTAINTY_METERS_INVALID<br>
COORDINATE_INVALID<br>
OCCURRENCE_STATUS_UNPARSABLE<br>
MULTIMEDIA_DATE_INVALID<br>
ZERO_COORDINATE<br>
INDIVIDUAL_COUNT_CONFLICTS_WITH_OCCURRENCE_STATUS<br>
COUNTRY_MISMATCH<br>
RECORDED_DATE_UNLIKELY<br>
MULTIMEDIA_URI_INVALID<br>
COORDINATE_OUT_OF_RANGE<br>
IDENTIFIED_DATE_UNLIKELY<br>
DEPTH_MIN_MAX_SWAPPED<br>
PRESUMED_NEGATED_LONGITUDE<br>
OCCURRENCE_STATUS_INFERRED_FROM_BASIS_OF_RECORD<br>
DEPTH_NON_NUMERIC<br>
COORDINATE_REPROJECTION_SUSPICIOUS<br>
PRESUMED_SWAPPED_COORDINATE<br>
MODIFIED_DATE_UNLIKELY<br>
DEPTH_UNLIKELY<br>
ELEVATION_NON_NUMERIC<br>
PRESUMED_NEGATED_LATITUDE<br>
DEPTH_NOT_METRIC<br>
ELEVATION_NOT_METRIC<br>
COORDINATE_REPROJECTION_FAILED<br>

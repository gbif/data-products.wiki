# Identifiying datasets of type (Sample Event)

The mission is to enable users to identify datasets most relevant to their purpose. Tagging or categorizing the GBIF datasets will enable our effort to make this kind of filtering possible.
Initially all datasets in GBIF should be parsed by using a range of keywords that signify a sampling event dataset.
These can be ['plot', 'transect', 'trap', 'trawl'] and I used these for the prototyping.

The repository for these terms is this:
https://docs.google.com/spreadsheets/d/16lEFzwLVBfjONXGflnLpWre_kDnhrRKdU9hPnmqr_M4/edit#gid=2049077323





This page should serve as a launching pad for a discussion about settling on a machine tag format that will hold up far into the future.  
   
Examples of machine tags:
{"key": 4655370,"namespace": "gbif.org","name": "samplingevent","value": "{'category': 'lter'}","createdBy": "jlegind","created": "2020-01-30T13:48:30.860+0000"}  
{"key": 3192329,"namespace": "citizenScience.mgrnnnn.gbif.org","name": "status","value": "not_reviewed","createdBy": "mgrnnnnn","created": "2019-03-12T13:48:16.612+0000"}  
{"key": 3169528,"namespace": "griddedDataSet.jwnnnnn.gbif.org","name": "griddedDataset","value": "{\"percentNN\":0.6512,\"countNN\":183,\"distanceNN\":0.09}","createdBy": "jnnnnnn","created": "2019-03-08T15:02:06.705+0000"}  

There is nothing seriously wrong about the way we use tags so far. The most pressing issues are:  
1. The namespace format which should just be ‘gbif.org’. Username is redundant since it is automatically logged.  
2. No white spaces in the ‘name’ field  
    a. It is recommended that we move to single name camelCase
3. Underscore is also discouraged since the informatics team sees names with underscore as table names. It is a cultural issue.
4. Single values are fine. Multiple values should be in a JSON array/dictionary structure


This page should serve as a launching pad for a discussion about settling on a machine tag format that will hold up far into the future.  
  

I spoke with Federico about what their team would like to see and what he finds less than ideal in our current use.Let us take this as an example:  
   

{"key": 4655370,"namespace": "gbif.org","name": "samplingevent","value": "{'category': 'lter'}","createdBy": "jlegind","created": "2020-01-30T13:48:30.860+0000"}  
{"key": 3192329,"namespace": "citizenScience.mgrosjean.gbif.org","name": "status","value": "not_reviewed","createdBy": "mgrosjean","created": "2019-03-12T13:48:16.612+0000"}  
{"key": 3169528,"namespace": "griddedDataSet.jwaller.gbif.org","name": "griddedDataset","value": "{\"percentNN\":0.6512,\"countNN\":183,\"distanceNN\":0.09}","createdBy": "jwaller","created": "2019-03-08T15:02:06.705+0000"}  

According to Fede there is nothing seriously wrong about the way we use tags so far. The most pressing issues are:  
1. The namespace format which should just be ‘gbif.org’. Username is redundant since it is automatically logged.  
2. No white spaces in the ‘name’ field  

    a. Fede recommended that we move to single name camelCase
3. Underscore is also discouraged since the informatics team sees names with underscore as table names. It is a cultural issue.
4. Single values are fine. Multiple values should be in a JSON array/dictionary structure

Tim Robertson commented in a skype thread that simply single tags might be preferable.
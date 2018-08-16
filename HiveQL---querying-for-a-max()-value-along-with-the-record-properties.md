## Getting max() to work with HiveQL
This subject came up during the research into how to determine if the last XML crawl (BioCASE, DiGIR, TAPIR) has the completeness necessary to be pronounced successful. A successful crawl allows GBIF to delete those records with older crawl IDs.  

In PostgreSQL it is fairly straight forward to write a query that returns the max result of a value along with the other properties of that record - for the whole table _excluding_ all records not having the max total value.  
_This is about getting the maximum value among all rows **AND** the other row field(s) belonging to this max value. Essentially the max() becomes the key in the JOIN_

`SELECT crawlid, count(*) FROM occurrence WHERE`   
`(SELECT max(crawlid) as mx FROM occurrence WHERE datasetkey = nnnn) = crawlid`  
`AND datasetkey = nnnn GROUP BY crawlid`  

In HiveQL this kind of simple query is not an option yet. The issue is that aggregate functions like max() need to be wrapped in the WHERE conditional. Here is a version of the above query for HiveQL that will work:

`SELECT crawlid, ct FROM`  
`(SELECT crawlid, count(*) as ct FROM occurrence WHERE datasetkey = nnnn GROUP BY crawlid)t1`  
`WHERE EXISTS (SELECT 1 FROM`  
`(SELECT max(crawlid) as mx FROM occurrence WHERE datasetkey = nnnn)b WHERE b.mx = t1.crawlid) `

Here we have three sub-queries (actually four if we are pedantic) instead of the two in the PostgreSQL example.
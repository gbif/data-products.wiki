# Updating something publisher wide 
### Motivation
Once you need to make changes on more than a handful of registry entities, you will be looking towards using SQL with a minimum of hand cranked input.  
Take the case of the a Japanese publisher that needed all their 200+ dataset endpoints updated due to a server move.

Sometimes one will see this type of rather creative multiple row UPDATE statement: 
 
`UPDATE endpoint AS ep SET url = c.url`  
` FROM (values `  
 `(62157,'http://science-net.kahaku.go.jp/ipt2/archive.do?r=snet-1022-113'),`    
`(45887,'http://science-net.kahaku.go.jp/ipt2/archive.do?r=snet-1058-101'),`    
`(45901,'http://science-net.kahaku.go.jp/ipt2/archive.do?r=snet-1022-111'),`   
`(45912,'http://science-net.kahaku.go.jp/ipt2/archive.do?r=snet-1134-104'),`   
`...`    
`...  
`  

A simpler way would be to wrap a SELECT statement in the UPDATE like this:  
`UPDATE endpoint AS ep SET  url = c.url`  
 `FROM (`  
     `SELECT key , regexp_replace(url, 'gbif\.|:8081', '', 'g') FROM endpoint`  
`    WHERE url LIKE 'http://gbif.science-net.kahaku.go.jp%') AS c(key, url)`  
` WHERE c.key=ep.key`   


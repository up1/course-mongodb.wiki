## Step to use [Index](https://www.mongodb.com/docs/manual/indexes/)

### 1. Generate data for testing
```
$use demo
$var docs = [];
for (var i = 0; i < 1000000; i++) {
  var types = ["quiz", "exam", "homework"];
  for (var j = 0; j < 3; j++) {
    docs.push({
      student : i,
      type    : types[j],
      score   : Math.round(Math.random()*100)
    });
  }
}

$db.scores.insert(docs)
```

### 2. Query data without index
```
$db.scores.find({ student: 1234 }).pretty()
```

See execution statistic
```
$db.scores.find({ student: 1234 }).explain("executionStats")

{
	"executionStats" : {
		"executionSuccess" : true,
		"nReturned" : 3,
		"executionTimeMillis" : 1017,
		"totalKeysExamined" : 0,
		"totalDocsExamined" : 3000000,
```

### 3. Create index 
* student and type with an ascending index
```
$db.scores.createIndex({ student: 1 })
$db.scores.createIndex({ student: 1, type: 1 })

$db.scores.getIndexes()

$db.scores.totalIndexSize()

88268800 (bytes)
```

See execution statistic !!
```
$db.scores.find({ student: 1234 }).explain("executionStats")
```

Delete index
```
$db.scores.dropIndex('index_name')
```
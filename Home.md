# Code explanation 

## Read Statistics
```
def manageStatistics(self)
```
is the method allowing the user to set up the parameters (attribute, city/nation) with respet to it aims to see the number of positively, negatively or neutrally reviewed hotels.

The tuning is based on user inputs:
* _chosen_ is the attribute chosen for the evaluation
* _place_ is the numerical code associated with the city or the nation chosen. It is looked up from an attribute of class Client.
* Depending on what _place_ is (city or nation), the name of the field, "CityID" or "NationID", is given.


Then the following method is called to execute the queries:
```
numPos = db.hotels.count_documents({"$and": [{chosen: {"$gt": 6}}, {type: place}]})
numNeg = db.hotels.count_documents({"$and": [{chosen: {"$lt": 5}}, {type: place}]})
numMed = db.hotels.count_documents({type: place}) - (numPos + numNeg)
```

Query
```
db.hotels.count_documents({"$and": [{chosen: {"$gt": 6}}, {type: place}]})
```
counts how many hotels in collection _hotels_ have a value for the field represented by variable _chosen_ >7 amd have field "CityID" or "NationID" (depending on the 
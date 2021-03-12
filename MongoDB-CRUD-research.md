Aangezien ik MongoDB nogal ingewikkeld vond, en niet wist hoe ik na het succesvol connecten met mijn database deze ook echt gebruik, besloot ik me eens te verdiepen in de CRUD operations in MongoDB.

CRUD staat voor:   
Create - Het aanmaken van database records.   
Read - Het uitlezen van database records.    
Update - Het wijzigen van bestaande database records.  
Delete - Het verwijderen van bestaande database records.  

## Create

```js
const database = client.db("sample_mflix");
const movies = database.collection("movies");

const doc = { name: "Red", town: "kanto" };
const result = await movies.insertOne(doc);
```


## Read

```js
const database = client.db("sample_mflix");
const movies = database.collection("movies");
const query = { title: "The Room" };

movies.find(query);
```

## Update

```js
const database = client.db("sample_mflix");
const movies = database.collection("movies");

const filter = { title: "Blacksmith Scene" };

 const updateDoc = {
   $set: { plot: "Blacksmith Scene is a silent film directed by William K.L. Dickson",},
    };

const result = movies.updateOne(filter, updateDoc);
```

## Delete

```js
const database = client.db("sample_mflix");
const movies = database.collection("movies");

const query = { title: { $type: "string" } };
const result = movies.deleteOne(query);
```

### Source
[MongoDB - Nodejs usage examples](https://docs.mongodb.com/drivers/node/usage-examples/)
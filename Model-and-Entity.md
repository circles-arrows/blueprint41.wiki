## What is a Model and Entity?
 
 In the graph database, data is presented as **nodes** and can have **labels** on it. 

**Labels** represent as roles of the data in the database.
 
**Nodes** can contain properties and can have **relationships** to the other **nodes**.

 ![Graph Database](https://s3.amazonaws.com/dev.assets.neo4j.com/wp-content/uploads/20170731095054/Property-Graph-Concepts-Simple.svg) 
image from [www.neo4j.com](www.neo4j.com)

When defining the database in the **Graph Modeller**, a **Model** represents as the database schema and **Entity** represents as labels of the nodes.
 
![Person Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/PersonModel.png)

  The **Graph Modeller** helps you maintain the models explicitly in a metadata format.
 
 ### Types of Model
 
 * **Main Model** - contains all the entities and relationships
 * **Sub-Model** - is used to limit the display of the entities and relationships for a specific domain requirements
     
 ### Types of Entity
 * **Normal Entity** - it is the basic entity and can't be used as a base entity
 * **Abstract Entity** - it can be used as a base entity
 * **Virtual Entity** - it can be used as a base entity but can't be stored in the graph database
 * **StaticData Entity** - it can't be used as a base entity but can contain static data
 
 Now, we're ready to get started with Graph Modeller.
 
 ### Next : [Getting Started](https://github.com/circles-arrows/blueprint41/wiki/Getting-Started-with-Graph-Modeller)
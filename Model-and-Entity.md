## What is a Model and Entity?

Before we begin, there are some terms that we need to explain. 

A **Model** represents the future desired database schema.

The **Graph Modeller** helps you maintain the models explicitly in a metadata format.

An **Entity** represents an object type that can be added in your model.

### Types of Model

* **Main Model** - contains all the entities and relationships
* **Sub-Model** - is used to limit the display of the entities and relationships for a specific domain requirements
    
### Types of Entity
* **Normal Entity** - it is the basic entity and it can't be used as a base entity
* **Abstract Entity** - it can be used as a base entity
* **Virtual Entity** - it can be used as a base entity but it can't be stored in the graph database
* **StaticData Entity** - it can't be used as a base entity but it can contain static data

Now, we are ready to get started on graph modeller.

### Next : [Getting Started](https://github.com/xirqlz/blueprint41/wiki/Getting-Started-with-Graph-Modeller)
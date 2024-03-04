# Neo4j Plugins (Optional, you can skip this)
Getting started with Blueprint41 we can install optional plugins for Neo4j.

* **APOC (Awesome Procedures On Cypher)** - _To use older Neo4j versions, Blueprint41 needs APOC._  See [APOC: An Introduction to User-Defined Procedures and APOC](https://neo4j.com/blog/intro-user-defined-procedures-apoc). 

* **Blueprint41 Plugin** - contains Blueprint41 neo4j procedures (e.g auto-increment features of the [Functional ID](https://github.com/circles-arrows/functionalid/blob/master/README.md))

### Installation

* Download Blueprint41 plugin for [Neo4j v5](https://github.com/circles-arrows/functionalid/blob/master/blueprint41-5.0.0.jar?raw=true), [Neo4j v4](https://github.com/circles-arrows/functionalid/blob/master/blueprint41-4.0.3.jar?raw=true) or [Neo4j v3](https://github.com/circles-arrows/functionalid/blob/master/blueprint41-1.0.3.jar?raw=true).
* Download APOC plugin for [Neo4j v5](https://github.com/neo4j/apoc/releases) or look at the [older versions](https://github.com/neo4j-contrib/neo4j-apoc-procedures/releases).

1. After you've downloaded the plugins, stop the neo4j service.
2. Put the plugins (jar-file) into your `<neo4j-home>\plugins` folder (e.g `C:\neo4j\plugins`).
3. Start the neo4j service.

> ℹ️ **Important:** When using Neo4j 3.2 and above, security for procedures and functions has increased. To allow procedures, edit the configuration file `<neo4j-home>\conf\neo4j.conf` with `dbms.security.procedures.unrestricted=apoc.*,blueprint41.*`. See [Neo4j APOC Procedures](https://neo4j-contrib.github.io/neo4j-apoc-procedures/#_notices).

# Memgraph Configuration

 If you are using Memgraph you need to add the following configuration:

```
--storage-enable-schema-metadata=true
```

***

# Blueprint41 Visual Studio Extension

* The Blueprint41 visual studio extension contains a project template that helps to organized your projects and items in your solution.
* The project template will create **"{ProjectName}.Generated"** and **"{ProjectName}.Model"** projects.
* **"{ProjectName}.Model"** project will contain your datastore model definition (`Datastore.cs`).
* **"{ProjectName}.Generated"** project will contain all the generated type-safe models based on the datastore model definition in the **"{ProjectName}.Model"** project.
* **_"{ProjectName}"_** project is a console application that uses **Neo4j** or **Memgraph** driver.

### Installation

You can download Blueprint41 visual studio extension [here](https://marketplace.visualstudio.com/items?itemName=Xirqlz.Blueprint41).

1. Installing Blueprint41 visual studio extension.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/9835cbe1-86a3-4d26-90da-a7c2aaa66e36)

2. Updating configuration for Visual Studio.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/9f111469-3cc3-4291-aa81-2e4963b741d9)

3. Installation Complete.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/4fc69782-e86f-44fe-a57b-07396c79e35d)
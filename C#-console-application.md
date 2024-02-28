# Create a C# console application with Blueprint41
This topic contains a step-by-step introduction to building a simple C# .NET console application with Blueprint41. 

## Prerequisites
* Install [Neo4j](https://neo4j.com) server on your machine.
* Install the [Blueprint41 extension](https://marketplace.visualstudio.com/items?itemName=Xirqlz.Blueprint41) for Visual Studio project template.

## A simple console application
Begin by creating a "MovieGraph" project solution. Follow these steps:

1. Launch Visual Studio. Select **File > New > Project** from the menu bar. In the _New Project*_ dialog, search the **Blueprint41** project template, select *Blueprint41 for Neo4j Application* and click **Next**. 

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/b6346718-4811-4fa5-b6e8-795c83e3e77f)

In the **Project Name** text box, type "MovieGraph" and click the **Create** button.

![Create Project](https://github.com/circles-arrows/blueprint41/assets/121929116/0ef267d8-7ca5-4b0b-9f3a-73bf8acb1ebc)

2. Visual Studio uses the Blueprint41 template to create your solution. The Blueprint41 template contains projects, the `MovieGraph.Model`, `MovieGraph.Generated` and `MovieGraph` console application and it has already the `Blueprint41.Neo4jDriver` NuGet package reference. 

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/12202d8c-f978-4e6c-9962-e3b91c754e4c)

   The `MovieGraph.Model` project contains a class `Datastore` which inherits from `Blueprint41`'s `DatastoreModel` and the `MovieGraph.Generated` project contains folders (Entities, Nodes, Relationships).

3. Set the "MovieGraph" console application as startup project, right-click the "MovieGraph" project and click **Set as Startup Project**. The C# Console Application template automatically creates a class `Program` with a single method `Main`. `Main` is automatically executed by the runtime when it launches the application.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/80fe33af-e62c-495f-b106-0e71212fdb76)

You've created the "MovieGraph" console application using the Blueprint41 project template. On the next topics, we'll discuss the step-by-step guide on how to create entities and [generating type-safe models](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model).

### **Next :** [Defining the MovieGraph Model](https://github.com/circles-arrows/blueprint41/wiki/MovieGraph-Model)    
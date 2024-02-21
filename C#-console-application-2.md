# Create a C# console application with Blueprint41
This topic contains a step-by-step introduction to building a simple C# .NET console application with Blueprint41. 

## Prerequisites
* Install [Neo4j](https://neo4j.com) server on your machine.
* Download the Neo4j [plugins](https://github.com/circles-arrows/blueprint41/wiki/Extension-and-Plugins#neo4j-plugins).
* Install the [Blueprint41 extension](https://marketplace.visualstudio.com/items?itemName=Xirqlz.Blueprint41) for Visual Studio project template.

## A simple console application
Begin by creating a "MovieGraph" project solution. Follow these steps:

1. Launch Visual Studio. Select **File > New > Project** from the menu bar. In the _New Project*_ dialog, search the **Blueprint41** project template and click **Next**. 

![New Project](https://github.com/circles-arrows/blueprint41/assets/121929116/974c7bfb-f4ad-4c49-9f00-b4c9a89e4a4d)

In the **Project Name** text box, type "MovieGraph" and click the **Create** button.

![Create Project](https://github.com/circles-arrows/blueprint41/assets/121929116/0ef267d8-7ca5-4b0b-9f3a-73bf8acb1ebc)

2. Visual Studio uses the Blueprint41 template to create your solution. The Blueprint41 template contains projects, the `MovieGraph.Model` and `MovieGraph.Generated` and it has already the Blueprint41 NuGet package reference. 

![Blueprint41 Solution](https://github.com/circles-arrows/blueprint41/assets/121929116/4f4337cb-809b-410c-ab28-2b1f60ae48be)
![Blueprint41 Solution](https://github.com/circles-arrows/blueprint41/assets/121929116/fa5aeb5d-629e-422b-9f86-244cd337f14f)
<img width="526" alt="image" src="https://github.com/circles-arrows/blueprint41/assets/121929116/fa5aeb5d-629e-422b-9f86-244cd337f14f">

   The `MovieGraph.Model` project contains a class `Datastore` which inherits from `Blueprint41`'s `DatastoreModel` and the `MovieGraph.Generated` project contains folders (Entities, Nodes, Relationships) and the "Generate.tt" file.

3. Add new project "MovieGraph" console application. Select **File > Add > New Project** from the menu bar. In the _Add New Project*_ dialog, select the **Visual C#** node. Then select the **Console App (.NET Framework)** project template. In the **Name** text box, type "MovieGraph". Select the **Browse** button.

![Add New Project](https://github.com/circles-arrows/blueprint41/assets/121929116/4ae7b4f8-1f91-4bc6-86b4-1dbf223eb285)

   Select the **MovieGraph** folder and click **Select Folder**. 

![Folder](https://i.imgur.com/XU78Xwr.png)

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/02b61a21-bcaf-4889-8df1-2d3dedb8877d)

In the _**Additional information**_ page, select the **Create** button to create the project.

![Folder](https://github.com/circles-arrows/blueprint41/assets/121929116/f7de8c43-817e-4c80-af60-a8ace4d162d1)

   Set the "MovieGraph" console application as startup project, right-click the "MovieGraph" project and click **Set as StartUp Project**. The C# Console Application template automatically creates a class `Program` with a single method `Main`. `Main` is automatically executed by the runtime when it launches the application.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/cf57a466-bd6d-4d13-a4b6-1db64da10c24)

4. Add References to `MovieGraph` Console Application. Right-click `MovieGraph` project, select **Add > Reference**. In the _Reference Manager*_ dialog, select **Projects** node, check the `MovieGraph.Generated` and `MovieGraph.Model` projects. Select the **OK** button.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/7df8454c-ab3f-4739-bed3-20046b6721b9)

  Add Blueprint41 Nuget package reference to "MovieGraph" Console Application.
Select **Tools > NuGet Package Manager > Package Manager Console** from the menu bar. In the **NuGet Package Manager Console**, type `Install-Package Blueprint41` and wait until the Blueprint41 and necessary packages successfully installs.

![Blueprint41 Solution](https://github.com/circles-arrows/blueprint41/assets/121929116/3b417870-d26e-435e-bc87-fdd35a60ef8f)

You've created the "MovieGraph" console application using the Blueprint41 project template and successfully added the project references and the Blueprint41 package on it. On the next topics, we'll discuss the step-by-step guide on how to create entities and [generating type-safe models](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model).

### **Next :** [Defining the MovieGraph Model](https://github.com/circles-arrows/blueprint41/wiki/MovieGraph-Model)    
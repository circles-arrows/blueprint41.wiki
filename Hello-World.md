# Create a C# Hello World console application with Blueprint41
This topic contains a step-by-step introduction to building a simple C# .NET console application with Blueprint41. 

## Prerequisites
* Install [Neo4j](https://neo4j.com) server on your machine.
* Download the Neo4j [plugins](https://github.com/circles-arrows/blueprint41/wiki/Extension-and-Plugins#neo4j-plugins).
* Install the [Blueprint41 extension](https://marketplace.visualstudio.com/items?itemName=Xirqlz.Blueprint41) for Visual Studio project template.

## A simple Hello World application
Begin by creating a "Hello World" project solution. Follow these steps:

1. Launch Visual Studio 2017. Select **File > New > Project** from the menu bar. In the _New Project*_ dialog, select the **Visual C#** node. Then select the **Blueprint41** project template. In the **Name** text box, type "HelloWorld". Select the **OK** button.

![New Project](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-01.png)

2. Visual Studio uses the Blueprint41 template to create your solution. The Blueprint41 template contains projects, the `HelloWorld.Model` and `HelloWorld.Generated` and it has already the Blueprint41 NuGet package reference. 

![Blueprint41 Solution](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-02.png)

   The `HelloWorld.Model` project contains a class `Datastore` which inherits from `Blueprint41`'s `DatastoreModel` and the `HelloWorld.Generated` project contains folders (Entities, Nodes, Relationships) and files (Generate.tt and System.CodeDom.dll).

3. Add new project "Hello World" console application. Select **File > Add > New Project** from the menu bar. In the _Add New Project*_ dialog, select the **Visual C#** node. Then select the **Console App (.NET Framework)** project template. In the **Name** text box, type "HelloWorld". Select the **Browse** button.

![Add New Project](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-03.png)

   Select the **HelloWorld** folder and click **Select Folder**. In the _Add New Project*_ dialog, select the **OK** button to create the project.

![Select Folder](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-04.png)

   Set the "HelloWorld" console application as startup project, right-click the "HelloWorld" project and click **Set as StartUp Project**. The C# Console Application template automatically creates a class `Program` with a single method `Main`. `Main` is automatically executed by the runtime when it launches the application.

![ConsoleApp](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-05.png)

4. Add References to `HelloWorld` Console Application. Right-click `HelloWorld` project, select **Add > Reference**. In the _Reference Manager*_ dialog, select **Projects** node, check the `HelloWorld.Generated` and `HelloWorld.Model` projects. Select the **OK** button.

![AddReference](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-06.png)

  Add Blueprint41 Nuget package reference to "HelloWorld" Console Application.
Select **Tools > NuGet Package Manager > Package Manager Console** from the menu bar. In the **NuGet Package Manager 
 Console**, type `Install-Package Blueprint41` and wait until the Blueprint41 package successfully installs.

![AddReference](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-HelloWorld-07.png)

You've created the "HelloWorld" console application using the Blueprint41 project template and successfully added the project references and the Blueprint41 package on it. On the next topics, we'll discuss the step-by-step guide on [how to create entities](https://github.com/circles-arrows/blueprint41/wiki/Creating-Entity) and [generating type-safe models](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model).

### **Next :** [Creating an entity](https://github.com/circles-arrows/blueprint41/wiki/Creating-Entity)    
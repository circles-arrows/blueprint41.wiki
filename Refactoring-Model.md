# Refactoring Model
This topic will guide you on how to refactor the Blueprint41 datastore model.

The database meta-model is defined in C# code and represents a stricter version of the neo4j schema. It defines the types of nodes, which properties they have and the relations the node type can have. For the relations, it defines the multiplicity of the relationships. The database meta-model feels more like a class definition than a graph definition, which makes sense when you realize that the data eventually needs to be loaded into objects. Having a database meta-model in this way has the added advantage that the refactor actions can be applied to the data in the database as well as to the type safe model.

## Refactor the "Greeting" entity
To rename the property `PersonName` to `Name` and `GreetingMessage` to `Message`, go to "HelloWorld.Model" project, and select the file "Datastore.cs".

1. Create the `Upgrade1` method and implement the code for renaming the `Greeting` entity properties.

**Important:** Don't forget to set a `Version` attribute for the `Upgrade1` method so that it will be included in the database update when running the application.

![Refactor](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-01.png)

2. After implementing the code for refactoring the datastore model, next step is to generate the type-safe models based on the updated datastore model. See [generate type-safe models](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model).

3.  Run the **"HelloWorld"** application. Select **Debug > Start Debugging** or you can press **F5**.

       Oopps! There are errors while compiling the "HelloWorld" project.

![Refactor-Compile Error](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-02.png)

   Since the database meta-model has changed by generating the type-safe models, the `Greeting` entity properties have now changed its name from `PersonName` to `Name` and `GreetMessage` to `Message`. Now, you need to update the codes that still uses the previous properties.

4.  To fix the errors, click each item in the error list and you will go directly to the line of codes that needs to be fixed.

![Refactor-Compile Error](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-03.png)

To fix the query in the `DisplayGreetingsByPersonName` method, focus the cursor to the `PersonName` and press **Ctrl + Space** to display the available members of the `Greeting` entity and select `Name`.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-04.png)

For fixing the `GreetMessage` property, replace it with the `Message` property.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-05.png)

To fix the `UpdateGreeting` and `DeleteGreeting` methods, it uses the method `LoadByPersonName(string)` but since the `PersonName` property has changed to `Name`, the method `Greeting.LoadByPersonName(string)` has also changed its name to `Greeting.LoadByName(string)`.

Focus the cursor to the `Greeting.LoadByPersonName(string)` method and press **Ctrl + Space**, then select the `Greeting.LoadByName(string)` method.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-06.png)

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-07.png)

For the other errors, you can fix it similarly by applying the steps mentioned above.

After updating the codes, build the **"HelloWorld"** project to check if there are still errors.

5.  After the errors have been fixed, perform this statement `MATCH (g:Greeting) RETURN g` in the Neo4j browser to check the current properties of the `Greeting` entity.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-08.png)

As you can see, the `Greeting` property names are still `PersonName` and `GreetMessage`.

6.  Then, press **F5** to run the **"HelloWorld"** application.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-06.png)

Voila! Your console application works perfectly again.

7.   In the Neo4j browser, perform this statement `MATCH (r:RefactorVersion) RETURN r` to verify that your upgrade script `Version 1.0.1` has successfully executed in the database.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-09.png)

8.  Perform this statement `MATCH (r:RefactorVersion) RETURN r`  in the Neo4j browser to check if the `Greeting` entity successfully updated its property names.

![Fix](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Refactor-Model-10.png)

Congratulations! You've executed your upgrade script and refactored the `Greeting` entity successfully.
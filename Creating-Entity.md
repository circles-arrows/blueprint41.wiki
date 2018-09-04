## Creating a Greeting entity

In this topic, you'll create and define an entity.

Start by creating the `Greeting` entity in the `HelloWorld.Model` project.

1. On the `HelloWorld.Model` project, select the file `Datastore.cs`. Declare a property for the `Greeting` entity.

![Declare Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-Entity-01.png)

**Note:** Removed the line of codes that will throw `NotImplementedException`.

2. Creating `FunctionalId` for the `Greeting` entity. Functional Id's can be generated via a procedure on Neo4j (version 3+). The database is used to persist the Functional Id state. For more details, see [Functional ID](https://github.com/circles-arrows/functionalid/blob/master/README.md).

![Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-Entity-02.png)

3. Defining the `Greeting` entity. In the `Initial` method, add new properties `GreetMessage`, `PersonName` and `Uid` of type `string` and set `Uid` as key. Use the `FunctionalIds.Default` for the `Greeting` entity.

![Define Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Create-Entity-03.png)

The `Entities.New(string)` method will create the entity `Greeting` and accepts a parameter as type string for its entity name.

The `AddProperty(string, type, boolean)` method accepts parameters for the property name, property type, and boolean for allowing null values or not.

_**Important:** When creating an entity that has not inherit from other entity or if it has base entity but has not set any property as its key, make sure that you have a property that is set as the key. You must specify in the `AddProperty` method its `IndexType` as `Unique` and perform the `SetKey` method and pass the property name as the first argument and set the second argument as a boolean value to allow auto-generated key or not._

_**Note:** Neo4j has a reserved property `Id`. Don't add `Id` as property so that it won't experience unexpected behaviours._

You've successfully created and defined the `Greeting` entity. Next topic will guide us on how to [generate type-safe models](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model) based on the entity that we have created in `DataStore` class.

### **Next :** [Generating Type-Safe Model](https://github.com/circles-arrows/blueprint41/wiki/Generating-Type-Safe-Model)

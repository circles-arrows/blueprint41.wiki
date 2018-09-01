## Blueprint41 Query

Blueprint41 Query is based on cypher query language. See [Cypher Query Language](https://neo4j.com/developer/cypher-query-language).

Using the database model, we generate classes that you can use to construct cypher queries in a fully type-safe manner. Unlike the magic string equivalent of these queries, their type safe cousins give you full intellisense support. The good thing is that manually written one-off code will generate a compile time error as soon as the database model was refactored in an incompatible manner. This means that generated code and manually added tweaks can be guaranteed to be compatible.

### Create Compiled Query 

1. On the `HelloWorld` project, select the file `Program.cs`, then create the static method `DisplayGreetingsByPersonName(string)`. In the method, create a transaction and create the compiled query to get the `Greeting` records by `PersonName` and pass the returned value to a variable `compiledQuery`. See image below.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-01.png)

As you noticed, in the `Where` statement, a new `Parameter` `PersonName` is declared with type `string`. Next, you will set the value for the parameter `PersonName`.

2. To set the value of the parameter `PersonName`, first, you must get its `QueryExecutionContext`. To get the `QueryExecutionContext`, perform the method `compiledQuery.GetExecutionContext()` and set its return value to the variable `context`. Set the value for the parameter `PersonName` by calling the method `context.SetParameter("PersonName", personName)`.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-02.png)

3. Execute the compiled query by calling the method `context.Execute()` and set its return value to the variable `resultSet`.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-03.png)

4. The `Execute` method will return a value with the type of `List<dynamic>`. To get each item in the `resultSet` and display it in the console, perform `foreach` in the `resultSet` and call the `Console.WriteLine` method.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-04.png)

You've successfully created the method `DisplayGreetingsByPersonName(string)` that queries the `Greeting` records by the parameter `personName`.

5. On the `Main` method, before the `Console.Read()`, call the `DisplayGreetingsByPersonName(string)` method with `personName` parameter value **"Neo"**. 

_**Note:** Comment the methods: CreateGreeting, UpdateGreeting, DeleteGreeting and ReadAllGreetings._

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-05.png)

6. Press **F5** to run the **"HelloWorld"** application.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-06.png)

7. Change the `personName` parameter value to **"Morpheus"** on calling `DisplayGreetingsByPersonName(string)` method.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-07.png)

8. Press **F5** to run the **"HelloWorld"** application.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-08.png)

### Compiled Query with Replace

1. On the `DisplayGreetingsByPersonName(string)` method, change the implementation of the compiled query. In the `Return` statement, remove the return value for the property `g.PersonName` and remain the property `g.GreetMessage`.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-09.png)

2. On returning the `g.GreetMessage` property in the `Return` statement, perform the `Replace(search, replacement)` method before calling the `As("GreetMessage")` method.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-10.png)

3. When displaying the `result.GreetMessage` on the console, just pass the `result.GreetMessage` property as a parameter value in the `Console.WriteLine` method since the `PersonName` is already concatenated to the `GreetMessage` property via `Replace` method.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-11.png)

4. Press **F5** to run the **"HelloWorld"** application.

![Blueprint41 Query](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Query-06.png)

You've successfully created the `Blueprint41` query and used to get a `Greeting` record.
## Blueprint41 CRUD

The following steps will guide you on how to create, read, update and delete an instance of `Greeting` entity.

### Setup the database connection and the datastore model 

Before your application can access the database using Blueprint41, we need to let it know where the database is, and what model of data that is stored in it.

1. On the `HelloWorld` project, select the file `Program.cs`, then include the following namespaces:

![using Namespaces](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-01.png)

2. Setup the database connection, specify the database server and its authentication credentials.

![Setup DB Connection](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-02.png)

3. Create an instance of your datastore model `DataStore` and call the `Execute` method to perform a database upgrade if it exists or creates the database if it's not.

![Datastore Upgrade](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-03.png)

You've successfully set up your database and the database model. Next, we will create data for the `Greeting` entity.

### Creating `Greeting` record

1. Create a static method `CreateGreetings`. In the method, create a transaction and instantiate the new objects for the `Greeting` entity.

![GreetingInstance](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-04.png)

_**Important:** Always commit the transaction to persist the objects created._

2. In the `Main` method, call the `CreateGreetings` method.

![GreetingInstance](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-05.png)

3.  Run the **"HelloWorld"** application. Select **Debug > Start Debugging** or you can press **F5**.

You have successfully created 2 records of the `Greeting` entity.

**Note:** _After creating the records, in the `Main` method, comment the line where the method `CreateGreetings` is called so that it won't create new records._

### Reading all `Greeting` records

1. To display the `Greeting` records with its properties `GreetMessage` and `PersonName`, 
create the static method `GetAllGreetings`. Then in the method, create a transaction and use the `Greeting.GetAll()` method to get all `Greeting` records. 

![DisplayGreeting](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-06.png)

2. In the `Main` method, call the `GetAllGreetings` method after the `CreateGreetings` method and perform the `Console.Read` method so that you can see the message in the console.

![DisplayGreeting](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-07.png)

3. Press **F5** to run the **"HelloWorld"** application.

![RunApplication](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-08.png)

After you've successfully displayed all the `Greeting` records. Next steps will guide you on how to update your `Greeting` records.

### Updating a `Greeting` record

1. To update a `Greeting` record, create the static method `UpdateGreeting`. In the method, create a transaction and get the `Greeting` record by calling the `Greeting.LoadByPersonName(string)` method and set personName parameter value to `"Neo"`. Change the value of the property `greeting.GreetMessage` to `"Hello World! I'm {0}."`. 

![UpdateRecord](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-09.png)

2. In the `Main` method, call the `UpdateGreetings` method after the `CreateGreetings` method and before the `ReadAllGreetingsMethod` method.

![DisplayGreeting](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-10.png)

3. Press **F5** to run the **"HelloWorld"** application.

![RunApplication](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-11.png)

**Note:** _After updating the record, in the `Main` method, comment the line where the method `UpdateGreetings` is called._

### Deleting a `Greeting` record

1. To delete the last `Greeting` record, create the static method `DeleteGreeting`. In the method, create a transaction and get the `Greeting` record by calling the `Greeting.LoadByPersonName(string)` method and set personName parameter value to `"Morpheus"`. After getting the record, use the method `greeting.Delete()` to delete this record.

![UpdateRecord](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-12.png)

2. In the `Main` method, call the `DeleteGreeting` method after the `UpdateGreetings` method and before the `ReadAllGreetingsMethod` method. 

![DisplayGreeting](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-13.png)

3. Press **F5** to run the **"HelloWorld"** application.

![RunApplication](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/CRUD-14.png)

You've successfully created, read, updated and deleted a `Greeting` record. Next topic, we will change the way on how we get the `Greeting` records by using [Blueprint41 query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query).

### **Next :** [Blueprint41 Query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query)

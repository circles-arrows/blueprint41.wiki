## Blueprint41 CRUD

The following steps will guide you on how to create, read, update and delete an instance of `Movie` and `Person` entity.

### Setup the database connection and the datastore model 

Before your application can access the database using Blueprint41, you need to let it know where the database is, and what model of data that is stored in it.

1. On the `MovieGraph` project, select the file `Program.cs`, then include the following namespaces:

```csharp
using Blueprint41;
using Blueprint41.Core;
using neo4j = Blueprint41.Neo4j.Persistence.Driver.v4;  // Driver.v5 will be coming soon
using Domain.Data.Manipulation;
using MovieGraph.Model;
using Domain.Data.Query;
```

2. In the `Main` method, set up the database connection, specify the database server and its authentication credentials.

```csharp
neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
PersistenceProvider.CurrentPersistenceProvider = driver;
```

3. In the `Main` method, create an instance of your datastore model `DataStore` and call the `Execute` method to perform a database upgrade if it already exists or creates the database if it's not.

```csharp
Datastore model = new Datastore();
model.Execute(true);
```

You've successfully set up your database and the database model. Next, you will create data for the `Movie` and `Person` entity.

### Creating `Movie` and `Person` record

1. In the file `Program.cs`, create a static method `CreateMoviesAndActors` and in that method, create a transaction and instantiate the new objects for the `Movie` and `Person` entity.

```csharp
private static void CreateMoviesAndActors()
{
    using (Transaction.Begin(true))
    {
        Movie matrix = new Movie()
        {
            title = "The Matrix",
            tagline = "Welcome to the Real World",
            released = 1999
        };

        Person keanu = new Person()
        {
            name = "Keanu Reeves",
            born = 1964
        };

        Person laurence = new Person()
        {
            name = "Laurence Fishburne",
            born = 1961
        };
        
        Movie cloudAtlas = new Movie()
        {
            title = "Cloud Atlas",
            tagline = "Everything is connected",
            released = 2012
        };

        Person tomH = new Person()
        {
            name = "Tom Hanks",
            born = 1956
        };

        Transaction.Commit();
    }
}
```

_**Important:** Always commit the transaction to persist the objects created._

_**Note:** When having database changes, you should use the `Transaction.Begin(true)` else `Transaction.Begin()` when just having a query._


### Creating Relationship for `Movie`, `Person` and `Genre` 

2. In the `CreateMoviesAndActors` method, copy the code below and paste it before the line `Transaction.Commit()`.

```csharp
matrix.Actors.Add(keanu);
matrix.Actors.Add(laurence);
matrix.Actors.Add(tomH);
matrix.Genres.Add(Genre.Load(Genre.StaticData.Name.Action));
matrix.Genres.Add(Genre.Load(Genre.StaticData.Name.Sci_Fi));

cloudAtlas.Actors.Add(tomH);
cloudAtlas.Genres.Add(Genre.Load(Genre.StaticData.Name.Sci_Fi));

```
This code will add `Person` `keanu` and `laurence` as `Actors` on the `Matrix` `Movie`, and `tomH` on `"Cloud Atlas"` movie. The `Movie` `Matrix` will also have `Action` and `Sci-Fi` genres; `Sci-Fi` for `"Cloud Atlas"` `Movie`.

3. In the `Main` method, call the `CreateMoviesAndActors` method.

```csharp
static void Main(string[] args)
{
    neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
    PersistenceProvider.CurrentPersistenceProvider = driver;

    Datastore model = new Datastore();
    model.Execute(true);

    CreateMoviesAndActors();
}
```

3.  Run the **"MovieGraph"** application. Select **Debug > Start Debugging** or press **F5**.

You have successfully created records of the `Movie` and `Person` entity.

![Create Records](https://github.com/circles-arrows/blueprint41/assets/121929116/bb757d02-d4ea-460e-9c2d-52ddce1fd619)
![image](https://github.com/circles-arrows/blueprint41/assets/121929116/b4486ec0-aef6-4a12-a27c-b0be20259b61)
![image](https://github.com/circles-arrows/blueprint41/assets/121929116/94992055-51e3-420d-8dab-12151d6d38e6)

**Note:** _After creating the records, in the `Main` method, comment the line where the method `CreateMoviesAndActors` is called so that it won't create duplicate records._

### Get `Movies` and its `Actors`

1. To display the `Movie` records with its properties `title`, `tagline` and `released`, 
create the static method `GetMoviesAndTheActors`. Then in that method, create a transaction and use the `Movie.GetAll()` method to get all `Movie` records. 

```csharp
private static void GetMoviesAndTheActors()
{
    using (Transaction.Begin())
    {
        foreach (Movie movie in Movie.GetAll())
        {
            Console.WriteLine($"Movie: { movie.title }, Tagline: { movie.tagline }, Released: { movie.released }");

            // Get Genres
            foreach (Genre genre in movie.Genres)
            {
                Console.WriteLine($"    Genre: { genre.Name }");
            }

            // Get Actors
            foreach (Person actor in movie.Actors)
            {
                Console.WriteLine($"    Actor: { actor.name }, Born: { actor.born }");
            }
        }

        //No commit needed, since we're only reading anyway...
    }
}
```

2. In the `Main` method, call the `GetMoviesAndTheActors` method after the `CreateMoviesAndActors` method and perform the `Console.Read` method so that you can see the message in the console.

```csharp
static void Main(string[] args)
{
    neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
    PersistenceProvider.CurrentPersistenceProvider = driver;

    Datastore model = new Datastore();
    model.Execute(true);

    //CreateMoviesAndActors();
    
    GetMoviesAndTheActors();

    Console.ReadKey();
}
```

3. Press **F5** to run the **"MovieGraph"** application.

![Run_GetMoviesAndTheActors](https://i.imgur.com/vL7dsFx.png)

After you've successfully displayed all the `Movie` records, next steps will guide you on how to delete a `Movie` record.

### Deleting a `Movie` record

1. To delete the `Movie` record, create the static method `DeleteMovie(string)`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` method and set `movieTitle` parameter value to `"Cloud Atlas"`. After getting the record, make sure to remove the relationships for `Actors` and `Genres` first. Use the method `movie.Delete()` to delete the record.

```csharp
private static void DeleteMovie(string movieTitle)
{
    using (Transaction.Begin(true))
    {
        Movie movie = Movie.LoadBytitle(movieTitle);

        if (movie != null)
        {
            movie.Actors.Clear();
            movie.Genres.Clear();
            movie.Delete();
            Console.WriteLine($@"Movie ""{ movieTitle }"" successfully deleted.");
        }

        Transaction.Commit();
    }
}
```

2. In the `Main` method, call the `DeleteMovie` method after the `CreateMoviesAndActors` method and before the `GetMoviesAndTheActors` method. 

**Note:** _Comment the line where the method `GetMoviesAndTheActors` is called so that it won't display the other movie records._ 

```csharp
static void Main(string[] args)
{
    neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
    PersistenceProvider.CurrentPersistenceProvider = driver;

    Datastore model = new Datastore();
    model.Execute(true);

    //CreateMoviesAndActors();    
    
    DeleteMovie("Cloud Atlas");
    
    //GetMoviesAndTheActors();

    Console.ReadKey();
}
```

3. Press **F5** to run the **"MovieGraph"** application.

![Run_DeleteMovie](https://i.imgur.com/nSaOhas.png)

You've successfully deleted the `Movie` `"Cloud Atlas"`. Next is to update a `Movie` record.

### Updating a `Movie` record

1. To update a `Movie` record, create the static method `UpdateMovie`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` method and set `title` parameter value to `"The Matrix"`. Change the values of the following properties:

    | Property | Value                              |
    |----------|------------------------------------|
    |title     |The Matrix Reload                   |
    |tagline   |Reload before the revolution begins.|
    |released  |2003                                |

```csharp
private static void UpdateMovie()
{
    using (Transaction.Begin(true))
    {
        Movie movie = Movie.LoadBytitle("The Matrix");

        if (movie != null)
        {
            movie.title = "The Matrix Reload";
            movie.tagline = "Reload before the revolution begins.";
            movie.released = 2003;
        }

        Transaction.Commit();
    }
}
```

2. In the `Main` method, call the `UpdateMovie` method after the `DeleteMovie` method and before the `GetMoviesAndTheActors` method.

```csharp
static void Main(string[] args)
{
    neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
    PersistenceProvider.CurrentPersistenceProvider = driver;

    Datastore model = new Datastore();
    model.Execute(true);

    //CreateMoviesAndActors();
    
    //DeleteMovie("Cloud Atlas");
    
    UpdateMovie();
    
    GetMoviesAndTheActors();

    Console.ReadKey();
}
```

3. Press **F5** to run the **"MovieGraph"** application.

![RunApplication](https://i.imgur.com/Wc5jDsd.png)

You've successfully created, read, updated and deleted a `Movie` record. Next topic, we will change the way on how we get the `Movie` records by using [Blueprint41 query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query).

### **Next :** [Blueprint41 Query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query)

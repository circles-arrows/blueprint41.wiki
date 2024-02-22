## Blueprint41 CRUD

The following steps will guide you on how to create, read, update and delete an instance of `Movie` and `Person` entity.

### Setup the database connection and the datastore model 

Before your application can access the database using Blueprint41, you need to let it know where the database is, and what model of data that is stored in it.

1. On the `MovieGraph` project, select the file `Program.cs`, then include the following namespaces:

    ```csharp
    using Blueprint41;
    using Blueprint41.Core;
    using neo4j = Blueprint41.Neo4j.Persistence.Driver.v5;
    using Domain.Data.Manipulation;
    using MovieGraph.Model;
    using Domain.Data.Query;
    ```

2. In the `Main` method, set up the database connection, specify the database server and its authentication credentials.

    ```csharp
    neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]", "[OPTIONAL_DATABASE_NAME]");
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

            Movie johnWick = new Movie()
            {
                title = "John Wick",
                tagline = "Revenge is all he has left",
                released = 2014
            };

            Movie toyStory = new Movie()
            {
                title = "Toy Story 4",
                tagline = "Welcome to the Real World",
                released = 2019
            };

            Movie cloudAtlas = new Movie()
            {
                title = "Cloud Atlas",
                tagline = "Everything is connected",
                released = 2012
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

            Person tom = new Person()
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
    matrix.AddActor(keanu, roles: new string[] { "Thomas Anderson" });
    matrix.AddActor(laurence, roles: new string[] { "Morpheus" });
    matrix.AddGenre(Genre.Load(Genre.StaticData.Name.Action));
    matrix.AddGenre(Genre.Load(Genre.StaticData.Name.Sci_Fi));

    tom.AddMovieReview(matrix, rating: 5, summary: "Nice Movie! Excellent!");
    keanu.AddFollower(laurence);                               

    johnWick.AddActor(keanu, roles: new string[] { "John Wick" });
    johnWick.AddGenre(Genre.Load(Genre.StaticData.Name.Action));

    cloudAtlas.AddActor(tom, roles: new string[] { "Dr. Henry Goose", "Hotel Manager", "Isaac Sachs", "Dermot Hoggins", "Zachry" });
    cloudAtlas.AddGenre(Genre.Load(Genre.StaticData.Name.Sci_Fi));
    cloudAtlas.AddGenre(Genre.Load(Genre.StaticData.Name.Drama));

    toyStory.AddActor(tom, roles: new string[] { "Woody (voice)" });
    toyStory.AddActor(keanu, roles: new string[] { "Duke Caboom (voice)" });
    toyStory.AddGenre(Genre.Load(Genre.StaticData.Name.Animation));

    ```
    This code will add `Person` `keanu` and `laurence` as `Actors` on the `"The Matrix"` movie, and `tom` on `"Cloud Atlas"` movie. The `Movie` `Matrix` will also have `Action` and `Sci-Fi` genres; `Sci-Fi` for `"Cloud Atlas"` `Movie`.

3.  In the `Main` method, call the `CreateMoviesAndActors` method.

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

![Create Records](https://github.com/circles-arrows/blueprint41/assets/121929116/94992055-51e3-420d-8dab-12151d6d38e6)

![contains genre](https://github.com/circles-arrows/blueprint41/assets/121929116/ae6ff348-825f-47de-babb-d2091091319e)

**Note:** _After creating the records, in the `Main` method, comment the line where the method `CreateMoviesAndActors` is called so that it won't create duplicate records._

### Get `Movies` and its `Genres` and `Actors`

1. To display the `Movie` records with its properties (`title`, `tagline`,`released`), `Genres` and it's `Actors`. Create the static method `GetMoviesAndTheActors`. Then in that method, create a transaction and use the `Movie.GetAll()` method to get all `Movie` records. 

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

![Run_GetMoviesAndTheActors](https://github.com/circles-arrows/blueprint41/assets/121929116/de552865-d9ac-4e7f-a389-3a6a3de852f9)

After you've successfully displayed all the `Movie` records, next steps will guide you on how to delete a `Movie` record.

### Deleting a `Movie` record

1. To delete the `Movie` record, create the static method `DeleteMovie(string)`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` method and set `movieTitle` parameter value to `"Cloud Atlas"`. After getting the record, make sure to remove the relationships for `Actors` and `Genres` first. Use the method `movie.Delete()` to delete the record.


    ```csharp
    private static void DeleteMovie(string movieTitle)
    {
        using (Transaction.Begin(true))
        {
            Movie movie = Movie.LoadBytitle(movieTitle);

            if (movie is not null)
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

![Run_DeleteMovie](https://github.com/circles-arrows/blueprint41/assets/121929116/e648a624-4ba2-4882-b835-dda04c4faf4f)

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

            if (movie is not null)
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

![Run_Update](https://github.com/circles-arrows/blueprint41/assets/121929116/a24c6f90-69a9-4515-a0f4-8475a59e7f8d)

### Updating a Relationship property

1. To update the `ACTED_IN` relationship property, create the static method `UpdateRelationships`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` and get `Actor` by calling the `Person.LoadByname(string)` method. Change the value of the `ACTED_IN` relationship `roles` property:

    | Property | Value                              |
    |----------|------------------------------------|
    |roles     |"Thomas Anderson", "Neo", "The One" |

   There are 4 options on how to query the `ACTED_IN` relationship:

    **Option 1 :** Load all ACTED_IN and filter via blueprint41 expression and assign new values via json notation.
    ```csharp
    ACTED_IN.Where(alias => alias.Person(actor))
            .Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });
    ```
    **Option 2 :** Load all ACTED_IN via actor only and assign new values via json notation.
    ```csharp
    actor.ActedMovieRelations().Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });
    ```

    **Option 3 :** Load all ACTED_IN and filter via blueprint41 expression and assign new values via json notation.
    ```csharp
    actor.ActedMoviesWhere(alias => alias.roles == new string[] { "Thomas Anderson" })
         .Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });
    ```

    **Option 4 :** Load ACTED_IN via actor and json notation and assign new values via json notation.
    ```csharp
    actor.ActedMoviesWhere(roles: new string[] { "Thomas Anderson" })
         .Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });
    ```
   We can choose either option 3 or 4, because we only need to update the `ACTED_IN` relationship where the `roles` are **`"Thomas Anderson"`**.
   
    ```csharp
    private static void UpdateRelationships()
    {
        using (Transaction.Begin(true))
        {
            var actor = Person.LoadByname("Keanu Reeves");

            // Option 3 - Load ACTED_IN via actor and blueprint41 expression and assign new value via json notation.
            //actor.ActedMoviesWhere(alias => alias.roles == new string[] { "Thomas Anderson" })
            //     .Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });

            // Option 4 - Load ACTED_IN via actor and json notation and assign new values via json notation.
            actor.ActedMoviesWhere(roles: new string[] { "Thomas Anderson" })
                 .Assign(roles: new string[] { "Thomas Anderson", "Neo", "The One" });

            Transaction.Commit();
        }
    }
    ```

2. In the `Main` method, call the `UpdateRelationships` method after the `UpdateMovie` method and before the `GetMoviesAndTheActors` method.

    ```csharp
    static void Main(string[] args)
    {
        neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
        PersistenceProvider.CurrentPersistenceProvider = driver;

        Datastore model = new Datastore();
        model.Execute(true);

        //CreateMoviesAndActors();
    
        //DeleteMovie("Cloud Atlas");
    
        //UpdateMovie();

        UpdateRelationships();
    
        GetMoviesAndTheActors();

        Console.ReadKey();
    }
    ```

3. Press **F5** to run the **"MovieGraph"** application. You've successfully updated the `ACTED_IN` relationship.

### Get Relationships By Property Value

1. To get the `ACTED_IN` relationships by property value, create the static method `GetRelationshipsByPropertyValue`. In the method, create a transaction and get the `ACTED_IN` relationship by calling the `ACTED_IN.Where(jsonNotation)` or the `ACTED_IN.Where(expression)`.

    ```csharp
    private static void GetRelationshipsByPropertyValue()
    {
        using (Transaction.Begin())
        {
            Console.WriteLine($"\n Get relationship with roles: \"Thomas Anderson\", \"Neo\", \"The One\" ");

            foreach (var actedIn in ACTED_IN.Where(roles: new string[] { "Thomas Anderson", "Neo", "The One" }))
            {
                Console.WriteLine($" (in:Person {{ name: '{actedIn.Person.name}' }})-[rel:ACTED_IN {{ roles: [{string.Join(", ", actedIn.roles.Select(item => "'" + item + "'"))}] }}]-(out:Movie {{ title: '{actedIn.Movie.title}' }})");
            }

            Console.WriteLine($"\n Get relationship with roles: \"Neo\" ");

            foreach (var actedIn in ACTED_IN.Where(rel => rel.roles.Any("Neo")))
            {
                Console.WriteLine($" (in:Person {{ name: '{actedIn.Person.name}' }})-[rel:ACTED_IN {{ roles: [{string.Join(", ", actedIn.roles.Select(item => "'" + item + "'"))}] }}]-(out:Movie {{ title: '{actedIn.Movie.title}' }})");
            }
        }
    }
    ```

2. In the `Main` method, call the `GetRelationshipsByPropertyValue` method after the `GetMoviesAndTheActors` method.

    ```csharp
    static void Main(string[] args)
    {
        neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
        PersistenceProvider.CurrentPersistenceProvider = driver;

        Datastore model = new Datastore();
        model.Execute(true);

        //CreateMoviesAndActors();
        
        //DeleteMovie("Cloud Atlas");
    
        //UpdateMovie();

        //UpdateRelationships();
    
        //GetMoviesAndTheActors();
    
        GetRelationshipsByPropertyValue();

        Console.ReadKey();
    }
    ```

3. Press **F5** to run the **"MovieGraph"** application.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/d719d153-bdc3-4f09-ba0c-1d5f42a9f98f)

### Get `Actors` from relationship and Add to a `Movie`

1. To get the actors from `ACTED_IN` relationship and add to a new `Movie`, create the static method `GetActorsFromRelationshipAndAddToMovie`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` method and set `movieTitle` parameter value to **`"The Matrix Reloaded"`**. After getting the record, load `ACTED_IN` relationship by calling the method `matrix.ActorsWhere(jsonNotation)`.

    ```csharp
    private static void GetActorsFromRelationshipAndAddToMovie()
    {
        using (Transaction.Begin(true))
        {
            var matrix = Movie.LoadBytitle("The Matrix Reloaded");

            var acted_in = matrix.ActorsWhere(roles: new string[] { "Morpheus" }).First();

            var laurence = acted_in.Person;

            acted_in = matrix.ActorsWhere(roles: new string[] { "Thomas Anderson", "Neo", "The One" }).First();

            var keanu = acted_in.Person;

            Movie johnWick2 = new Movie()
            {
                title = "John Wick: Chapter 2",
                tagline = "The Only Way Out Is Back In",
                released = 2017
            };

            johnWick2.AddActor(keanu, roles: new string[] { "John Wick" });
            johnWick2.AddActor(laurence, roles: new string[] { "Bowery King" });

            Transaction.Commit();
        }
    }
    ```

2. In the `Main` method, call the `GetActorsFromRelationshipAndAddToMovie` method after the `UpdateRelationships` method and before the `GetMoviesAndTheActors` method.

    ```csharp
    static void Main(string[] args)
    {
        neo4j.Neo4jPersistenceProvider driver = new neo4j.Neo4jPersistenceProvider("bolt://localhost:7687", "[USERNAME_HERE]", "[PASSWORD_HERE]");
        PersistenceProvider.CurrentPersistenceProvider = driver;

        Datastore model = new Datastore();
        model.Execute(true);

        //CreateMoviesAndActors();
    
        //DeleteMovie("Cloud Atlas");
    
        //UpdateMovie();

        //UpdateRelationships();

        GetActorsFromRelationshipAndAddToMovie();

        GetMoviesAndTheActors();
    
        //GetRelationshipsByPropertyValue();

        Console.ReadKey();
    }
    ```

3. Press **F5** to run the **"MovieGraph"** application.

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/740fd50b-8f06-48c4-b10c-727ec3d5fd45)

![image](https://github.com/circles-arrows/blueprint41/assets/121929116/14332a56-8222-4fc0-8e37-ae49818d3c14)

You've successfully created, read, updated and deleted a `Movie` record and `ACTED_IN` relationship. Next topic, we will change the way on how we get the `Movie` records by using [Blueprint41 query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query).

### **Next :** [Blueprint41 Query](https://github.com/circles-arrows/blueprint41/wiki/Blueprint41-Query)

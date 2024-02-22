## Blueprint41 Relationships

The following steps will guide you on how to load and update an instance of `ACTED_IN` relationship.

### Load Relationships 

There are 4 options on how to load the **`ACTED_IN`** relationship:

1. Load all **`ACTED_IN`** and filter via blueprint41 expression.
    ```csharp
    ACTED_IN.Where(alias => alias.Person(actor));
    ```

2. Load all **`ACTED_IN`** via actor only.
    ```csharp
    actor.ActedMovieRelations();
    ```

3. Load all **`ACTED_IN`** via actor and filter via blueprint41 expression.
    ```csharp
    actor.ActedMoviesWhere(alias => alias.roles == new string[] { "Thomas Anderson" });
    ```

4. Load all **`ACTED_IN`** via actor and json notation.
    ```csharp
    actor.ActedMoviesWhere(roles: new string[] { "Thomas Anderson" });
    ```

### Updating a Relationship property

To update relationship values, use the `Assign(jsonNotation)` method.

1. To update the `ACTED_IN` relationship property, create the static method `UpdateRelationships`. In the method, create a transaction and get the `Movie` record by calling the `Movie.LoadBytitle(string)` and get `Actor` by calling the `Person.LoadByname(string)` method. Change the value of the `ACTED_IN` relationship `roles` property:

    | Property | Value                              |
    |----------|------------------------------------|
    |roles     |"Thomas Anderson", "Neo", "The One" |

    For loading relationship, we can choose either option 3 or 4, because we only need to update the `ACTED_IN` relationship where the `roles` are **`"Thomas Anderson"`**.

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

3. Press **F5** to run the **"MovieGraph"** application. You've successfully updated the **`ACTED_IN`** relationship.


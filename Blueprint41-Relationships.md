## Blueprint41 Relationships

The following steps will guide you on how to load and update an instance of `ACTED_IN` relationship.

### Load Relationships 

There are 4 options on how to load the ACTED_IN relationship:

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

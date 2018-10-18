# Creating Entities

### Abstract Entity

1. Insert a new entity and name it as **“Base”** and add new properties _(Uid and Description)_.

| Name         | Is Key        | Optional  | Type     | Index  |
| -------------|:-------------:|:---------:|:--------:|:------:|
| Uid          | True          | False     | string   | Unique |
| Description  | False         | True      | string   | None   |

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/21-GraphModeller.png)

2. Set the **“Base”** as an **Abstract** entity type.

![Check Static Data](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/22-GraphModeller.png)

3. Remove the **Uid** property in the **"Person", "Movie"** and **"Genre"** entity. 

![Remove property](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/23-GraphModeller.png)

![Remove property](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/24-GraphModeller.png)

![Remove property](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/25-GraphModeller.png)

4. In the properties pane, set the base entity of **"Person"**, **"Movie"** and **"Genre"** as **"Base"**.

![Set Base Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/26-GraphModeller.png)

You can now see in the properties pane that **"Person", "Movie"** and **"Genre"** inherit the properties from **"Base"** entity. 

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/27-GraphModeller.png)

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/28-GraphModeller.png)

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/29-GraphModeller.png)

You have successfully created an **Abstract** entity type and used it as a base entity of the other entities. 

### Virtual Entity

If you don't want to store the **"Base"** label on the graph database, you can check the **"Virtual"** to make it as **Virtual** entity type.

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/30-GraphModeller.png)

Now, you can see that the **"Base"** entity has changed its color to white displaying as **Virtual** entity.

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/31-GraphModeller.png)

You have successfully created a **Virtual** entity type and have used it as a base entity.

Let's take a look at how to create relationships between entities.

### Next : [Creating Relationships](https://github.com/circles-arrows/blueprint41/wiki/Entity-Relationships)
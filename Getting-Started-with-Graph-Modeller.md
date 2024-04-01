# Getting Started with Graph Modeller

## Prerequisites

Before installing Graph Modeller tool, we need to have the **[Microsoft .NET Framework](https://go.microsoft.com/fwlink/?LinkId=2085155)** (version **4.8** or higher) installed.

[Download](https://github.com/circles-arrows/blueprint41/releases/download/ModellerVersion_v1.10.0/Blueprint41Modeller-v1.10.0.msi) and install Graph Modeller to get started.

## The "MovieGraph" Dataset

Let's use the **Movie Graph** dataset from Neo4j to create our graph model using the **Graph Modeller**.

![MovieGraph](https://s3.amazonaws.com/dev.assets.neo4j.com/wp-content/uploads/20170712113752/movies.png)

### The Desired "MovieGraph" Model:
![](https://)
![Graph Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/41-GraphModeller.png)
![](https://)


You can start defining the **Main Model** by following these step-by-step tutorials.

## <a id="DefiningModel"></a>Defining the "MovieGraph" Model

1. Open the **Blueprint41 Graph Modeller** tool and select **File > New** from the menu bar or you can click the **New** button.

![New Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/01-GraphModeller.png)

2. Select a destination to save your model as an XML file.

![Save Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/02-GraphModeller.png)

After saving your model in a file, you can start adding entities and their relationships.

## <a id="CreatingEntities"></a>Creating Entities

Now, let's begin by creating the **"Person"** and **"Movie"** entities.

### <a id="NormalEntity"></a>Normal Entity

1. Right-click in the layout board and select **Insert New Entity**.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/03-GraphModeller.png)

![New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/04-GraphModeller.png)

2. Rename the newly created entity. Select the new entity and on the **Properties** pane, set the value as **“Person”** for **Neo4j Label** and **Entity Name**.

![Rename Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/05-GraphModeller.png)

3. Add new properties _(Uid, Born, Name)_ to the **“Person”** entity.

| Name     | Is Key        | Optional  | Type     | Index  |
| ---------|:-------------:|:---------:|:---------|:-------|
| Uid      | True          | False     | string   | Unique |
| Born     | False         | False     | DateTime | None   |
| Name     | False         | False     | string   | None   |

![New Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/06-GraphModeller.png)

4. After creating the **“Person”** entity, insert another one. Right-click to the layout board and click **Insert New Entity**.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/07-GraphModeller.png)

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/08-GraphModeller.png)

5. Rename the newly added entity as **"Movie"**.

![Rename Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/09-GraphModeller.png)

6. Add new properties _(Uid, Tagline, Title and Released)_ to the **“Movie”** entity.

| Name     | Is Key        | Optional  | Type     | Index  |
| ---------|:-------------:|:---------:|:--------:|:------:|
| Uid      | True          | False     | string   | Unique |
| Tagline  | False         | False     | string   | None   |
| Title    | False         | False     | string   | None   |
| Released | False         | False     | DateTime | None   |

![New Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/10-GraphModeller.png)

You have successfully created the normal type of entity. 

### <a id="FunctionalID"></a>Functional ID

Next, we need to add **Functional Id** for the entities that we created. 

**Functional Id** will be the one that generates the key/id for the entities.
For more details, see [Functional ID](https://github.com/circles-arrows/functionalid/blob/master/README.md).

1. Add functional Id for the **“Person”** entity. Select the **"Person"** entity and click **Add Functional ID** button to set its **Functional ID**.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/11-GraphModeller.png)

2. On the **Update Functional Id** dialog, set the type as **“Hash”**, name as **“Person”**, prefix as **“P_”** and then click **Save** button.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/12-GraphModeller.png)

3. Add a functional Id for the **“Movie”** entity, set the type as **“Hash”**, name as **“Movie”**, prefix as **“M_”** and then click **Save** button.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/13-GraphModeller.png)

To make changes on the **Functional Id**, go to the settings toolbar and select **Manage Functional Id**.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/14-GraphModeller.png)

You can create new, update or delete existing **Functional Id**.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/15-GraphModeller.png)

After adding the **Functional ID**s, we'll take a look at how to create a [StaticData](https://github.com/circles-arrows/blueprint41/wiki/StaticData-Entity) entity.

### Next : [Creating StaticData Entity](https://github.com/circles-arrows/blueprint41/wiki/StaticData-Entity)
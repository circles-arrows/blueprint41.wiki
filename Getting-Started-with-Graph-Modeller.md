# Getting Started with Graph Modeller

Before installing Graph Modeller tool, install first the **[Microsoft .NET Framework](https://www.microsoft.com/en-us/download/details.aspx?id=30653)** at least **.NET 4.7.1**.

[Download](https://www.blueprint41.com/download/Blueprint41ModellerSetup.exe) and install Graph Modeller to get started.

You can start by defining the **Main Model** by following these step-by-step tutorials.

## Defining Your First Model

1. Open the **Blueprint41 Graph Modeller** tool and select **File > New** from the menu bar or you can click the **New** button.

![New Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/01-GraphModeller.png)

2. Select a destination to save your model as an XML file.

![Save Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/02-GraphModeller.png)

After saving your model in a file, you can start adding entities and their relationships.

## Creating Entities

### Normal Entity

1. Right-click in the layout board and select **Insert New Entity**.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/03-GraphModeller.png)

![New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/04-GraphModeller.png)

2. Rename the newly created entity. Select the new entity and on the **Properties** pane, set the value as **“Greeting”** for **Neo4j Label** and **Entity Name**.

![Rename Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/05-GraphModeller.png)

3. Add new properties _(Uid, Message)_ to the **“Greeting”** entity.

![New Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/06-GraphModeller.png)

4. After creating the **“Greeting”** entity, insert another one. Right-click to the layout board and click **Insert New Entity**.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/07-GraphModeller.png)

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/08-GraphModeller.png)

5. Rename the newly added entity as **"Person"**.

![Rename Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/09-GraphModeller.png)

6. Add new properties _(Uid and Name)_ to the **“Person”** entity.

![New Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/10-GraphModeller.png)

You have successfully created the normal type of entity. 

Next, we need to add functional Id for the entities that we created. 

For more details, see [Functional ID](https://github.com/circles-arrows/functionalid/blob/master/README.md).

#### Adding Functional ID

1. Add functional Id for **“Greeting”** entity. Select the **"Greeting"** entity and click **Add Functional ID** button to set the **Functional ID**.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/11-GraphModeller.png)

2. On the **Update Functional Id** dialog, set the type as **“Numeric”**, name as **“Greeting”**, prefix as **“G_”** and then click **Save** button.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/12-GraphModeller.png)

3. Add a functional Id for the **“Person”** entity, set the type as **“Numeric”**, name as **“Person”**, prefix as **“P_”** and then click **Save** button.

![Add Functional ID](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/13-GraphModeller.png)

After adding the **Functional ID**s, we'll take a look on how to create a [StaticData](https://github.com/circles-arrows/blueprint41/wiki/StaticData-Entity) entity type.

### Next : [Creating StaticData Entity](https://github.com/circles-arrows/blueprint41/wiki/StaticData-Entity)
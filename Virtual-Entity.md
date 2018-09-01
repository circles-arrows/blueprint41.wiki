## Creating Entities

### Virtual Entity

1. Insert a new entity and name it as **“BaseEntity”** and add a **“Uid”** property as a **string** type, set index as **unique** and check the **IsKey** field.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/26-GraphModeller.png)

2. Set the **“BaseEntity”** as a **Virtual** entity type. 

![Set Virtual Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/27-GraphModeller.png)

As you've noticed, the **Abstract** entity has automatically checked. It is because the **Virtual** entity type is also an **Abstract** entity type.

3. Set the base entity for **“Person”**, **“Title”**, **“Greeting”** and **"SocialMedia"**. Go to properties pane, select the **"BaseEntity"** for their base entity.

![Set Base Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/28-GraphModeller.png)

You can now see in the properties pane that the **"Person"**, **"Greeting"**, **"Title"** and **"SocialMedia"** entities inherit the properties from **"BaseEntity"**. 

![Inherited Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/29-GraphModeller.png)

But there's a problem: the entities that inherit the **"BaseEntity"** now contain two **"Uid"** properties.

![Duplicate Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/30-GraphModeller.png)

To resolve this, we need to delete the property **"Uid"** from **"Person"**, **"Greeting"**, **"Title"** and **"SocialMedia"** entities. 

4. Select the **Person** entity and in the properties pane, select the row for property **"Uid"** and press **Delete** key on your keyboard. 

![Set Base Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/31-GraphModeller.png)

You can continue deleting the **"Uid"** property for the **“Title”**, **“Greeting”** and **"SocialMedia"** entities.

You have successfully created a **Virtual** entity type and have used it as a base entity.

Let's take a look at how to create relationships between entities.

### Next : [Creating Relationships](https://github.com/circles-arrows/blueprint41/wiki/Entity-Relationships)
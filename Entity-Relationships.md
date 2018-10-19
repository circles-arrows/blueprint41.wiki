# Creating Relationships

1. Create a relationship between **“Person”** and **“Movie”** entity. First, select the **“Person”** entity and then right-click the **“Movie”** entity. Select **Insert Relationship > (Source Property Type) Collection > (Target Property Type) Collection**

![Create Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/32-GraphModeller.png)

To see the current relationships, go to the **Properties** pane **>** **Relationships** table.

![Current Relationships](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/33-GraphModeller.png)

2. Update the current relationship to change its relationship name and other attributes.

![Update Relationships](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/34-GraphModeller.png)

Now, the **“Person”** entity will have an **“ActedIn”** property with a collection type of **Movie** entity, and the **“Movie”** entity will have an **“Actors”** property with a collection type of **Person** entity.

![Show Labels](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/35-GraphModeller.png)

3. Create the other relationships between the **"Person"** and **"Movie"** entity.

![Other Relationships](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/37-GraphModeller.png)

4. To show the relationship labels, go to the toolbar and click the **"Show Labels"** button.

![Show Labels](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/77-GraphModeller.png)

Oopss! :open_mouth: Look's like the labels didn't display well. 

To fix this, go to **View > Sugiyama**.

![Show Labels](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/78-GraphModeller.png)

Tada! :sparkles: You can now see labels orderly.

![Show Labels](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/79-GraphModeller.png)

You can adjust it manually to look more presentable.

![Show Labels](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/38-GraphModeller.png)

5. Let's create a relationship between **“Movie”** and **“Genre”** entity. Select the **“Movie”** entity and then right-click the **“Genre”** entity. Select **Insert Relationship > (Source Property Type) Lookup > (Target Property Type) Collection**

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/39-GraphModeller.png)

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/40-GraphModeller.png)

The **“Movie”** entity will have a **“Genre”** property with a lookup type, and the **“Genre”** entity will have a **“Movies”** property with a collection type.

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/41-GraphModeller.png)

To update the relationships of **"Movie"** entity, click the entity and go to the **Properties** pane and on the **Relationships** group, you can manually change its relationship details.

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/42-GraphModeller.png)

Congratulations! :tada: You have successfully defined your **Main Model**. 

Now, let's take a look at how the code generation works.

### Next : [Code Generation and Blueprint41](https://github.com/circles-arrows/blueprint41/wiki/Code-Generation-and-Blueprint41)
## Creating Relationships

1. Create a relationship between **“Person”** and **“Greeting”** entities. First, select the **“Person”** entity and then right-click the **“Greeting”** entity. Select **Insert Relationship > (Source Property Type) Collection > (Target Property Type) Lookup**

![Create Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/32-GraphModeller.png)

The **“Person”** entity will have a **“Greetings”** property with a collection type, and the **“Greeting”** entity will have a **“Person”** property with a lookup type. 

![Create Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/33-GraphModeller.png)

2. Let's create a relationship between **“Person”** and **“Title”** entities. Select the **“Person”** entity and then right-click the **“Title”** entity. Select **Insert Relationship > (Source Property Type) Lookup > (Target Property Type) Lookup**

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/35-GraphModeller.png)

The **“Person”** entity will have a **“Title”** property with a lookup type, and the **“Title”** entity will have a **“Person”** property with a lookup type.

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/36-GraphModeller.png)

3. Create a relationship between **“Person”** and **“SocialMedia”** entities. Select the **“Person”** entity and then right-click the **“SocialMedia”** entity. Select **Insert Relationship > (Source Property Type) Lookup > (Target Property Type) Lookup**

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/37-GraphModeller.png)

The **“Person”** entity will have a **“SocialMedia”** property with a lookup type, and the **“SocialMedia”** entity will have a **“Person”** property with a lookup type.

To update the relationships, click the entity and go to the **Properties** pane and on the **Relationships** group, you can manually change its relationship details.

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/38-GraphModeller.png)

![Manage Relationship](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/39-GraphModeller.png)

Congratulations! :tada: You have successfully defined your **Main Model**. 
Now, let's take a look at the anatomy of Graph Modeller.

### Next : [Graph Modeller's Anatomy](https://github.com/circles-arrows/blueprint41/wiki/Graph-Modellers-Anatomy)
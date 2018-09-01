## Creating Entities

### Abstract Entity

1. Insert a new entity and name it as **“SocialMedia”** and add new properties _(Uid and Account)_.

![Insert New Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/21-GraphModeller.png)

2. Set the **“SocialMedia”** as an **Abstract** entity type.

![Check Static Data](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/22-GraphModeller.png)

3. Insert three entities and name them as **"Facebook"**, **"Twitter"** and **"Instagram"**.

![Insert 3 Entities](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/23-GraphModeller.png)

4. In the properties pane, set the **Base Entity** of **"Facebook"**, **"Twitter"** and **"Instagram"** as **"SocialMedia"**.

![Set Base Entity](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/24-GraphModeller.png)

You can now see in the properties pane that **"Facebook"**, **"Twitter"** and **"Instagram"** inherit the properties from **"SocialMedia"**. 

![Inherits Properties](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/25-GraphModeller.png)

You have successfully created an **Abstract** entity type and used it as a base entity of the other entities. Next, we'll create another type of abstract entity which is the [virtual](https://github.com/circles-arrows/blueprint41/wiki/Virtual-Entity) entity type.

### Next : [Creating Virtual Entity](https://github.com/circles-arrows/blueprint41/wiki/Virtual-Entity)
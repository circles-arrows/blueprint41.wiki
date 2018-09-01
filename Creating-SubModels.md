## Creating Sub-Models

Sub-models is used to display selected entities and design your domain-specific database model. 

Now, let's take a look on how to create a sub-model.

1. Click the **Model** dropdown and select **New**.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/42-GraphModeller.png)

2. On **Add Submodel** dialog, set the sub-model **Name** as **"SocialMedia"** and check the **Is Draft** to specify that this is a draft sub-model and not yet finished.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/43-GraphModeller.png)

_Note: The **Chapter** field is used for sorting models. The **Is Laboratory** checkbox is used to specify that the sub-model is only used for the playground or experiment and not an actual database model._

3. You can specify the description/explanation of your sub-model and can use text formatting.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/44-GraphModeller.png)

4. Select entities that you want to include on the **"SocialMedia"** sub-model. From the list-box on the left, select the **"Facebook"**, **"Instagram"**, **"SocialMedia"** and **"Twitter"** entities and press **>** button.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/45-GraphModeller.png)

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/46-GraphModeller.png)

5. Click **OK** button to accept the sub-model details.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/47-GraphModeller.png)

Oops! Looks like the model board is on a mess.

6. Right-click on the model board and select **Redo Layout** to re-arrange the entities.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/48-GraphModeller.png)

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/49-GraphModeller.png)

Voila! The entities are now arranged. Next, let's try to add existing entities in this model.

7. Right-click on the model board and select **Edit Submodel**. Select the **"Person"** entity from the list on the right side and press **>** button to include it in the **Social Media** sub-model. Press the **Redo Layout** again to re-arrange the entities. 

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/50-GraphModeller.png)

You have added the **"Person"** entity on the **"Social Media"** sub-model.

Now, as you've looked at the sub-model, you've realized that **"Person"** entity does not fit on the **"Social Media"** entity.

8. To remove the **"Person"** entity, right-click on the model board and select **Remove from Diagram**.

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/51-GraphModeller.png)

_**Warning: Remove from Storage** will remove the entity from storage, it means that it will be removed from the **"Main Model"**_ and all sub-models that the entity exists.

_**Remove from Diagram** will remove the entity from the sub-model only._

![New Sub-Model](https://raw.githubusercontent.com/circles-arrows/blueprint41/master/Documentation/Graph%20Modeller/52-GraphModeller.png)

Congratulations! You have successfully created the **Social Media** sub-model. 

Next, we'll gonna see how the code generation works.

### Next : [Code Generation](https://github.com/circles-arrows/blueprint41/wiki/Code-Generation)
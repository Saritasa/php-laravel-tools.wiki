* No need to remember which attributes model or DTO contains. Just type **ModelClass::** and IDE will show you which attributes supported
> ![Available DTO attributes](img/dto-constants.png)

***

* Avoid typos in string attributes names, IDE will show you that there is no such attribute in class
> ![Wrong attribute IDE notice](img/wrong-attribute-ide-notice.png)

***

* Need to rename attribute or find usages? IDE can find all places where this constant is used
> For example, if you have **id** attribute in each model but you want to find usages only  **id** attribute of **User** model. Without constants you should perform search in entire project for *'id'* string and analyze, whether this search result belongs to **User** model or not.
>
> With constants you can search just *'User::ID'* string or right click on constant and ask your IDE to find usages
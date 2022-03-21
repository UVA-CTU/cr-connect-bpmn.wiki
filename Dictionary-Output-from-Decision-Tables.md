Decision tables can output multiple values, if you have multiple columns. 

Normally, this results in unique, independant variable names for each column. However, you can output a dictionary, with columns as keys in the dictionary. 

For instance, instead of a decision table that ouput `name='Mona'` and `breed='Aussie'`, you could output a dictionary `{'name': 'Mona', 'breed': 'Aussie'}`

## Decision Table

In the first column, the Output Name is set to dog.name

![Decision Table First Column](https://user-images.githubusercontent.com/1569935/111663386-21407680-87e7-11eb-92d8-a0e7568852a0.png)

In the second column, the Output Name is set to dog.breed

![Decision Table Second Column](https://user-images.githubusercontent.com/1569935/111663625-62d12180-87e7-11eb-9446-de7fbe4c4657.png)

Notice that the Decision Id is set to Decision_Dog.

## Workflow Model

In the Business Rule Task, set the Decision Ref to the Decision Id in the decision table. In this case, it is Decision_Dog

![Business Rule Task](https://user-images.githubusercontent.com/1569935/111663840-914efc80-87e7-11eb-8bba-5c1d29ca9217.png)

You can now access the output as a Python dictionary, using the dot notation we provide.

This example outputs the data in Element Documentation. You could also access it in a Script Task.

![Using the output](https://user-images.githubusercontent.com/1569935/111663861-96ac4700-87e7-11eb-8b26-438816d5bca7.png)

## Using Decision Tables to describe Workflow and Category Status

You can use DMN tables to hide workflows and categories, as well as set additional properties on workflows.

To do this, you need a DMN table alongside the top level workflow. I will use a category for this example. 

First, the ID of the table needs to match the ID of the category. Here, the category ID is 'irb_submission'.

![Setting the DMN ID](https://user-images.githubusercontent.com/59836375/159275125-738ae21e-6c13-496f-b750-ec1a3949555e.png)

Next, the DMN table should be populated with conditions that describe state. This is a simple example where a category is always hidden- the expression is `if 1==1` and the only output tested is `True`. Set the expression and conditions in the first column. 

Double-click on the second column (`category is...` box) and set the correct status output. In this case, it would be `irb_submission.status`. Generally, to set the status, it would be `workflow_id.status` or `category_id.status`.

You can optionally set a message to display as well. Add a third column and set the message with `worklow_id.status` or `category_id.status`. This is especially helpful for giving users a tip about workflows in disabled or required states. 

For workflows, the possible states are `hidden`, `disabled`, `required`, and `optional`.

For categories, the possible state is just `hidden`.

![Example DMN table](https://user-images.githubusercontent.com/59836375/159275478-b041cef4-3c4d-439d-9322-e0a80f8c40d6.png)

Finally, the DMN table should be added to the top level workflow. The implementation is set to DMN, and the decision ref is the same as the DMN ID (and category ID). 

![Adding to TLW](https://user-images.githubusercontent.com/59836375/159276618-69d53a17-adda-4d75-a6e8-008234dec158.png)


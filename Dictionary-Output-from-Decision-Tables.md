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
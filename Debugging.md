### Fix a Typo error
A typo error has been fixed; an extra "d" has been removed from the function name **addItem()** (controller.js line 95)

### Generate a unique ID
There was a risk of creating duplicate Id in the previous way of generating the ID, therefore, for having a unique ID we can simply get the current date and time and assign it to each item. (store.js line 92)

### Optimizing the code
* Changing the if statement into a ternary (model.js lines 105 to 109)
* Removing unnecessary logging statement (controller.js lines 165 to 169)

`for (i = 0 ; i < 10; i++)`

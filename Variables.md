Important thing to note: IS is dynamically typed.

***

In order to define a variable in IS, just use a unique identifier that is not used yet. For example: `myVar;`

Or you can define and initialize the variable with a value like this: `myVar = 12;`

You can use your variables in the code by referencing their name. Like this `Write(myVar);`

By default all variables are defined as local. In order to define a global variable, use the `global` keyword during the variable declaration.
```
global Points = 100;
```

Now, the variable Points is global and can be accessed in every function.

If you wish to define a constant, use the `const` keyword
In IterkoczeScript, Lists work similar to C#'s Lists.

see the [example](https://github.com/Iterkocze-Company/IterkoczeScript/blob/main/Examples/list.is)

To create a List, use the `new List` keyword followed by unique identifier. Like this `new List L1;`


***


### Add

To push a value to a List, reference your List with the unique identifier followed by `.Add({value})`. Like this `L1.Add(12);`

### Remove

To remove a value from a List, reference your List with the unique identifier followed by `.Remove({value})`. Like this `L1.Remove(12);`

### IndexOf

To get a index of the value from a List, reference your List with the unique identifier followed by `.IndexOf({value})`. Like this `L1.IndexOf(12);`. Returns the index of the element, if the element wasn't found returns -1.


***


To get a value from your List, reference your List with the unique identifier followed by a index. Like this `L1[0];`
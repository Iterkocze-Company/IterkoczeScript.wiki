### Reading a Json file

First, create a Json data variable using the `Json()` function
```
json1 = Json("test.json");
```

Next, read your desired value by it's key
```
Write("Value of key1: " + JsonRead(json1, "key"));
```

See the full [example](https://github.com/Iterkocze-Company/IterkoczeScript/blob/main/Examples/json.is)
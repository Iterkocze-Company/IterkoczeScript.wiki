Example for loop in ITerkoczeScript.

```
for (i = 0; i <= 10; 2) {
    Write(i);
}
```

This loop will print out 
```
0
2
4
6
8
10
```

In order to stop the for loop before it's condition is met. Use `crack`.

```
for (i = 0; i <= 10; 2) {
    Write(i);
    crack;
}
```

this loop will print `0` and stop.
The all notorious hello world example:
```
"Hello World!"
=>
[Hello World!]
```

Outputting "Hello World!" twice:
```
"Hello World!" "Hello World!"
=>
[Hello World!, Hello World!]
```

Outputting "Hello World!" twice using a pipeline:
```
"Hello World!" >> @ @
=>
[Hello World!, Hello World!]
```

Outputting the integers "1", "2", and "3":
```
1 2 3
=>
[1, 2, 3]
```
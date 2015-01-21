The all notorious hello world example:
```
"Hello World!"
=>
Accepted, [Hello World!]
```

Outputting "Hello World!" twice:
```
"Hello World!" "Hello World!"
=>
Accepted, [Hello World!, Hello World!]
```

Outputting "Hello World!" twice using a pipeline:
```
"Hello World!" >> @ @
=>
Accepted, [Hello World!, Hello World!]
```

Outputting the integers "1", "2", and "3":
```
1 2 3
=>
Accepted, [1, 2, 3]
```

Provoking failure by trying to consume more than included in input using a pipeline:
```
"Hello World!" >> _ _
=>
Rejected, []
```

Consuming a specific symbol from input using a pipeline:
```
"A" >> ~"A" "IGotA"
=>
Accepted, ["IGotA"]
```

Provoking failure by trying to consume a specific symbol from input using a pipeline:
```
"B" >> ~"A" "IGotA"
=>
Rejected, []
```

Handling failure of consuming a specific symbol from input using a decision:
```
"B" >> ~"A" "IGotA" | "IDidntGetA"
=>
Accepted, [IDidntGetA]
```
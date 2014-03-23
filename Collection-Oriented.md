**Collection-oriented**

Though not as pure as [APL](http://en.wikipedia.org/wiki/APL_programming_language), Giki provides simpler measures for collection-oriented programming, than what is arguably typically seen in mainstream programming languages.

A program in Giki is basically an implicit link between an input and an output, each seen as a collection to consume and produce, respectively. All operations in Giki logically affect either one or both of these collections. Here are a couple of examples of operators:
* ```@``` peeks the current symbol in the input and outputs this symbol to the output.
* ```^``` peeks and consumes the current symbol in the input and outputs this symbol to the output.
* ```_``` consumes the current symbol in the input.
* ```1``` outputs the integer "1" to the output.

A potentially peculiar of Giki is that zero or more symbols are produced into an output. Thus, the output of the following snippet may contradict most common intuitions; the three integers "1", "2", and "3" are outputted:
```
1 2 3
```

Having the same input and output during the whole execution of a program is probably limiting domain usage potential. 
Therefore, the input and output may be changed during execution. This can be achieved via pipe lines. Consider for instance the following snippet, where the integer "1" is duplicated to the surrounding output:
```
1 >> @ @
```

It is also possible to change input and output using first-class values in Giki. For example, the following snippet duplicates and outputs each character of the file at "sourceFilePath" to the file at "targetFilePath":
```
file "sourceFilePath" :>> (@ @)* >>: file "targetFilePath"
```
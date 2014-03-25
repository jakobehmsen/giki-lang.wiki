Meta programming in Giki in oriented towards [module usage compilation](https://github.com/jakobehmsen/giki-lang/wiki/Module%20Usage%20Compilation) using one or more of the following meta programming features:
* Code interpolation
* Modifier indication

If a module has no usage of meta programming features in its definition, then it is merely inlined as is at all of its usage spots.

For instance, the definition:
```
def amodule (
    <some code>
)
```

When used as in the following snippet:
```
amodule
```
The compiled version of that snippet becomes:
```
<some code>
```

In such a situation, most programmers would probably expect a call to "amodule" during runtime instead of inlining. To achieve such a behavior, it is necessary to transform the usage of "amodule" into an AST representing a call to "amodule".

Using code interpolation the usage of "amodule" would look something like the following:
```
${type: "call" target: {type: "placeholder", identifier: "amodule"}}
```
The above will generate an AST which represents a call to "amodule". Clearly, this is a cumbersome way to express a call and it is apt for code duplication, because calling a module is likely quite frequently required. A, most likely, better solution is illustrated below:
```
def callable (
    {
        type: "call",
        target: @
    }
)
```
Here, a module is defined, which wraps "@" as a target into a call AST. With this definition, it is possible to add "callable" as a modifier to the definition of "amodule" as follows:
```
def callable amodule (
    <some code>
)
```
When "amodule"  is used as in the following snippet:
```
amodule
```
The compiled version of that snippet now becomes something like:
```
${type: "call" target: {type: "placeholder", identifier: "amodule"}}
```
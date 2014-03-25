Meta programming in Giki in oriented towards module compilation using one or more of the following approaches:
* Access the implicit meta context
* Access formal meta arguments
* Indicate modifiers

If a module has no meta programming applications in its definition, then it is merely inlined as is at all of its usage spots.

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

In such a situation, most programmers would probably expect a call to "amodule" during runtime instead of inlining. To achieve such a construct, it is necessary to transform the usage of "amodule" into an AST representing a call to "amodule". Two solutions are available for this: code interpolation or modifier indication.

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
def _callable_ amodule (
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
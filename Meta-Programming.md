Meta programming in Giki in oriented towards module compilation using one or more of the following approaches:
* Access the implicit meta context
* Access formal meta arguments
* Indicate modifiers

If a module has no meta programming applications in its definition, then it is merely inlined as is at all of its usage spots.

For instance, the definition:
```
def amodule(
    <some code>
)
```

When used as in the following snippet:
```
<initial code>
amodule
<final code>
```
The compiled version of that snippet becomes:
```
<initial code>
<some code>
<final code>
```

This is probably contrary to most programmers intuitions, which probably would expect a call to "amodule".


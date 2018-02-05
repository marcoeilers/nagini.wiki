## Contract declarations

### Preconditions
```
Requires(a)
```

Written at the beginning of a function, this denotes that the assertion ``a`` is the precondition of the current function. Multiple declarations of preconditions will be treated cumulatively, i.e.,
```
Requires(a1)
Requires(a2)
```
is equivalent to writing 
```
Requires(a1 and a2)
```

### Postconditions
Regular postconditions are written like preconditions, but using the ``Ensures`` function
```
Ensures(a)
```
at the beginning of a function, **after** the precondition. Alternatively, the postcondition can be declared at the end of a function.

Exceptional postconditions can be declared after the ordinary ones using the ``Exsures`` function:
```
Exsures(MyException, a1)
Exsures(MyException, a2)
Exsures(OtherException, a3)
```
means that the current function is allowed to raise exceptions of type ``MyException`` or ``OtherException`` to its caller (but no others), and that in the former case, the assertion ``a1 and a2`` holds, and in the latter case ``a3``.

### Loop invariants
Similar to pre- and postconditions, loop invariants can be declared at the start of a while or for loop using the ``Invariant`` function:
```
Invariant(a)
```

## Functions and predicates

### Functions
```
@Pure
def func1(x: MyClass, y: MyClass) -> int:
    Requires(a1)
    Ensures(a2)
    return e

@Pure
def func2(x: MyClass, y: MyClass) -> int:
    Requires(a1)
    Ensures(a2)
    if e1:
        return e2
    return e3 
```



### Predicates

```
@Predicate
def pred(x: MyClass, i: int) -> bool:
    return a
```

## Assertions
```
Acc(o.f), Acc(o.f, 1/2)
```

```
Acc(pred(x, y, z)), pred(x, y, z), Acc(pred(x, y, z), 1/3)
```

```
Acc(list_pred(l)), list_pred(l), Acc(list_pred(l), 1/4)
```

```
Acc(g), Acc(g, 1/2)
```
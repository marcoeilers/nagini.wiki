Nagini defines its own specification language in the form of a contract library. The library can be imported as follows:
```
from nagini_contracts.contracts import *
```

Calls to the functions in this library will have no effect at runtime and can be removed automatically, but will be interpreted as specifications by the Nagini verifier as specified below.

# General contracts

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

## Assertions

Assertions can be either side-effect free expressions of type ``bool``, including calls to pure functions (see below), or calls to special contract functions. 

### Permission assertions
In general, the assertion ``Acc(e1, e2)`` expresses an access permission amount ``e2`` to the location ``e1``. If ``e2`` is left out, this denotes a full permission.

**Permissions to fields: ** The following two assertions express a full and a half permission to field ``f`` of object ``o``, respectively:
```
Acc(o.f), Acc(o.f, 1/2)
```

**Permissions to predicates:** Similar to fields, one can express permissions to predicates (explained below). Optionally, the ``Acc`` can be left out in this case to denote a full permission. The following assetions denote a full, full and third permission to a predicate ``pred(x, y, z)``:
```
Acc(pred(x, y, z)), pred(x, y, z), Acc(pred(x, y, z), 1/3)
```

**Permissions to built-in predicates:** Similarly to ordinary predicates, Nagini provides special built-in predicates ``list_pred``, ``dict_pred`` and ``set_pred`` that denote permissions to the contents of a list, dict or set, respectively. They can be expressed like permissions to ordinary predicates:
```
Acc(list_pred(l)), list_pred(l), Acc(list_pred(l), 1/4)
```
Unlike ordinary predicates, these do not have to be folded or unfolded to be used.

**Permissions to mutable global variables:** ``Acc`` can also be used to specify permissions to global variables which are assigned to in more than one location (i.e., are not constants):
```
Acc(g), Acc(g, 1/2)
```

### Permissions for field creation

While permission expressions with ``Acc`` express that a permission to a currently existing field is held, two different kinds of assertions refer to fields that may not exist:

```
MayCreate(o, 'f')
```
Represents the permission to create a currently not existing field named 'f' on object ``o``. This permission cannot be used for reading the field (as it does not exist). Assigning to ``o.f`` will consume this permission and create a permission ``Acc(o.f`` instead. 

Class constructors (i.e., ``__init__`` methods) implicitly get ``MayCreate`` permissions for all fields assigned to within the class.

```
MaySet(o, 'f')
```
Can be thought of as ``Acc(o.f) or MayCreate(o, 'f')`` (which cannot be expressed directly, since permissions must not be used in disjunctions). Allows assigning to the specified field, after which it will definitely exist. Functions that require this permission in their precondition can be called by callers that have either a normal permission or a permission to create the specified field.

### Other assertion functions

``Implies(e1, a2)`` denotes that assertion ``a2`` holds if boolean expression ``e1`` is true.

``Forall(iterable, lambda x: a)`` denotes that assertion ``e`` is true for every element ``x`` in the iterable ``e``. In particular, ``a`` can contain permission assertions, meaning that those permissions are held for every element in the iterable. 

An advanced version ``Forall(iterable, lambda x: (a, list_of_triggers))`` allows to specify when the forall quantifier should be instantiated by the underlying SMT solver. ``list_of_triggers`` is a list of lists of trigger expressions; as an example, with ``[[l[x]], [f(x), g(x)]]`` the quantifier will be instantiated if the SMT solver either sees the pattern ``l[x]`` or both ``f(x)`` and ``g(x)``.

### Contract expressions

The following functions represent expressions that can be used within assertions:

``Result()`` can be used in postconditions to represent the result returned by a function. Must not be used anywhere else, nor in postconditions of functions of type ``None``.

``Old(e)`` can be used in postconditions and invariants and represents the value of expression ``e`` evaluated in the pre-state (i.e., at the beginning of the function). 

``Previous(x)`` can be used in invariants of for loops and represents a list containing the elements that were already iterated over in previous iterations. The argument has to be the target of the for loop. Example:

```
res = []
for e in l:
    Invariant(list_pred(res))
    Invariant(len(res) == len(Previous(e)))
    res.append(e)
```

``ToSeq(e)`` can be used to convert one of the built-in containers to a pure Sequence (see below).

``Unfolding(a, e)``, where ``a`` must refer to a predicate (e.g. ``Acc(pred(x), 1/2)`` or ``pred(x)``), evaluates the expression ``e`` in a context where the predicate ``a`` refers to is temporarily unfolded.

## Pure functions and predicates

By using specific decorators, normal functions can be declared to be either _pure_ (side-effect free) functions, which can be used in contracts, or _predicates_, which can be used to abstract over assertions.

### Pure functions
A function can be declared to be pure by using the ``@Pure`` decorator. Pure functions must not have side-effects, meaning that they can call other pure functions but not impure ones, use recursion but not loops, and cannot allocate new heap objects. 
```
@Pure
def func1(x: MyClass, y: MyClass) -> int:
    Requires(a1)
    return e

@Pure
def func2(x: MyClass, y: MyClass) -> int:
    Requires(a1)
    Ensures(a2)
    if e1:
        return e2
    return e3 
```
The body of a pure function has to be expressible as a single expression. It can either be a single return statement, or a simple block containing only variable assignments, return statements, and conditionals.

Pure functions can have preconditions including access permissions if they depend on the heap but usually do not need postconditions: Unlike impure functions, pure functions are not treated modularly; code calling pure functions can see their definitions. Additionally, pure functions cannot consume permissions, and therefore their postconditions do not have to (and must not) state which permissions they give back to their callers.

### Predicates

Predicates abstract over assertions. A function can be declared to be a predicate definition by using the ``@Predicate`` decorator; its type must be ``bool``. The body of a predicate has to be a single return statement returning the contents of the predicate.

```
@Predicate
def pred(x: MyClass, i: int) -> bool:
    return a
```

Predicates can be passed around in pre- and postconditions like permissions to fields. A function can have a fractional permission to a predicate. Predicates can be exchanged for their bodies using ``Fold`` and ``Unfold`` statements:

```
@Predicate
def pred(x: MyClass, i: int) -> bool:
    return Acc(x.f) and x.f == i

x = MyClass()
x.f = 3
Fold(pred(x, 3))  # Give away permission to x.f, get predicate pred(x, 3)
Unfold(pred(x, 3))  # Give away predicate pred(x, x), get permission to x.f and knowledge that x.f == 3
x.f += 1
Fold(Acc(pred(x, 4), 1/2))   # Give away half permission to x.f, get predicate pred(x,4)
Unfold(Acc(pred(x, 4), 1/2))  # Get back half permission to x.f
```

When declared within classes, predicates are interpreted as **predicate families**, meaning that a predicate that overrides a predicate from a superclass is interpreted as the conjunction of the contents of the superclass predicate and its own explicitly declared contents.

## Datatypes

Nagini's contract library defines the types ``Sequence`` and ``PSet`` that represent pure (stateless) sequences and sets, respectively. They can be created with constructor calls ``Sequence(e1, e2, e3)`` and ``PSet(e1, e2, e3)`` to create a sequence or set containing the elements ``e1``, ``e2`` and ``e3``. 

Sequences offer the operations 
* ``__add__`` - sequence concatenation
* ``__getitem__``  - index lookup
* ``__len__`` - sequence length
* ``__contains__`` - membership test
* ``take``  - returns a sequence containing the first ``n`` elements of the current sequence
* ``drop``  - returns a sequence containing all but the first ``n`` elements

PSet offers
* ``+`` - union
* ``-`` - setminus
* ``__contains__`` - membership test
* ``__len__`` - cardinality

# Finite blocking contracts

TODO

# Input/Output contracts

TODO
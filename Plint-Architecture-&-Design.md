# Plint Architecture & Design

## Constraints

* The specific dialect of Python supported is Python 3.4.x.
  Support for Python 2.7 may be considered for the future.

* The type checker will be implemented in a statically typed language
  that supports pattern matching, has exhaustive match checks, and has
  good support for writing imperative code (when it is necessary).
    - This is for the sanity of the linter author (i.e. me).
    - Haskell is ruled out because it is too hard to write imperative
      code and is completely unapproachable by future contributors.
    - Standard ML is a potential choice however...
    - OCaml appears to have better support for writing large programs,
      with its module system and other facilities.
    - Therefore I will be using OCaml.

## Interface

For input, the linter will be given a Python source file, similar to the regular `python` executable. It will also read the $PYTHONPATH and other environment variables to reconstruct the module include path.

For output, there are many possible options:

* The most straightforward output type is a series of messages that identify issues with the provided program. Each message will provide detailed information about what the problem is, why it is a problem, and will indicate specific source code locations that the message relates to.

* Another option is an annotated source code listing for all modules reachable from the input program. This could be in the form of a generated HTML file that is automatically opened in the user's default web browser. This is a more preferred output format for users that want very detailed information about the analyzed portions of the program, such as linter developers.


## Type Checking Approach

### Type checking is interprocedural and flow-based

All possible program paths starting from the main module will be simulated, gathering type information during the simulated execution. Cycles in the program graph, such as from loops and recursive function invocations, may need to be executed multiple times (to discover a fixed point) if additional type information about the beginning of the cycle is discovered during the execution of the cycle.

Variables may contain different types of values at different points in the program.

In summary, using academic terminology, this is an interprocedural flow-based type checker.

Since only potentially reachable code is typed, provably unreachable code is not typed at all.

Since types are tracked based the specific usage pattern within a specific program, the types given to variables will reflect the most general actual type used in the specific program (i.e. a "principal type") but not the most general type that could possibly be used in all possible possible programs (i.e. a "principal typing"). For example the type of variable `x` in the following program will be given the type `int` because it only ever holds values of type `int` in this specific program. In general, by contrast, `x` could hold a value of any type that supports the __add__(int) operator, such as int, float, or an object with an appropriate __add__() implementation.

```
    def add_one(x):
        return x + 1
    
    if __name__ == '__main__':
        print(add_one(5))
```


### Types do not track the internal structure of values

To avoid the possibility that the type checker goes into an infinite loop when attempting to compute a fixed point for a cyclic program fragment, the types computed by the type checker do not track information about the internal structure of values. As a specific notable consequence of this decision, the element type of homogeneous collections are NOT tracked. There is no `list[str]` or `dict[str, int]`; there is only `list` and `dict`.

By not tracking the internal structure of values, we also avoid the problem of keeping the information about the internal structure up-to-date in the simultaneous presence of value mutations & value aliasing. Handling mutations & aliasing *is* possible in a type system but is considerably more difficult, requiring the introduction of reference uniqueness tracking, local alias tracking, reference borrowing, and selective internal structure erasure.

Unfortunately by disallowing the tracking of internal structure, we lose:

* the ability to use record types to track the types of literal-keyed dictionaries, which are particularly useful in Python for creating lightweight dictionary-based objects;

* the ability to deduce the types of objects that are pulled out of collections, which prevents (1) detecting whether invoked methods are correctly spelled and (2) tracing into the method from that context;

* the ability to deduce the types of function-references that are pulled out of collections, which prevents tracing into the function from that context.


### Union types exist

Union types are supported, to preserve detailed information when the program graph separates into multiple paths, assigns different types of values to the same variable along each path, and rejoins again to a single path later. The type of the variable after the join point is computed to be a union of the types from each of the preceding paths.


### Types for function, module, class, and lambda references preserve identity

When tracking function-like references, the identity of the actual referenced function is preserved in the type. This allows the type checker to be able to determine the *identities* of all blocks of code that could occur as the result of an invocation expression.

In the special case of calls on callable objects, an invocation expression will identify the __call__() method on the associated class as the identity of the invoked code.

### Module and class structure is mutable during initialization but assumed frozen afterwards

The structure of classes and modules, namely the set of attributes and their types, is reconstructed by the type checker.

While initializing a class (in the __init__() method) or defining a module at the top-level, the set of final attributes is not yet known. During object initialization, any reference to the element being defined (i.e. `self`) will be given a partial object type that will be extended until the initializer completes. After an object is initialized and returned by the initializer, it takes on a regular full object type.

Attempts to add or remove attributes from an individual object (with a full object type) via setattr() (with a provably new attribute name) or delattr() (with any name) will be flagged as errors on the basis that per-object customization is not supported because it is too difficult to track.

Similarly, attribute creation on modules (ex: `sys.boom = 1`) and attribute deletion on modules (ex: `del sys.boom`) is not supported, for the same reason.


### Imports are treated as a kind of invocation

Import statements are treated as a potential invocation of the top-level code that resides within a module.

An implicit import of the __builtins__ module is assumed to be at the top of every other module.


### Native functions (and types) must be given explicit type annotations

Since it is not possible for a Python type checker to trace into native C code, it is required that explicit parameter and return-type annotations be provided for native functions and types.

This will impose no burden on pure Python modules which contain no native functions. Such modules comprise the vast majority of all Python programs. Only some third-party libraries like NumPy will require additional annotation work.

Of course the builtin functions and types provided by Python will need type annotations to be provided. Since the builtin types are used everywhere, this annotation burden logically should fall on the type checker implementor (i.e. me).


### Miscellaneous

* Exceptions are assumed to potentially occur at any time or place, meaning that an except-block takes every statement within its associated try-block as a predecessor. Similarly a finally-block takes every statement within its associated try-block or except-blocks as a predecessor. (However the else-block of a try-statement takes only the last statement of the associated try-block as its predecessor.)

* Generators (i.e. yield, yield from, async, await) are not supported for the time being.

* Most metaprogramming features (i.e. metaclasses, __new__, setattr(), getattr(), delattr(), decorators, starred and double-starred function invocations, eval(), exec(), __import__()) and reflective features (i.e. hasattr(), isinstance(), issubclass(), locals(), globals(), dir()) are either ignored or not supported for the time being.

* Other infrequently used constructs (nonlocal, Ellipsis, del) are not supported.

* `int` and `float` are tracked as separate types for the time being. It may be reasonable to combine both into a single `number` type in the future, if there's no benefit to keeping these distinct.


## Error Messages

To provide the most understandable error messages in context, messages will generally not just include the *location* where an invalid operation was performed on a value but will also include a full *stacktrace* showing how the location was reached, and with what kinds of values as function parameters. This allows messages of the form "when this possible path of program execution occurs, a runtime exception FooError will occur here because bar".

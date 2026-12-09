## What it does

Detects explicit calls to functions, methods, or constructors that have no type annotations.

## Why is this bad?

Calling an unannotated function can introduce `Unknown` types and bypass type checking of
arguments and return values. Enabling this rule helps enforce stricter type safety across
function boundaries, similar to mypy's `disallow_untyped_calls` (`no-untyped-call`) option.

Unlike mypy, this rule flags untyped calls uniformly regardless of whether the caller is
annotated. It checks explicit call expressions only. Implicit dunder calls and implicit
decorator application are not checked. A decorator factory call such as `@decorator()` is an
explicit call and is checked. Calls to values explicitly annotated as `Any` are allowed.

A callable is untyped only when it is a function definition or an unannotated lambda with no
parameter or return annotations. One annotated parameter or an annotated return type is enough
for the callee to count as typed. The check covers:

- functions and unannotated lambdas, including a lambda assigned as a method
- methods defined with `def`, including `@staticmethod` and `@classmethod`
- constructors whose `__init__` or `__new__` is an unannotated `def` on the defining class
- instances whose `__call__` is an unannotated `def`

Calls through a protocol, and `__call__` values that are not function definitions (for example a
lambda assigned as a class attribute), are not reported.

## Examples

```py
def untyped(x):
    return x


# error: [untyped-call]
untyped(1)
```

Add type annotations to the callee's parameters or return type to resolve the diagnostic:

```py
def typed(x: int) -> int:
    return x


typed(1)
```

## Default level

This rule is disabled by default. It is intended for users who want stricter type-checking
guarantees similar to mypy's `disallow_untyped_calls`.

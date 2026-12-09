## What it does

Detects explicit calls to functions, methods, or constructors that have no type annotations.

## Why is this bad?

Calling an unannotated function can introduce `Unknown` types and bypass type checking of
arguments and return values. Enabling this rule helps enforce stricter type safety across
function boundaries, similar to mypy's `disallow_untyped_calls` (`no-untyped-call`) option.

Unlike mypy, this rule flags untyped calls uniformly regardless of whether the caller is
annotated, and only checks explicit call expressions (not implicit dunder calls or decorators).
Calls to values explicitly annotated as `Any` are allowed. Untyped lambdas (and other
function-like callables without parameter annotations) are also flagged.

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

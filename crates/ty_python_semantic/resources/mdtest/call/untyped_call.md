# Untyped calls (`untyped-call`)

## Ignored when disabled

When `untyped-call` is set to `"ignore"`, calling an untyped function does not emit a diagnostic.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "ignore"
```

```py
def untyped(x):
    return x

untyped(1)
```

## Untyped functions and caller contexts

Untyped calls are flagged in module scope, typed functions, and untyped functions alike.
Calls to `Any` or functions explicitly annotated with `Any` are allowed.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
from typing import Any

def untyped_with_arg(x):
    return x

def untyped_no_args():
    return 1

def typed_param(x: int):
    return x

def partially_annotated(x: int, y):
    return y

def typed_return_annotated() -> int:
    return 1

def typed_any(x: Any) -> Any:
    return x

# snapshot: untyped-call
untyped_with_arg(1)
untyped_no_args()  # error: [untyped-call] "Call to untyped function `untyped_no_args`"
typed_param(1)
partially_annotated(1, 2)  # ok: any annotation makes the callee typed
typed_return_annotated()
typed_any(1)

def call_from_typed(dynamic: Any) -> None:
    untyped_with_arg(1)  # error: [untyped-call] "Call to untyped function `untyped_with_arg`"
    dynamic(1)

def call_from_untyped():
    untyped_with_arg(1)  # error: [untyped-call] "Call to untyped function `untyped_with_arg`"
```

```snapshot
error[untyped-call]: Call to untyped function `untyped_with_arg`
  --> src/mdtest_snippet.py:22:1
   |
22 | untyped_with_arg(1)
   | ^^^^^^^^^^^^^^^^^^^
   |
  ::: src/mdtest_snippet.py:3:5
   |
 3 | def untyped_with_arg(x):
   |     ---------------- `untyped_with_arg` defined here without type annotations
```

## Untyped methods, constructors, and callable instances

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
class UntypedInit:
    def __init__(self, x):
        self.x = x

    def untyped_method(self, y):
        return y

    def typed_method(self, y: int) -> int:
        return y

    @staticmethod
    def untyped_static(x):
        return x

    @staticmethod
    def typed_static(x: int) -> int:
        return x

    @classmethod
    def untyped_classmethod(cls, x):
        return x

    @classmethod
    def typed_classmethod(cls, x: int) -> int:
        return x

class TypedInit:
    def __init__(self, x: int) -> None:
        self.x = x

class NoInit:
    pass

class UntypedCallable:
    def __call__(self, x):
        return x

class TypedCallable:
    def __call__(self, x: int) -> int:
        return x

u = UntypedInit(1)  # error: [untyped-call] "Call to untyped constructor `UntypedInit.__init__`"
u.untyped_method(2)  # error: [untyped-call] "Call to untyped method `UntypedInit.untyped_method`"
u.typed_method(2)
UntypedInit.untyped_static(1)  # error: [untyped-call] "Call to untyped function `untyped_static`"
UntypedInit.typed_static(1)
UntypedInit.untyped_classmethod(1)  # error: [untyped-call] "Call to untyped method `UntypedInit.untyped_classmethod`"
UntypedInit.typed_classmethod(1)

def instantiate_subclass(cls: type[UntypedInit]) -> UntypedInit:
    return cls(1)  # error: [untyped-call] "Call to untyped constructor `UntypedInit.__init__`"

t = TypedInit(1)
n = NoInit()

class Base:
    def __init__(self, x):
        self.x = x

class Child(Base):
    pass

Child(1)  # error: [untyped-call] "Call to untyped constructor `Base.__init__`"

class BaseCall:
    def __call__(self, x):
        return x

class ChildCall(BaseCall):
    pass

ChildCall()(1)  # error: [untyped-call] "Call to untyped method `BaseCall.__call__`"

uc = UntypedCallable()
uc(1)  # error: [untyped-call] "Call to untyped method `UntypedCallable.__call__`"

class BaseMethod:
    def untyped_method(self, x):
        return x

class ChildMethod(BaseMethod):
    pass

ChildMethod().untyped_method(1)  # error: [untyped-call] "Call to untyped method `BaseMethod.untyped_method`"

tc = TypedCallable()
tc(1)
```

## Constructor `__init__` vs `__new__`

When a class defines its own `__init__`, that method alone decides whether construction is typed,
even if `__new__` is untyped. `__new__` is consulted only when `__init__` is the inherited
`object.__init__`.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
class WeirdNew:
    def __new__(cls, x):
        return object.__new__(cls)

    def __init__(self, x: int) -> None:
        self.x = x

class OnlyNew:
    def __new__(cls, x):
        return object.__new__(cls)

class TypedNewUntypedInit:
    def __new__(cls, x: int):
        return object.__new__(cls)

    def __init__(self, x):
        self.x = x

class BothTyped:
    def __new__(cls, x: int):
        return object.__new__(cls)

    def __init__(self, x: int) -> None:
        self.x = x

WeirdNew(1)
OnlyNew(1)  # error: [untyped-call] "Call to untyped constructor `OnlyNew.__new__`"
TypedNewUntypedInit(1)  # error: [untyped-call] "Call to untyped constructor `TypedNewUntypedInit.__init__`"
BothTyped(1)
```

## Overloads and unions

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
from typing import overload

@overload
def overloaded(x: int) -> int: ...
@overload
def overloaded(x: str) -> str: ...
def overloaded(x):
    return x

overloaded(1)

def untyped(x):
    return x

def typed(x: int) -> int:
    return x

def call_union(flag: bool) -> None:
    fn = untyped if flag else typed
    fn(1)  # error: [untyped-call] "Call to untyped function `untyped`"
```

## Lambdas and function-like callables

Unannotated lambdas are flagged. Contextual typing from a `Callable` annotation makes the
lambda typed. Explicit `Callable[..., ...]` parameters are not treated as untyped callees.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
from collections.abc import Callable
from typing import Any

def call_untyped_lambda() -> None:
    fn = lambda x: x
    fn(1)  # error: [untyped-call] "Call to untyped function"
    (lambda y: y)(1)  # error: [untyped-call] "Call to untyped function"

def call_typed_lambda() -> None:
    fn: Callable[[int], int] = lambda x: x
    fn(1)

def call_zero_arg_typed_lambda() -> None:
    fn: Callable[[], int] = lambda: 1
    fn()

def call_zero_arg_untyped_lambda() -> None:
    fn = lambda: 1
    fn()  # error: [untyped-call] "Call to untyped function"

def call_callable_parameter(fn: Callable[..., Any]) -> None:
    fn(1)

class LambdaMethod:
    meth = lambda self, x: x

LambdaMethod().meth(1)  # error: [untyped-call] "Call to untyped function"

class TypedLambdaMethod:
    meth: Callable[[object, int], int] = lambda self, x: x

TypedLambdaMethod().meth(object(), 1)

def ret_only(self, x) -> int:
    return x

class ReturnOnlyMethod:
    meth = ret_only

ReturnOnlyMethod().meth(1)
```

## Decorators

Applying a bare decorator does not check that decorator. The call in `@decorator()` is an
explicit call, so an untyped factory is reported. The dynamic decorator-return rule is ignored
here because an untyped factory's return type is `Unknown`.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
dynamic-function-decorator-return = "ignore"
```

```py
def untyped(fn):
    return fn

def factory():
    return untyped

@untyped
def decorated(x):
    return x

@factory()  # error: [untyped-call] "Call to untyped function `factory`"
def decorated_by_factory(x):
    return x
```

## Out of scope

Protocol callables and `__call__` values that are not function definitions are not checked.
An instance method defined with `def __call__` is still reported.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
from typing import Protocol

class CallableProto(Protocol):
    def __call__(self, x):
        return x

def call_protocol(p: CallableProto) -> None:
    p(1)  # ok: protocol `__call__` is not checked

class LambdaCall:
    __call__ = lambda self, x: x

LambdaCall()(1)  # ok: assigned `__call__` is not a function definition
```

## Function identity lost through indirection

Assigning a function to a class attribute or storing it in a list can erase its function-literal
identity. A return annotation still makes that callable typed. A fully unannotated definition
stays untyped, and the diagnostic names that definition.

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

```py
def ret_only(x) -> int:
    return 1

def fully_untyped(x):
    return 1

class Holder:
    typed = ret_only
    untyped = fully_untyped

Holder.typed(1)
# snapshot: untyped-call
Holder.untyped(1)

typed_values = [ret_only]
untyped_values = [fully_untyped]
typed_values[0](1)
# snapshot: untyped-call
untyped_values[0](1)
```

```snapshot
error[untyped-call]: Call to untyped function `fully_untyped`
  --> src/mdtest_snippet.py:13:1
   |
13 | Holder.untyped(1)
   | ^^^^^^^^^^^^^^^^^
   |
  ::: src/mdtest_snippet.py:4:5
   |
 4 | def fully_untyped(x):
   |     ------------- `fully_untyped` defined here without type annotations


error[untyped-call]: Call to untyped function `fully_untyped`
  --> src/mdtest_snippet.py:19:1
   |
19 | untyped_values[0](1)
   | ^^^^^^^^^^^^^^^^^^^^
   |
  ::: src/mdtest_snippet.py:4:5
   |
 4 | def fully_untyped(x):
   |     ------------- `fully_untyped` defined here without type annotations
```

## Cross-module untyped calls

```toml
[environment]
python-version = "3.12"

[rules]
untyped-call = "error"
```

`other.py`:

```py
def untyped_remote(x):
    return x
```

`main.py`:

```py
from other import untyped_remote

untyped_remote(1)  # error: [untyped-call] "Call to untyped function `untyped_remote`"
```

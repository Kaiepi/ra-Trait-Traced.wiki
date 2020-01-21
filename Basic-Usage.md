## Anatomy of a trace

In the documentation on traced routine calls below, this is the output produced:

```
1 [1 @ 1579626642.835955]
<== [CALL] (GLOBAL) sub times-two
    $x: 2
==> 4
```

This is formatted in such a way as to be both human-readable and possible to parse with a grammar. Let's take a look at what each individual part of this indicates:

```
1 [1 @ 1579626642.835955]
```

This is the *title* of the trace. The `1` at its start is the trace's ID, and metadata about the trace is contained within the brackets to its right. There, `1` is the ID of the thread from which the trace was taken, and `1579626642.835955` is the trace's timestamp.

```
<== [CALL] (GLOBAL) sub times-two
```

This is the *header* of the trace. This will always be prefixed with `<==`. A *key* with which to identify the type of trace produced is contained within the brackets to its right. To the right of that is information about this type of trace, which varies from type to type of trace.

```
    $x: 2
```

This is one of the *entries* of the trace. These will always be indented with 4 more spaces than the rest of the trace. These will always be pairs of some sort, but what information they contain varies from type to type of trace.

```
==> 4
```

This is the *footer* of the trace. This will either be prefixed with `==>` if the event traced succeeded, or `!!!` otherwise. To the right of that is the *result* of the event traced.

## Tracers

Tracing is handled by the `$*TRACER` superglobal. This is set to `$*OUT` by default, but may be any `IO::Handle` instance. This can be overridden by declaring a global of the same name. For example, outputting traces to a `.trace` file instead of `$*OUT` can be done by writing this before any traces get made:

```perl6
$GLOBAL::TRACER = '.trace'.IO.open: :w;
LEAVE $*TRACER.close;
```

## Tracing

### Routines

Any Raku routine (subroutine, method, submethod, regex, etc.) can be traced by applying the `is traced` trait to them. For example, a `&times-two` routine can be traced like so:

```perl6
sub times-two(Numeric:D $x --> Numeric:D) is traced { $x * 2 }
```

When invoked with `2`, this will produce a trace that looks something like this:

```
1 [1 @ 1579626642.835955]
<== [CALL] (GLOBAL) sub times-two
    $x: 2
==> 4
```

In the trace's header, `GLOBAL` is the package to which the routine belongs to, and `sub times-two` is the declaration the routine was likely to be created with (this is not guaranteed to be 100% accurate, but should be accurate in most cases). The trace's entries are pairs of the routine's parameters mapped to the arguments given. The trace's footer is the return value of the trace or the type of exception thrown when one is thrown during the call.

### Types

Any type can be traced by applying the `is traced` trait to it:

```perl6
class :: is traced { ... }
```

What tracing a type will actually do depends heavily on the type's HOW. The rest of this section will cover the various features of types that can be traced.

#### Metamodel::MethodContainer

Any type supporting method storage (which includes methods, submethods, and regexes) can have the methods they declare get traced using the same tracing support that routines use. For example, applying `is traced` to `Foo` here will make calls to its `foo` method get traced:

```
class Foo is traced {
    method foo(--> 1) { }
}
```

If it's undesirable for a method to be traceable, the `is-hidden-from-backtrace` trait can be applied to exclude it from traces.

Note: this only traces regular and proto methods! Private methods, metamethods, and multi methods will not get traced by this.

#### Metamodel::MultiMethodContainer

Any type supporting multi method storage can have the multi methods they declare get traced using the same tracing support that routines use, similarly to how regular and proto methods do with `Metamodel::MethodContainer`'s tracing support. The `is hidden-from-backtrace` trait can be used with these in the same way they can with regular methods.
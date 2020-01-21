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
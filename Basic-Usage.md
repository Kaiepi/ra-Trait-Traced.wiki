## Tracers

Tracing is handled by the `$*TRACER` superglobal. This is set to `$*OUT` by default, but may be any `IO::Handle` instance. This can be overridden by declaring a dynamic variable of the same name. For example, outputting traces to a `.trace` file instead of `$*OUT` can be written like so:

```perl6
my IO::Handle:D $*TRACER := '.trace'.IO.open: :w;
LEAVE $*TRACER.close;
```

TODO: document routine and type tracing
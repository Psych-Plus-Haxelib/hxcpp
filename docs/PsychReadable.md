# Psych readable compiler compatibility

The Psych readable compiler mode is implemented in the companion Haxe compiler
fork, not in hxcpp's runtime. It is activated there with:

```text
-D HXCPP_READABLE
```

The initial mode deliberately emits the existing hxcpp ABI and requires no new
runtime helpers or `HXCPP_API_LEVEL` change. BuildTool, `Build.xml`, GC,
reflection, stack tracing and compile caching therefore continue to work as
normal.

Compatible compiler baseline: Psych Haxe `4.3.7`, branch `psych-readable-v1`.
Compatible hxcpp baseline: commit `3fcfe0948600de19ca311edcb03f542f269dd2dd`.

When a later readable emitter needs a runtime helper, it must add the helper to
this repository, bump `HXCPP_API_LEVEL`, and add a paired compiler/hxcpp test.

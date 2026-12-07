# An async call passes any number of argument words

STATUS: RULED (2026-12-07), not yet landed

The issue and its ruling: [maxon-lang/maxon#567](https://github.com/maxon-lang/maxon/issues/567).

## The problem

A green thread holds `greenArgWords` (8) words of arguments. An async call whose arguments take more is refused with E2015: a String by value is two words, so five String parameters are refused, and in a generic body a by-value type parameter counts as two words, so generic calls every instance could pass are refused too. The compiler before the rewrite had no such limit.

## The design

- **Eight words or fewer:** the arguments stay inline in the green thread. No allocation.
- **More than eight:** the call allocates an argument image through the runtime's uncounted allocation, holding every word; the green thread's first inline word holds its address, written before the coroutine is published. Whether a call spills depends only on the callee's signature (`coroutineWords` against `greenArgWords`).
- **The thunk frees it.** The thunk runs for every coroutine, one cancelled before it starts included, so it frees the image once, after its last read, on both its paths. The image owns nothing: an owned argument moves into the callee, and on the cancel path the thunk drops it from the image first. `--count-allocations` counts the image, so a missed free is a leak.
- **One place decides where argument word i lives** (its base and displacement given the call's word count); the call's store, the thunk's read and the cancel path's drop all ask it. The call and the thunk check their count against the one `coroutineWords`.
- **E2015 no longer refuses an async call for its argument count.** Its other async refusals stay. The generic-body bound goes, since only the back end counts words and it sees instances.
- **The interpreter** copies arguments into arrays and has no limit.

## Ruled out

- The new green thread's stack: it has none until it first runs.
- A larger green-thread record: it costs every green thread and behaviour, and still has a limit.
- A second inline-plus-overflow layout: two bases for no gain.

## Before the rewrite, and Go

The compiler before the rewrite kept the inline region unless a word overflowed, then pointed the green thread at a counted argument image that the releaser freed at the await or the drop. This design keeps the fast path and the per-call image; the thunk frees it, since here it runs on a cancel too.

Go wraps `go f(x, y)` in a closure that captures copies, always heap-allocated and collected. Maxon keeps the eight-word fast path and frees the image itself, having no collector.

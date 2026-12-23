# What runs while a service is held: E3221, E3957 and E3994

STATUS: LANDED c8c6a87a (2026-12-18); an extension adds no held root (E3994): LANDED 873db471 (2026-12-17); one judgement for each root and kind: LANDED 023d8056 (2026-12-23)

The issue is [maxon-lang/maxon#749](https://github.com/maxon-lang/maxon/issues/749), and the rulings are in its comments. The soundness testing that checks this rule against the interpreter's held-wait oracle is [#747](https://github.com/maxon-lang/maxon/issues/747).

## Roots

A body runs while its service is held when it is one of:
- a message, a factory or `finish` of the service, taken from the service's declaration alone (`ast.heldRootOf`). An extension adds none of these (E3994).
- a method that meets a requirement of a `requires service` interface, found from the type's conformance. The library's policy hooks are such methods: `OverloadPolicy.admit`, `SheddingPolicy.shed`, and `ClientKey.clientOf`, the key that `PerClientFair` takes.

What the compiler reads from a type's declaration comes only from the declaration. So an extension of any type is refused with E3994 when it adds a conformance to an interface that is, or reaches, an interface of the library's `services` module. It is also refused when it adds a method that meets a requirement of such an interface, where the type reaches that interface through its body.

## Reach

One walk follows a root's successors, and one function gives them:
- the calls it makes, at their type arguments;
- its bound calls, resolved at the instance. The function values each call passes are judged in the method that calls them.
- the stored code it runs (`ast.storedCodeAt`). That is a field default a literal leaves out, a parameter default that a call, send or spawn leaves out, and a module constant it reads. The function value such a default gives the callee is judged as if it were a written argument. Each one runs at its reader, with facts of its own, published across modules as a function's facts are.
- the facts other modules published.

## Verdicts per instance

A generic is judged at each instance (its origin plus its type arguments), never once for its origin. The walk is bounded by the instance finder's depth (`ast.maxTypeDepth`). Suppose a built root, one with no type parameter left, reaches a call that asks for an instance nested deeper than that. The call is refused with E3906. A generic root that nothing instantiates never runs, and it is not refused.

## Two results of one walk

E3221 is the first wait on another party that a root reaches. E3957 is one error for each root and kind of unpoliced send that a posted handler reaches. A policed send waits on no other party, so it adds no edge: its `admit` is held at its own conformance.

## Refused

- **Honouring extension conformances.** Whether such a conformance holds depends on which module looks, so a service's await errors, stop and policy hooks would differ by module.
- **A no-wait capability on function types,** which would be a new language rule, and exempting the library's policies. Instead, `PerClientFair`'s key is held through `ClientKey`, which is `requires service`.
- **A walk limit of its own,** and a Go-style structural refusal of growth in code nothing calls. The bound is the instance finder's.
- **Two walks that each list their own edges.** One successor function serves both results.

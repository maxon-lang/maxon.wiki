# E3162 is judged where an instance's code needs a type argument that nothing gave, and every service has its message union

STATUS: LANDED fe4b130f2465531031193d0250f01f27ad446c2c. Approved 2026-12-22, on two conditions: `check` and `build` give one verdict, for every target and however the program is split into modules; a service whose message union nobody names costs nothing in the executable
REV:    1
BASE:   b3b744486, tree clean, 2026-12-22

For maxon-lang/maxon#891 and maxon-lang/maxon#894. ONE landing. No new syntax and no feature.

## The structural cause

"Does this code need the type argument that nothing gave?" is decided at one door, a direct call
(`ir.requireErasable`, `ir/instances.maxon:163`, called only at :121), and by a proxy: the read positions
(`check/reads.maxon`), which exist to share instances and mark far more than a need. An exemption by signature (:168)
then switches it off where a message payload is involved. But the need arises anywhere in the code that an instance runs,
and an erased argument also arrives in a value that is typed `Tag with erased` already, with no erased argument at any call
the author wrote as such.

Seen today:

| Program | Today |
|---|---|
| `Box.Message.took(Tag.make())`, `Tag.make` sizes `U` | panic "Void has no size" (`ast/types.maxon:2321`) |
| `match m; took(x) then width(x)`, a free `width(x Tag with V) uses V` that sizes `V` | the same panic |
| `show(x)`, `show(w Wide)`, whose table method sizes `U` | the same panic; **no call has an erased argument, so option A cannot see it** |
| interpolating, comparing, sorting or boxing a `U` | panic in `passedWitness` (`ir/instances.maxon:267`) |
| **payload boxes `Mark with U` as an interface; the message goes to a `BoolBox.Message`; its method recovers `self.held as Marked`** | **compiles, runs, and takes the wrong branch**: "other", where the payload made of `Tag with bool` gives "mark 7" |
| `x.wide()` on a payload typed `Tag with erased` | E3162, with a fix that is false there |
| `Tag.probe()` whose body is `Self{n: 1}` or `Items.create(0).count()` | E3162, though the code is sound |
| `maxon check` of the first program | exit 0; only `build` fails |

The fifth row is a silent wrong answer that the issue does not mention. It is the same class and is fixed here.

---

## Ruling 1. The need is judged where the instances are found

**Option B, as the only judgement.** The instance finder (`ir.findInstances`) walks exactly the code that lowering builds, at
its type arguments: calls, interpolations, a `for`'s protocol calls, async and send stubs, stored code (parameter and field
defaults, static lets), tables and the stubs in them, policies, finishes, posted handlers and expanded functions. It also runs for
`maxon check` (`driver/tasks.maxon:1346`). So the need is asked there, with the code's type parameters bound, by **one
predicate**, and nowhere else.

Option A is refused because it would be a second, conservative copy of that walk, and it misses tables and values that are
already typed at the erased argument. Option C is refused because it refuses sound programs.

### What needs the argument: a closed list

Judge the type *after* the instance's arguments are bound.

1. **Layout.** `sizeof(X)` where X is exactly the erased type, and the element-size built-in where the element is
   (`ir/primitives.maxon:884`). `sizeof` of anything built over it (`Items`, `Option with U`, `Self`) is one word whatever U is
   (`byteSize`, `ast/types.maxon:2315`) and is no need.
2. **Conformance.** A call through a bound whose receiver's content type is the erased type: a written call, an interpolation, each
   protocol call of a `for`, the call an `async` starts, and a custom log sink's write. Also any conformance built from one
   given for the erased parameter (`decideWitness` with a type parameter whose bound was skipped, :293).
3. **Identity.** Making an interface table for a value whose type **names** the erased type at any depth, and recovering
   (`as`) an interface value to such a type. A box names its type at run time (`istype`), so a box of `Mark with erased`
   is not a `Mark with bool`. This covers `noteTable`, `noteElementTables` and the widening stubs of `noteAdapter`.
   *Exception:* the arguments of a message union whose instances are one type (`TypeEntry.sharedArg`,
   `ast.isSharedInstance`) name nothing. Do not descend into them.

Everything else needs nothing: moving, dropping, `clone`, storing, collections of U, matching `Option with U`, `freeze`, `countof`,
a closure over U, passing U to a generic that does not itself need it. A standard library function with a body is walked like any
other; a built-in or a function with no body needs nothing but by rows 1 and 2.
So `Array.create(0)` stays sound.

The four panics (`byteSize` of the erased type, `passedWitness`, `requiringInterface`, `callee`) **stay**. They are now compiler
errors that no program can reach. No erased argument is given a stand-in size or conformance.

### One judgement for both cases

Delete `requireErasable`'s use of `readsPosition` and its signature exemption. A static called through the bare name and a
payload in a message are judged alike. `readPositions` keeps only its own use: keying instances (`ast.instanceArgs`) and the walks of
waiting. A position erased by sharing cannot meet a need, since every need is also a read (rules (b) to (e) of
`check/reads.maxon`). If one does, it is a compiler error, not a diagnostic.

This accepts what was refused and is sound: `Tag.probe()` with `Self{n: 1}`, and
`Box.emptyCount(3)` of `specs/generic-opaque-element-borrow-liveness.md:963-991`.

### Where it is reported

At the **use that chose the erased argument**, not in the generic body. From the need, go outward through the frames that
`ir/blames.maxon` keeps (`Frame`, `TypeSource`, `boundIn`), as `bindingText` does. Continue while the use passes on a type parameter of
the code around it. Stop at the first use that itself writes the erased type, in its type arguments or in its value's type. In code
with no type parameters, that is the needing site itself (the boxing in `show(x)`).

- The search goes on past a refused site, skipping only that site, so one compile reports each such use.
- One error for each pair of reported use and type parameter, however many needs lie behind it.
- An instance keeps the first use that asked for it, as today. A second use of the same instance is reported once the first is
  fixed. Do not add bookkeeping for it.
- A generic body that nothing instantiates is not judged, as today.

### Code and wording

**E3162 for all of them**, a free generic function included. E3179 stays what inference says when it fails, and this is
no failure of inference. Widen the E3162 description in `codes.tsv` to: a generic's code runs where nothing gives its type
parameter a type, and it needs that type's size, conformance or identity.

Two texts:

- **The reported use is a static called through its type's bare name.** Keep today's sentence word for word (two specs pin it). Its
  fix is true for a payload too: `took(BoolTag.make())` fixes T.
- **Any other use** (a method, a free function, a boxing):
  > nothing gives '{param}' of '{type}' a type here, and '{function}' needs {its size | its conformance to '{I}' | to know which
  > type it is}: make the value of an instance, through a typealias that gives '{param}' a type argument; a message takes its
  > instance from the typealias it is written after, 'BoolBox.Message.{kind}(...)'

  Name the real type and message kind where the value came from a message. Otherwise leave out the last clause.

### Amendment: a message written after an instance is that instance's

`docs/SUBSET.md:3766-3773` says a parameter that no payload value names stays erased "after a typealias of an instance as after the
bare name". That is an implementation ruling (f07847f53), and it would make the natural fix above false. It becomes:

> Where no instance is expected, a case written after a typealias of an instance whose payload **mentions a type
> parameter that its values leave open** is of that instance, and its payload is typed there. A case whose payload mentions none
> stays open, as after the bare name.

So `BoolBox.Message.took(Tag.make())` makes a `Tag with bool` and compiles. `[Free.Message.tick, WordFree.Message.tick]` still mixes.
The place is `constructMessage` (`check/calls.maxon`, the `written` step). An instance that the place expects still wins.

### Class question: where else is the need supplied another way?

Nowhere, once the finder judges. An extension's method, an interface default, another module's generic, an async or send stub, and the
service's own code all enter the finder through `resolveTarget`, `noteTable` or `noteFound`, with their bindings.

### Refused

- Refused: a second transitive "needs" fact beside `readPositions`. It duplicates the walk that lowering follows and misses boxed values.
- Refused: dropping the exemption and keeping the read positions as the judge. It refuses every payload whose signature mentions U.
- Refused: a stand-in size, or a table named for the erased type. It turns a compile error into a wrong answer.
- Refused: lowering a call through a bound on an erased value to a trap, on the ground that no such value exists. It would accept a
  few more programs (`==` of two empty arrays of U), but any later hole becomes a failure at run time. Each program so refused
  compiles once its instance is named.
- Refused: an error inside the generic's body. The body is right; the use is not.
- Refused: refusing every erased payload, or ending `opensInto`. Most payloads need nothing.

### What the sources teach

- **The old compiler** has the same rule: a static that needs the layout, itself or through what it calls, called where no instance
  can hand on a descriptor, is E3162. Needing the tables was E2015 (its `LANGUAGE_REFERENCE.md:1754-1804`). Maxon keeps the rule
  and uses one code, since one fix answers both.
- **Go** has no erased instance: every type argument is inferred at the call, or it is an error there. Maxon departs only because a
  message may be made where no service is (`Refuse.admit(arrival, message: Box.Message.told("x"))`). It keeps Go's half that matters:
  the error is at the use, at compile time. (Go is from knowledge; its type checker is not in `vendor/go`.)

---

## Ruling 2. Every service has its message union

The parser declares `T.Message` for **every `service`**, whether or not a message names a policy or any source writes
`T.Message`. Exceptions:

- a service whose own body declares a member `Message` and none of whose messages names a policy: the name is that member;
- a `type`, which has none, as now.

`unionNames` and `unionNamesOf` (`syntax/parser.maxon:242, 2385-2405`) and the test at :1512 go.

**Why.** Today the declaration depends on a scan for the words `Name.Message` in the module's own source. So `BoolBox.Message`
finds no `Box.Message` (E2073, E3011), and a service of another module has a union only if *that* module writes the name.
Whether a type has a member must not depend on who mentions it. The request union already follows this rule: it is made for every service
unless the body declares `request` (`ast.declaresRequestUnion`, `ast/servicemembers.maxon:98`). The parser needs
no resolution: it reads only the service's own declaration. A typealias in any module, of a service in any module, then resolves through
its instance as `nestedTypeNamed` does now.

A typealias of a typealias (`typealias B = BoolBox`) stays E2015: that is another rule.

### What follows

- **Case names.** A message named `fromName`, `unionCases` and so on is E3006 at its method when the union exists
  (`check/members.maxon:237`). Declared always, that would refuse services that never use the union. So the message union follows the
  request union: E3006 **at each `T.Message` written**, never at the method. Use one function for both (the loop in `requestUnionAt`,
  `check/servicemembers.maxon:139`).
- **E3954's "its module names none"** (`check/services.maxon:postedUnion`) now arises only for a service whose own member is
  `Message`. Say that in its text.
- **No change to generated code.** The union's existence alone decides nothing in lowering: marks go by `handlerSheds`
  (`ir/services.maxon:1034`), posted bodies by a post, `declarePolicy` by an annotation. The gate must show it: the IR of a program
  whose service never writes `.Message` is byte for byte what it was.
- **An `extension` that adds a member `Message` to a service** is E3006, as a duplicate, where it was accepted while nobody wrote
  the union. Services shipped in 0.6.0, so this owes a `RELEASE_NOTES.md` entry.

### Refused

- Refused: resolving typealias targets in the parser, or adding the targets' names to the scan. It cannot see another module.
- Refused: making the union on demand when a use is checked. A module's types would then depend on its dependents, and its cached
  surface with them.
- Refused: a diagnostic that tells the author to write `Box.Message` in the service's module.

---

## Pieces

One task, one commit. Pieces 1 and 2 have disjoint files and may run together. Piece 3 follows both.

**Piece 1: the judgement.**
- `maxon-bin/ir/instances.maxon`, `maxon-bin/ir/blames.maxon`: the predicate, its sites, the walk outward, the two texts.
- `maxon-bin/check/fixedarrays.maxon`: `checkTypeQuery` records a `sizeof` of a bare type parameter as a use (`recordUse`), so the finder
  visits it in bodies, closures, defaults and static lets.
- `maxon-bin/ast/types.maxon`: only if the "names the erased type" walk belongs beside `mentionsType`.
- `maxon-bin/ast/tables.maxon`, `maxon-bin/check/reads.maxon`: comments only, where they cite the old judgement.
- `maxon-bin/diag/codes.tsv`, then `gate generate`.

**Piece 2: the union.**
- `maxon-bin/syntax/parser.maxon`, `maxon-bin/ast/policies.maxon`, `maxon-bin/ast/servicemembers.maxon` (a `declaresMessageUnion` beside
  `declaresRequestUnion`).
- `maxon-bin/check/members.maxon`, `maxon-bin/check/servicemembers.maxon`, `maxon-bin/check/services.maxon`.
- `maxon-bin/check/calls.maxon`: the amendment in `constructMessage`, the E3006 at a written `T.Message` in a value, and the comment of
  `unnamedParams` that cites `requireErasable`.

**Piece 3: tests, specs, docs, release note.** All the files below, then `node website/scripts/sync-docs.mjs`.

## Acceptance cases

| Directory, name | Expects | Red today because |
|---|---|---|
| `tests/errors/a-message-payload-that-nothing-types-is-refused-where-its-code-needs-the-type` | E3162 at each use: `sizeof` in the factory; `sizeof` in a static let; a call through a bound; each on its own payload type | panics |
| `tests/errors/a-payload-read-out-of-an-open-message-is-refused-where-its-type-is-needed` | E3162 at a free function's call, at a method's call and at a boxing whose table method sizes U | panics, or a false fix (method) |
| `tests/errors/a-value-boxed-at-no-instance-is-refused` | E3162 at `Tag.make()` in `Box.Message.took(Tag.make())`, where `make` boxes `Mark with U` | compiles and takes the wrong branch |
| `tests/run/a-message-written-after-an-instance-types-its-payload` | `BoolBox.Message.took(Tag.make())`: the sized payload prints its size, the boxed one prints "mark 7"; only `BoolBox.Message` is written in the module | E2073 |
| `tests/run/a-bare-generic-static-that-needs-nothing-of-its-parameter-runs` | `Self{n: 1}` and `Items.create(0).count()` | E3162 |
| `tests/modules/a-message-union-is-named-through-a-typealias-in-any-module` | service in `lib` with no policy and no `.Message`; the typealias in a second module; the use in `main` | E3011/E2073 |
| `tests/run/a-service-that-never-names-its-message-union-may-have-any-message` | a message `fromName`, and a service whose body declares its own `Message`, compile | green today; pins the two exceptions |

Changed, each named in the commit message:

- `specs/generic-opaque-element-borrow-liveness.md:963-991`: the program is sound, so it becomes a running case that prints its count
  (`specs/passed.txt` too).
- `tests/errors/a-message-is-named-fromName-where-its-union-is-named.maxon`: E3006 moves from the method to the written `Calc.Message`.
- `tests/errors/a-member-of-a-type-is-declared-once.maxon`: give `Relay.ping` a `@policy`, so its E3006 still pins the clash.

Must stay as they are: `tests/errors/a-bare-generic-static-that-calls-a-reader-of-its-parameter`, `specs/where-clauses.md:4316-4337`,
`tests/run/a-message-of-a-generic-service-that-nothing-types-is-made-held-and-asked-about`,
`tests/run/a-message-union-named-after-a-typealias-of-a-service-s-instance-is-that-instance-s`,
`tests/modules/a-type-has-no-message-union-wherever-its-name-is-written`.

## Documentation

- `docs/SUBSET.md:1423-1432`: replace "a static that reads the erased parameter" and its parenthesis with the three needs; the use that
  chose the argument is what is refused.
- `docs/SUBSET.md`, "Limits" (reads, about 1496-1512): reads key instances and decide nothing about E3162.
- `docs/SUBSET.md:3753-3757`: every service has `T.Message`, but one whose body declares its own `Message`. Drop the later sentence that a
  type no message of which names a policy has no union.
- `docs/SUBSET.md:3766-3773`: the amendment above.
- `docs/LANGUAGE_REFERENCE.md:1917-1922, 1960-1966`: E3162 covers the size, the tables and the identity. "**E2015** when it needs the count or
  the tables" is false for the tables. "A method called through a receiver of the bare base type" is no exception.
- `docs/LANGUAGE_REFERENCE.md:3064-3068`: E3006 at each `Service.Message` and each `Service.request` written.
- `docs/DIFFERENCES.md:307, 364, 1979`: every service has a message union; what E3162 needs.
- `RELEASE_NOTES.md`, `## Unreleased`: one entry. An `extension` that adds a member named `Message` to a `service` is E3006. `Fix:` give the
  member another name. Nothing is owed for Ruling 1: a bare static that boxed, sized or called a bound on its parameter was E3162 already.

No wiki page mentions this, so none changes.

## Amendments made while it was implemented (2026-12-22)

**The written instance means the same everywhere.** A case written after a typealias of an instance, whose payload mentions a type
parameter, is of that instance inside the generic service's own code as outside it. A payload value of another instance, and a place
that expects another instance's message, are `E3005` (`E3954` at a post). This replaces the last sentence of the amendment to Ruling 1:
an instance that the place expects no longer wins.

**An open place gives no instance.** A message of no instance says that nothing chose one, so it never overrides one that is written:

- A place open at a type parameter that the payload mentions expects no instance. The case is typed as it is where nothing expects one.
- An array element, a branch and an inferred argument then join, argument by argument (`joinOpen`), in any order.
- A place whose type is settled (a variable, a field, an element pushed later) and is open takes no message of an instance, `E3005`: an open
  message goes to every instance, so accepting one would be unsound. The fix is to give the place its instance where it is made,
  `var m = BoolBox.Message.tick as BoolBox.Message`.

Refused: the open place wins (it ignores what the author wrote, and depends on order); a variable typed by a later assignment (its type would
depend on code after it).

**A service's own member `Message` is a member of any kind,** a field too. Such a service has no message union unless one of its messages
names a policy, where the member is `E3006`.

**Known limits.** The join does not reach inside another literal or another generic's argument: of `[[put], [tick]]`, a list of tuples, or two
`put`s of which only one has a typed payload, one order compiles and the other is refused (`E3005` or `E3162`). No unsound program is
accepted.

## Not confirmed when it was approved

1. That an error found by several modules at one site is printed once. `requireFinite` relies on the same thing. Check it with a
   generic in `lib` that makes the erased message, reached from two modules.
2. That recording `sizeof` as a use disturbs no reader of `funcUses`. `collectSiteReads` and `visitSites` only look the node up. A static
   let becomes one that "runs code" (`check/constants.maxon:574`), which is what makes the finder visit it; check that nothing
   else follows from it.
3. How the finder reaches a destructor or a `finish` of a type at an erased argument. If a drop's code is not walked as an
   instance, walk it in Piece 1 and add a case.
4. That an always declared union costs nothing measurable: compare the self-compile time, and the surface digests of a service module.
5. That 0.6.0 compiled a service with an extension's member `Message`. The parser there has the same scan; it was not run.
6. That the new E3162 meets no existing program that boxes an open message of a union that is not shared. No test read does.
7. The old compiler's rule was read in its reference and its message text, not in its analysis.

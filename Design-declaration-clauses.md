# A declaration's clauses stand on its line or below it, `has` names its policies, and `@` goes

STATUS: LANDED e0bb3d21, 2026-12-24
REV: 2
BASE: 2c6bd17f, 2026-12-24
Issue: maxon-lang/maxon#968 (its rules are decided and are not repeated here). Next step: maxon-lang/maxon#969.

## 1. The problem

`service Store has stopPolicy Drain` and `export function progress(p Percent) has backlogPolicy Latest` are syntax errors today. The forms today are `service Store drains`, `@policy Latest` and `@workers 4` on lines above, and `requires` only on lines below a function's header, where it is a statement of the body.

## 2a. Source facts

- The lexer makes `Newline`, `Indent` and `Dedent` (`maxon-bin/syntax/lexer.maxon`, `lineStart`); a line break inside brackets makes none. A clause below a header takes the one `Indent` that the body or the members would use.
- `requires` below a header is `requiresStmt`, a statement (`Maxon.g4`). The checker refuses one that is not at the start of the body (E3974, `check/stmts.maxon`). About 20 places read it as a statement. A requirement of an interface holds a list of them; a `while` has one on its line, before the label.
- `has stopPolicy`, a name followed by a name, starts no statement and no member that is valid today. `requires` is a reserved word.
- The formatter has no width and joins only what brackets hold. `verifyFormat` stops when formatting changes the tokens. `lineIfWidth` (120, a tab as 4) is in `syntax/lineif.maxon`.
- `@policy T` is resolved in the stage `declare`, after every type of the module is declared (`resolvePolicies`, `check/policies.maxon`; `resolvePolicy`, `check/functions.maxon`). The library's `services` module is loaded because the program writes a name that it declares. `drains` is read at the parse (`project/project.maxon`, `recordEntry`) into `TypeEntry.discards`.
- One reader of `discards` runs before `resolvePolicies`: `refuseStrayUnrun` (E3959), called from `addFunction`. The callers of two paths that read it for the text of a bound (`conditionsImply`, `check/generics.maxon`) are not traced to their stage: the first thing the implementer settles.
- `@` serves nothing else in the language.
- The seed compiles `maxon-bin/` and `tools/gate/`: 18 and 1 services, all `drains`; 4 messages with `@policy Keep`; 3 loops with `@workers` (`dupescan/`). The seed accepts a service with neither word, and runs what waits at its stop.
- `#if` drops the lines of an arm that is not taken before a build parses them, but the formatter parses every arm. So the seed's `@policy Keep` cannot stay under `#if bootstrap(true)` once `@` is out of the grammar.

## 2b. What is converted

| Form | Where | About |
|---|---|---|
| service header on a line of its own | `.maxon` | 1,280 in 940 files |
| the same | `specs/`, documents | 1,580 in 117 files |
| the same | `tests/fix` pairs, templates of `fuzz`, fixtures | 125 |
| service header in a string of a program | | 92 in 63 files |
| `@policy` | programs, documents, strings | 195, 28 and 24 |
| `implements OverloadPolicy` | tests | 14 files |
| `requires` below a function | all | 267; about 233 fit on the line, none of `stdlib/`, `runtime/` or `maxon-bin/` |

Pinned positions: a service with `has stopPolicy Drain` is longer on the same line, so nearly no position moves for it. `@policy` and `@workers` lines that go, and `requires` lines that join, move the lines below them.

## 3. The approach

**3.1 One line for the compiler: the lexer joins it.** A line that begins with `requires`, or with `has` followed by a name on the same line, continues the line before it: the lexer makes no `Newline` and no `Indent` for it. The next line that begins with neither makes the `Newline`, and the `Indent` where it is one deeper than the declaration. The parser then sees the same tokens for both places, so one rule of the grammar reads both, mixed input included, and the formatter may move a clause between them without changing a token. The lexer holds a continuing line to one tab more than its declaration (the generic indentation error otherwise).

- `requires` in the middle of a body then continues the statement above it and is an ordinary syntax error. E3974 goes, with its cases rewritten to the syntax error.
- `requires` moves in the tree from the body to a list of the function, as a requirement of an interface has it, and its readers with it.
- `has`, `stopPolicy`, `backlogPolicy` and `workers` are contextual words (`keywords.tsv`), and names everywhere else.

**3.2 The order is the grammar's:** `uses`, `returns`, `throws`, `implements` and `where` as today, then `has`, then `requires`, each `requires` with its own word. `requires` is last because its operand is an expression of any length, and because what the declaration is comes before what a call owes. Another order is an ordinary syntax error, as `throws` before `returns` is. The formatter reorders nothing: moving tokens past comments is a second mechanism for what one compile error says.

**3.3 The label of a loop** ends the whole line, so where the loop is broken it stands after the last clause:

```maxon
parallel i in 0 upto n
	has workers 4 'each'

	work(i)
end 'each'
```

**3.4 The blank line.** Where a declaration is broken, a blank line stands between its last clause and what follows at the same depth. The parser asks for it, from the lines of the two tokens; the formatter writes it. None stands where `end` follows. Between a requirement of an interface with clauses below it and the next member stands the one blank line that members have. Between clauses there is none.

**3.5 The formatter's choice.** The width of the line is its indentation (a tab as 4), the declaration and every clause, the label included, a comment at its end not counted. At most 120: one line. More: every clause below, each on its own line. A declaration broken inside brackets is joined first, as today, and stays one line however long. A comment on a line of its own between clauses keeps the declaration broken, since a joined line has no place for it. `lineIfWidth` becomes the one constant that both read.

**3.6 Policies are types, with one owner.** `check/policies.maxon` resolves both clauses by one function, given the word of the clause and the interface it asks for. For a service it runs in `declare` beside `resolvePolicies` and fills `TypeEntry.discards`, which keeps every later reader as it is; `refuseStrayUnrun` moves after it. The parse no longer writes the field.

- `StopPolicy`, `Drain` and `Discard` are in `stdlib/services`. `StopPolicy` has no requirement yet.
- A type of the program that implements `StopPolicy` is refused at the clause in this step, by the diagnostic for a type that is no stop policy, which names `Drain` and `Discard`. #969 gives the interface its requirement and lifts the refusal; no declaration is written again, since the clause names a type already.
- A clause on what cannot take it (`has stopPolicy` on a type or a message, `has backlogPolicy` on a service or on a function that is no message, `has workers` on a `for`), and another word after `has`: the grammar takes `has`, a name and an operand on services, functions and `parallel` loops alone, so elsewhere it is a syntax error; on those, the checker refuses the wrong word and names the right one (E3946 for a message, as today).

**Refused:** a clause as the first line of the body, told apart in the parser (two rules of the grammar for one meaning, and the formatter would change tokens). `#if bootstrap` for the compiler's own services (the arm of the seed holds `@`, which the formatter could not parse). Stop policies as words of the grammar (#969 would write every declaration again).

**As built, beside the above:**

- A `requires` or `has` line continues no header of an enum or a union and no `match` line that ends in its label, since a case may have those names. The clause of a function under an `#if` between header and body is refused.
- `refuseStrayUnrun` did not move: the stop policies are resolved before any declaration is read. An operand that the program's own name hides is advised as `stdlib.Drain`, by a record of the resolver.
- A test of the runtime names a policy as any program does: it is compiled with the library, reached only through the names it writes. The runtime's own source never looks a name up there.
- A service in the library's `core` cannot name `Drain`, since `services` stands on `core`.

## 4. The conversion

A script, one file, run on paths. It rewrites the tokens of headers in programs, in blocks of documents and in strings (with their escapes): the word after a service's name to `has stopPolicy`, `@policy` and `@workers` lines to clauses, `OverloadPolicy` to `BacklogPolicy`. It leaves alone what it has converted, so it runs again after each rebase. `maxon fmt` then chooses the lines, `corpus --update-positions` and `spec-test --update-errors` move the positions, and `sync-docs` writes the site's pages.

By hand: the tests that miss or misuse a word on purpose, code that builds a header from parts (`fuzz`, `driver/services.maxon`, `check/fixes.maxon`), positions of the language server's tests, `expect-stderr` lines, the line ranges of the site's tour, and prose. The script prints each place that names an old form and that it did not change.

## 5. The seed and the landings

`maxon-bin/` declares services, so one renewal of the seed is needed. **THREE landings, one renewal:**

1. **`requires` on the line or below it:** 3.1, 3.4 and 3.5, and the formatter's result over the repository. Alone, so that its diff is only lines that join. The seed is not concerned: the three functions of `maxon-bin/` that it touches stay broken, and get their blank line.
2. **`has`, and `BacklogPolicy`:** 3.2, 3.3 and 3.6, everything converted but what the seed compiles. The compiler still accepts the old forms, which only `maxon-bin/` and `tools/gate/` use.
3. **After the seed is renewed from landing 2:** those are converted, and the old forms leave the grammar, in the commit of the pin.

Between 2 and 3 main accepts both. The seed is the reason for the second boundary (3 cannot be compiled until a seed of 2 exists); the first is the wish for diffs that can be read.

**As landed:** nine landings. The pin went ahead of the last one, and mends landed as they were found: 82557379, 0dee38b0, 3522a690, e69657fd, 210f186d, d5fb7965, a8badea3, c84c28f5, e0bb3d21.

## 6. Acceptance (each is red today: a syntax error)

- `tests/run`: a service, a message and a parallel loop with clauses on the line, below it, and mixed; `has`, `stopPolicy`, `backlogPolicy` and `workers` as names of variables, fields, methods and enum cases; `map.has(key)` in a `requires`.
- `tests/errors`: no stop policy (E3908, both choices named); an unknown policy; a backlog policy as the stop policy and the reverse; a type of the program that implements `StopPolicy`; each clause on what cannot take it; the clauses in another order; no blank line after a broken declaration; `requires` in the middle of a body; the old forms.
- `tests/fix`: `fix --choices` writes `has stopPolicy Drain`.
- The formatter's tests: 120 columns and 121; mixed input; a comment between clauses; an empty body; a requirement of an interface; a second run changes nothing.
- The language server and the editors' grammar: the words coloured, and hover and go-to-definition on the policy, in both places.

## 7. Documents

`docs/LANGUAGE_REFERENCE.md`, `BNF_SYNTAX.md`, `SUBSET.md`, `DIFFERENCES.md`, `QUICK_REFERENCE.md`, `STYLE_GUIDE.md` (the width) and the pages that show a service; `RELEASE_NOTES.md` as the issue says, and an entry for `requires` with the blank line after it.


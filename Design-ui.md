# A Maxon program has a user interface: flow, design system, views and a renderer, all in Maxon

STATUS: draft, waits for review and for the open rulings below.

Feature issue: [#1030](https://github.com/maxon-lang/maxon/issues/1030) · Priority: P2

Read against `main` at 4a1175b15c. The code under "The shapes" ran on the installed compiler, 0.7.0; the rest is design.

## Goal

An author declares what an app has and how its screens relate. A design system turns that into the patterns of a platform
and a window size. A renderer written in Maxon draws it on the desktop, and the page's own elements show it in a browser.

- **The example:** a calculator app declares four calculators as peers. On an iPhone they get a bottom tab bar. On an
  Android phone they get a hamburger menu, and on an Android tablet that menu is always open. The author wrote none of this.
- **Done when:** the calculator, a mail client and a document editor run in a browser and in real windows on Windows, macOS and
  Linux, from the same source, under a native-style and a Material design system, and their tests run with no window.
- **Not the goal of this plan:** iOS and Android devices, which need compiler targets that do not exist (their design systems
  are built and tested here all the same); a visual editor; 3D.
- **A web framework is a feature of its own.** It answers requests with pages made from the same flow and views. This plan gives it
  what section 8 lists, and builds no server, session or form handling.
- **Between two designs that both satisfy a stage, take** the one that can be tested with no window, then the one that asks
  less of the operating system.

## Rulings

### Decided by the maintainer, 2026-12-24

| Question | Ruling |
|---|---|
| Who draws the controls on the desktop? | Maxon's renderer, in each platform's pattern. The design leaves room to hand a control to the system later, such as iOS's own tab bar. Text input, accessibility, menus and file dialogs use the system from the start. |
| Library or syntax? | A library first. Syntax comes once several apps have shown the right shape (U15). |
| Foreign code? | **No FFI.** No C library, not even for a prototype. The runtime tier calls the system directly, as it does for files and sockets. |
| Software renderer? | Yes, a full product path and not only a fallback, so that an app runs where there is no working GPU. |
| SIMD? | **It comes first.** This plan starts once stages S1 to S5 of [Design-simd](Design-simd) are done, and the renderer uses vectors from the start. |
| Testing? | Designed in from the first stage. |
| What draws in a browser? | **DOM elements.** Maxon decides the look and the rules of the layout, and the browser lays out and paints real elements and text. Custom drawing uses a canvas. |
| Is a web framework part of this? | **No, it is a separate feature.** This plan is shaped so that one can be built on it. |
| Which platform shows a real app first? | **The web** (U5), then Windows (U10). |
| Does the web wait for services on WebAssembly (#824)? | **Yes.** There is one event mechanism from the start, and every app can do background work. |

### Open

A stage takes the recommendation where no ruling was given.

| # | Question | Recommendation | Needed by |
|---|---|---|---|
| 1 | Where does it live? | **`stdlib/ui/`**. Only the runtime and the library may call the system, and there is no FFI, so a package outside the library could not open a window. | U1 |
| 2 | Who owns an app's state? | **The app, in one record, changed only by `update(message)`.** A view is a function of that state. See "The shapes". | U1 |
| 3 | When does Android use a drawer? | **When the author says the peers are switched `occasional`ly.** `frequent` gives a bottom bar, which is what Google's own `NavigationSuiteScaffold` picks in a narrow window. | U1 |
| 4 | Which fonts does an app use? | **The system's font files, read by Maxon's own font code**, and any the app bundles. Tests use one bundled font. | U9 |
| 5 | How are GPU shaders compiled? | **At development time, by a generator, with the output checked in.** Whether the generator can be Maxon alone is not known: D3D12 takes signed bytecode, normally made by Microsoft's compiler. U12 starts by finding out. | U12 |
| 6 | What is the native design system of a browser? | **One of its own, `Web`:** a menu button in a narrow window and a sidebar in a wide one. A visitor does not expect a site to imitate their phone. An app may still choose iOS, Android or Material there. | U5 |
| 7 | How does a Linux program reach the GPU? | **It does not, in this plan.** Linux programs are static and load no libraries, and Vulkan drivers are shared libraries. Linux gets the software renderer, over Wayland. | U14 |

## The four layers

| Layer | Says | Never says |
|---|---|---|
| **1. Flow** | what exists and how it relates: peers, parent to detail, a modal task, commands | a widget, a position, a colour |
| **2. Design system** | the shell for this flow in this environment | what is inside a screen |
| **3. Views** | the inside of a screen: controls, layout, animation, drawing | which navigation surrounds it |
| **4. Output** | the pixels of a display list, or the elements of a page | which screen is shown, or why |

**The rule that keeps this sound: flow describes how screens relate, never what is inside them.** Earlier systems of this
kind generated whole interfaces from abstract models. The usual criticism is that the results were unpredictable, and
limited in what they could express. So here:

- **Nothing is searched or scored.** A design system is a fixed function, and the same input gives the same shell.
- **Only the shell is generated.** The keypad of a calculator is a view that somebody wrote.
- **An app can override any choice** of the design system for one part of its flow, and keep the rest.

## Design

### 1. Flow

The vocabulary is a closed union, so a design system that misses a case does not compile:

| Relation | Means | Hints |
|---|---|---|
| peers | screens side by side, with one current | switched `occasional`ly or `frequent`ly |
| detail | an item opened from a list | whether the list stays useful beside it |
| task | something begun, then finished or cancelled | whether leaving loses work |
| command | an action on the screen, an item or the app | importance; destructive or not; shortcut |
| document | one of several open at once | whether each may have a window of its own |

Adding a relation breaks every design system until it handles the new case. That is intended.

A destination is a case of an enum the app declares, never a string, so a `match` over destinations is exhaustive too. One that
names an item, such as a message in a mail client, needs a union with a payload. U3 settles the form.

**A destination has a path,** and a path read back gives the destination or an error. In a browser that is the address, so links,
bookmarks and the back button follow from the flow. On other systems it opens an app at a place.

**An app can start at any destination,** from the path and its saved data alone. A reload does that, and so does a server that
answers a request.

### 2. Design system

`shells(flow, environment) → Shells` is a pure function. **The result holds every width at once:** a list of arrangements, each with
the width it starts at. The desktop picks one for its window. A page holds them all, and the browser picks, since whoever writes
a page may not know the window.

- **What only the viewer's machine knows is a condition in the result, not an input:** width, light or dark, reduced motion, touch or
  pointer. A token has a value for light and one for dark.
- **What is known beforehand is the environment:** the language and its reading direction, the text size an app chooses, and `effects`,
  full or reduced.
- **An arrangement places regions around the screen, and the screen is there once.** Two arrangements never hold two copies of it, so a
  half-typed text has one home. Navigation that is not shown is hidden from screen readers too.

| Four peers, `occasional` | Narrow | Wide |
|---|---|---|
| iOS | bottom tab bar | sidebar |
| Android | drawer | drawer, always open |
| Windows | collapsed navigation pane | open navigation pane |
| Web | menu button | sidebar |

- **It goes by the window's width and never the kind of device.** A tablet in split screen gets the narrow arrangement.
- **The shell holds no state of the app.** Resizing replaces the shell, and a half-typed number stays.
- **Each control of a shell says who realises it:** `drawn` or `system`. In this plan everything is `drawn`, apart from the parts
  the ruling gives to the system.
- **With `effects` reduced** it picks a cheap form, such as a solid fill in place of a blur. The software renderer asks for
  that, and so does a user who turns transparency off.
- A design system also supplies tokens (colour, type, spacing, motion) and the look of each control. Material is one more
  design system, usable on every platform.

### 3. Views

The model is Declare's, without its syntax: a value on screen is a standing expression over state.

- **A view is a function from state to a tree of nodes.** Events are values of the app's message union.
- **One owner for each dimension.** A width comes from the node, from its parent's layout or from its content, and never two.
- **Nodes have stable identities,** by position and by key in a list. The same state gives the same ones in every process. So the runtime can compare two trees, keep focus and
  scroll position, and redraw only what changed.
- **Layout is a small closed set of rules, each with an exact meaning in CSS:** row, column, grid, wrap, layers; gap, padding,
  alignment, growth, least and greatest size, aspect, scrolling. Where CSS already defines a rule, its meaning is the one taken. A
  browser runs the rules itself, and Maxon's own layout runs them on the desktop and in tests. A rule that CSS cannot say is not added.
- **A view does not read the window's size.** It may give a node another rule from a width on, as a design system does.
- **Maxon's layout asks a text measurer** for the size of a text in a style at a width. There are two: a fixed-width font for tests, and
  Maxon's own text code. A browser needs neither, which is what lets the web come before Maxon's text code.
- **Where a program needs a size or a place, it asks for it,** as for a menu beside its button or the visible part of a long list. The answer
  comes as an event, and on the desktop it is the same event.
- **A link names a destination, and a button holds a message.** They are two kinds of node, so a page can move between screens with
  no program running in it.
- **Fields belong to a form,** which has a name for each field, its limits, and one message for when it is sent. The limits are data
  that a browser can apply too, and `update` checks them in any case.
- **An output sends back which node, and what happened to it, and never a message.** The program finds the message in the tree it
  has. So messages need no form as text, and nobody can send one that the screen does not offer.
- **An event never lands on another control.** The state may have moved on since the user saw the screen, so an event also carries the kind
  and name of its node. Where the tree now has something else at that identity, the event is refused and the screen is sent again.
- **Springs can be retargeted in flight.** Time is an input: the clock is passed in. They move position, scale and opacity of what is laid
  out, so a page does not lay out again for each frame.
- **Every control has a role and a name.** The accessibility tree comes from the same nodes, on every renderer.
- **Recomputing less comes later.** At first the whole view runs again after each message. A view reads only the state lent to
  it, and the language has no mutable globals, so the compiler could find what each part depends on. Measure before doing so.

**Background work** belongs to services. A service answers by posting a message to the app, and `update` never waits.

### 4. The renderer of the desktop

The input is a **display list**: rounded rectangles, borders, shadows, glyph runs, images, paths, clips and layers.

- **It holds no GPU objects,** so an app whose GPU fails to start or resets moves to software and keeps its state. A driver that
  crashes the process cannot be survived, since it runs in the process.
- **It carries node identities and damaged regions from the first version.** A full 4K frame is about 33 MB, and 2 GB/s at 60
  frames a second, before any blending.

**The software renderer** draws in tiles, in a `parallel` loop. All blending goes through a few row functions: fill, blend,
masked blend, copy. SIMD is used inside those and nowhere else. The scalar versions stay as the reference.

**The GPU renderer** follows the ideas of Flutter's Impeller and none of its code: shaders compiled ahead, a small fixed set of
pipelines built at the start, and a thin layer over D3D12 and Metal.

**What the renderer asks of SIMD** is in [Design-simd](Design-simd): `u8` lanes that widen to `u16` and narrow back with
saturation; `scaledBy`, which is `a * b / 255` to nearest and exact; byte shuffles; reads and writes of part of a vector; `f32` lanes; and one
bounds proof for a row. 128 bits is enough to start.

- **Its stages S1 to S5 are enough.** Pixels, masks and glyph coverage are kept as bytes, so the renderer reads no array of 16- or
  32-bit numbers (S7) and stores no vector (S6).
- **Gradients need a way between `U32x4` and `I32x4`,** which are its `asSigned` and `asUnsigned`. Colours go from bytes to `U32x4` by widening and
  back by narrowing, and only `I32x4` converts to and from `F32x4`.
- The scalar row functions use the same rounding, or the two versions would differ.

### 5. Text on the desktop

This is probably the largest piece, and Impeller does not solve it: Flutter's text layout is Skia's. Maxon needs its own:

1. read TrueType and OpenType fonts, and find the system's;
2. rasterise glyphs into an atlas;
3. shape: kerning and ligatures first, then Arabic and the Indic scripts;
4. break lines, order bidirectional text, and fall back between fonts;
5. edit: caret, selection, and input methods through the system.

One implementation serves every desktop, so text lays out the same on each given the same fonts. A browser breaks its own lines,
so there the same text may wrap at another word.

### 6. The desktop's system

The runtime tier already calls functions of the system (`__Raw.callHostN`) and finds some by name at run time, as
`runtime/macos_trust.maxon` does. A window needs more:

| Need | Why | Today |
|---|---|---|
| The system calls Maxon | a window procedure; an AppKit delegate; the objects an accessibility client calls | no general way was found in a quick search |
| Calls through a pointer in a table | D3D12 and UI Automation are COM | to be checked in U10 |
| Floats in calls on Windows | some graphics functions take them | the target table passes only words |
| The main thread kept for the interface | AppKit requires it | not offered by the scheduler |
| No console window on Windows | an app is not a console program | #998, open |

These are capabilities of the runtime tier. None is a feature that a program can use.

### 7. The web

It builds on the target `wasm32-js` of [Design-wasm32-js](Design-wasm32-js). Layers 1 to 3 are the same code.

- **From tree to page there are two pure functions,** which run on every target and need no browser: one writes a tree as HTML, and
  one compares two trees and gives a list of patches (create, move, remove, set text, set look, set role).
- **The loader applies patches and reports events, and does not know where they come from.** Here one call hands it a whole list from the
  program in the page. It holds elements by identity and no state of the app. It can take over a page that was written as HTML.
- **Maxon decides the look and the rules, and the browser lays out.** The library writes the style sheet from the closed sets of rules
  and looks, with a media query for each width where something changes. No author writes one.
- **Real elements.** A button is a `<button>`, a link an `<a href>`, a text field an `<input>`. So links, find in page, selection,
  autofill, input methods and screen readers work as on any page.
- **The browser measures text,** with its own fonts, and nothing is downloaded. The program never asks for the size of a text.
- **Custom drawing** turns a display list into calls on a `<canvas>`. It does not need the software renderer.
- **Text goes in as text and never as markup,** and a link takes only known schemes. A program cannot inject script by accident.

**What Flutter learned.** Flutter had a renderer that made HTML, and removed it for canvas alone. As reported, it had to imitate
drawing features in HTML, such as gradients, text layout and shaders; the results differed from canvas; and keeping both was
costly. It sat below Flutter's drawing layer, so it was given drawing commands and not controls. These rules keep this plan
out of that position:

- **The page is made from nodes, never from a display list.** A button arrives as a button. Nothing turns drawing into HTML.
- **The look of a node is a closed set that both outputs can show:** fill, border, corner, shadow, opacity, clip, text style. A
  look outside it is custom drawing, on a canvas. The set does not grow to imitate a drawing feature.
- **The promise is the same layout rules, meaning and behaviour, and not the same pixels.** No test compares a page with the
  desktop pixel by pixel.
- **The browser does the layout.** Measuring text through the page was one of Flutter's costs, and it does not arise. Where a node asks for
  its size, the loader reads all such sizes together, after the patches.
- **It can be reversed.** If U6 shows that nodes and pages do not fit, the software renderer of U8 can draw to a canvas in the
  browser, and layers 1 to 3 do not change.

**No FFI holds here too.** The loader's part is a fixed set of imports of the library's host layer, as `write` and `exit` are in
that plan. An app names no JavaScript, and the interface needs neither `foreign pointer` nor `maxon:dom`.

**Events.** An event becomes a message, and the program is entered by `turn`, as that plan says. Two things follow from the
program answering after the browser has moved on:

- **What the browser must know at once is said beforehand.** The patch or the HTML that creates an element says which events it takes and
  which of the browser's own reactions it stops.
- **The browser owns the text being typed.** A field sends each change with a number, and an answer to an older number does not
  overwrite newer typing. Without this the caret jumps.

| This plan needs of `wasm32-js` | For |
|---|---|
| J1, J2: the target and its loader | anything at all |
| #824: services, `sleep`, `async`, and `turn` | events and background work |
| J4's queue of events in the loader | shared: whichever lands first writes it, and the other uses it |

J3 (calls to JavaScript that a program declares) is not needed, nor are that plan's rulings 1 to 4.

### 8. What a web framework builds on

The framework is another feature, [#1054](https://github.com/maxon-lang/maxon/issues/1054), with a draft plan of its own, [Design-web-framework](Design-web-framework). It can run the same app in two more ways, and mix them with the app in the page:

| Way | Where `update` runs | What goes over the network |
|---|---|---|
| **pages** | on the server, for one request | HTML, links and forms, with no JavaScript |
| **live** | on the server, in a service for each open page | events up, patches down |
| **app** (this plan) | in the browser | nothing of the interface |

This plan keeps these promises to it. Each is a rule of a section above, and is needed here too:

| Promise | Section | Stage |
|---|---|---|
| An app starts at any destination from its path and saved data | 1 | U3 |
| A shell holds every width at once | 2 | U1 |
| Layout and look are closed sets that become CSS | 3, 7 | U4 |
| A link and a form are nodes of their own, and work without a program in the page | 3 | U4 |
| Writing HTML and comparing trees are pure functions on every target | 7 | U4 |
| Identities are the same in every process, and an event names a node and never a message | 3 | U4 |
| The loader does not know where patches come from, and can take over a written page | 7 | U5 |

- **Pages wait for U4 alone, and live needs the loader's part of U5 besides.** Neither runs WebAssembly, so neither waits for #824 by
  itself. The framework's plan decides whether it takes the loader before the rest of U5.
- **It stays out of this plan:** routes that are no destination, sessions, sign-in, protection against forged requests, caching, data
  bases, what a page is for a search engine, and what becomes of a live page when its connection or its server ends.

## Testing

**An app runs with no window, and takes time, input, fonts and window size as arguments. It never reads them from the
system.** Every stage keeps this.

| Layer | How it is tested |
|---|---|
| Flow | a check of every app: each destination is reachable, each task can be left |
| Design system | the shells as text, for each design system, with every width in one snapshot |
| Views | given a state: the layout, and the message that a press gives |
| Layout | the same trees laid out by Maxon and by a headless Chrome, with the test font in both: every box equal within a pixel |
| Web output | HTML and patches as text, with no browser; patching a page gives the same page as building it anew, checked by random walks |
| Renderer | images compared. SIMD equals scalar bit for bit in integer blending. The GPU may differ by a stated tolerance |
| The system | a few tests with a real window, and in a headless Chrome: input methods, clipboard, a change of DPI, a screen reader |

**`TestApp`** drives an app by meaning. It finds a control by role and name in the accessibility tree, as a screen reader does.

- `goTo(destination)` works through the shell, by tab, drawer or sidebar. It fails where the design system leaves a
  destination unreachable, so one test covers every design system.
- **No test sleeps.** The test moves the clock, and can stop an animation halfway. `settle` runs until nothing is pending, and
  fails with the cause if that does not happen within a bound.
- **A random walk** presses, navigates and resizes from a seed. It looks for panics, lost state, clipped text and controls
  that cannot be reached. A failure prints its seed.
- **Checks for every screen:** contrast, size of touch targets, long translated text, right to left, large text.
- Snapshots are text wherever they can be. Images are for the renderer's own tests.

## The shapes

This is the core of a prototype that compiled and ran. Names may still change.

```text
interface DesignSystem
	function navigation(switching Switching, environment Environment) returns Navigation
end 'DesignSystem'

union Node uses M
	text(role String, value String)
	button(name String, message M)
	column(children Array with (Node with M))
end 'Node'

interface App uses D, M
	function switching() returns Switching
	function peers() returns Array with (Peer with D)
	function view(destination D) returns Node with M
	function update(mutates self, consumes message M)
end 'App'
```

- `D` is the app's enum of destinations and `M` its union of messages. Screens of different kinds need no common type: the
  app's `view` is a `match` over its destinations.
- All the state is in the app's record, outside the shell. That is why a resize cannot lose it.
- `TestApp uses A, D, M where A implements App with (D, M)` drives any app.

The prototype presses `7` in a window 390 wide, resizes it to 1024, visits the second calculator and comes back:

```text
iOS: tabBar -> sidebar, pressed=true, display=7
Android: drawer -> fixedDrawer, pressed=true, display=7
```

A second prototype, run later, tried the promises of section 8 on the same calculator. `Node` has a `link` besides, which holds a destination,
and `App` has `path(destination)`. It writes the view as HTML, takes a press by the identity of a node, and picks from a list of widths:

```text
<div><span>7 &lt;b&gt;</span><button name="press" value="n.1">7</button><a href="/scientific">Scientific</a></div>
real=true forged=false
390: drawer, 1024: fixedDrawer
```

The names in the block above are those of the first prototype. `navigation` becomes the list of arrangements of section 2 in U1.

## Stage order

| Done | Stage | What it establishes | Waits on | Needs a ruling |
|---|---|---|---|---|
| [ ] | U1 | A flow and an environment give the shells for every width, for iOS, Android, Windows and Material | SIMD S4, S5 | 1, 2, 3 |
| [ ] | U2 | An app is driven with no window, by meaning and with its own clock | U1, #209 | |
| [ ] | U3 | The vocabulary holds for a mail client and a document editor | U2 | |
| [ ] | U4 | Views have layout, stable identities, focus, forms and animation, and can be written as HTML and patches | U3 | |
| [ ] | U5 | The calculator runs in a browser | U4, J1, J2, #824 | 6 |
| [ ] | U6 | The mail client is a proper web app: addresses, back button, links, typing, screen reader, background work | U5 | |
| [ ] | U7 | The cost of blending is known, on one core and several | SIMD S4, S5 | |
| [ ] | U8 | A display list becomes an image in software, redrawing only what changed | U4, U7 | |
| [ ] | U9 | Text is read, shaped and drawn by Maxon, first for Latin, Greek and Cyrillic | U8 | 4 |
| [ ] | U10 | The calculator runs in a window on Windows, drawn in software | U9, #998 | |
| [ ] | U11 | Input methods, clipboard, menus, file dialogs and a screen reader work on Windows | U10 | |
| [ ] | U12 | The same display list is drawn by D3D12, and moves to software when that fails | U10 | 5 |
| [ ] | U13 | The same on macOS, with Metal | U11, U12 | |
| [ ] | U14 | The same on Linux, over Wayland, in software | U11 | 7 |
| [ ] | U15 | `app`, `destination` and views have syntax, decided from the apps written so far | U10 | its own plan |

- **It lands in parts:** U1 to U3, U4, U5 and U6, U7 to U9, U10 and U11, then U12, U13, U14 and U15 each alone.
- **U5 waits for #824, the largest piece of the other plan.** U7 to U9 need nothing of the web, so they go ahead if U4 is done
  before #824 is. That keeps "web first" without leaving the work idle.
- **The whole plan waits for S1 to S5 of SIMD.** U1 and U7 are its first stages, and can run side by side.
- Arabic, Indic scripts and bidirectional text follow U9 in a plan of their own. Until then right-to-left layout is tested at the
  level of the shell and the layout alone.

## Stages

- **U1.** Section 1 and 2 with the calculator. Shown by: a snapshot for each design system with all its widths; a design system that
  misses a relation refused by the compiler; an app that overrides one choice and keeps the rest.
- **U2.** `TestApp`, the accessibility tree, the clock and the random walk. Shown by: typed digits that survive a resize under
  every design system; a design system broken on purpose, whose unreachable destination fails `goTo`; a failing walk replayed
  from its seed.
- **U3.** The mail client has a list, a detail and composing as a task. The editor has many commands and several documents. Both
  start at any of their destinations from a path. **This stage is a gate:** if either app needs a widget's name in its flow, the vocabulary is wrong and is changed here, before
  anything is drawn.
- **U4.** Section 3, with text measured by a fixed-width test font, and the two functions of section 7. Shown by: layouts as text; the same trees in a
  headless Chrome, with every box equal within a pixel; hostile text that stays text in HTML; a form sent with no JavaScript, whose event finds
  its message; an event refused where its node is gone, or where another
  control has taken its place; 1,000 random steps of patches equal to writing the tree anew; a list of 10,000 rows of which
  one changes, with the count of nodes laid out again; a spring retargeted halfway; focus kept over a resize.
- **U5.** The rest of section 7, the loader first, without addresses and text fields. Shown by: the calculator in Chrome, Firefox and Safari; its app tests
  unchanged; navigation that changes as the browser window is resized, with no turn of the program; the random steps of U4 applied by the loader; a page
  written as HTML that the program takes over.
  Recorded in `docs/benchmarks.md`: the size of the files, and the time from a click to the changed text.
- **U6.** Shown by: a reload and the back button that land on the same message; a link opened in a new tab; fast typing with an
  answer held back by the test, with no letter lost; Japanese typed through an input method; the app used with a screen reader
  alone; a list of 10,000 messages scrolled, with frame times recorded; a service that fetches slowly while the page stays usable. `fetch` is not in either plan, so the test's service only waits.
- **U7.** A benchmark of the row functions at 1080p and 4K, scalar and with SIMD, on one core and in a `parallel` loop, recorded in
  `docs/benchmarks.md`. The aim for scrolling is a frame in under 16 ms at 4K; a starting figure.
- **U8.** The software renderer without text. Shown by: reference images; a redraw of damaged regions equal, bit for bit, to a full
  redraw, checked by random walks; tiles in any order giving the same image.
- **U9.** Steps 1 to 3 of section 5 for simple scripts, with line breaking. Font files come from outside the program, so the reader is
  fuzzed: a broken font is an error and never a panic.
- **U10.** The first use of the desktop's system. It starts with the table of section 6, which decides what the runtime needs. Shown by: the
  calculator used by hand; and a real-window test that types, resizes and closes.
- **U11.** The parts that belong to the system. Shown by: Japanese typed through an input method; the calculator used with Narrator
  alone.
- **U12.** Starts with ruling 5. Shown by: every reference image within the tolerance; the device removed while the app runs, after
  which it continues in software with its state.
- **U13, U14.** The host layer of each system. The reference images and app tests are the same ones, unchanged.
- **U15.** Its own plan, through the `language-change` skill.

Each stage updates `docs/` in its commit. The public API is documented from U1 on.

## Evidence

**Run for this plan:** the prototype of "The shapes", about 200 lines, with the installed compiler, natively on x64-windows. It covers
peers alone, two design systems and two destinations. It has no layout, no drawing and no clock. The second prototype, about 160 lines, on the
same compiler, covers what its output shows and nothing of CSS, forms or patches.

**Read:** the target table (`maxon-bin/backend/targets.tsv`), the runtime's calls of the system, the language reference, and
summaries of the documentation of Declare and Impeller, and the draft of [Design-wasm32-js](Design-wasm32-js).

**Assumed, not verified:** everything in section 6 beyond what its table says; that a Wayland client needs nothing outside its
socket and shared memory; that one batch of patches for each turn is fast enough; that the layout rules can match a browser within a pixel; the 16 ms; that running the whole view after each message is fast enough. Nothing was drawn.

## Risks

- **Size.** Text and accessibility are each large, and each is needed before this is fit for real apps. U1 to U3 are small and
  answer the question that decides whether the idea is right.
- **Two outputs.** The DOM and the renderer must agree on every kind of node, and a feature of one is work in the other. The app
  tests run above both, so they do not see a difference; the page is compared with the desktop by eye and by layout snapshots. This is what Flutter gave up on; section 7 says why the
  position here differs, and U6 tests it.
- **Two layouts.** Maxon's layout must do what browsers do for the chosen rules, and CSS has many corners. The set is small for that reason,
  and U4 compares the two in a real browser.
- **#824 has no plan yet,** and holds up the first real app.
- **A page needs data.** A web app without `fetch` is a toy. It is the first item after the plan for `wasm32-js`, and most real web
  apps wait for it.
- **The imitation ages.** Drawn controls follow the look of each system by hand, and the systems keep changing. `system` controls
  are the way out, and U1 keeps room for them.
- **The process shares its fate with the GPU driver.** This is the price of no FFI. An app could remember that its last start
  ended in the driver, and start in software.
- **Software on a 4K screen** may be too slow even with SIMD. U7 says so early.
- **The clone of a message.** A press copies the message out of the node, so `M` must be copyable. A message that owns a file
  cannot be one. U2 decides whether that limit stays.

## Prior art

- [CAMELEON](https://www.w3.org/TR/mbui-intro/) (2002) has four levels: tasks, abstract, concrete and final interface.
- [SUPPLE](https://kgajos.seas.harvard.edu/papers/supple-iui04.pdf) (2004) searched for the best layout for a device. This plan does not search.
- [Myers, Hudson and Pausch](https://kilthub.cmu.edu/articles/journal_contribution/Past_Present_and_Future_of_User_Interface_Software_Tools/6625166)
  (2000) discuss why such systems did not spread. Only a summary of it was read for this plan.
- SwiftUI's [`sidebarAdaptable`](https://developer.apple.com/documentation/swiftui/tabviewstyle/sidebaradaptable.md) and Compose's
  [`NavigationSuiteScaffold`](https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation) do this for
  navigation, each on its own platforms.
- [Declare](https://davidtemkin.github.io/declarelang/) is the model for layer 3 and shows its apps as DOM elements by default, and Impeller for the GPU half of layer 4.
- Flutter [removed its HTML renderer](https://groups.google.com/g/flutter-announce/c/JqkMe7cPkQo), and points apps that need HTML to
  other frameworks. Its reasons are taken here from a [second-hand account](https://juejin.cn/post/7355011549827121179); the original
  is [flutter/flutter#145954](https://github.com/flutter/flutter/issues/145954), to be read before U5.

## After this plan

1. The web framework of section 8, which can start after U4.
2. iOS and Android, once the compiler has the targets.
3. An MCP server for a running app, so that an agent can use and check the interface it wrote.
4. Vulkan on Linux, if a Maxon program there can come to load a driver.

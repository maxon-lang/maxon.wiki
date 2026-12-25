# A web framework: requests answered with pages made from the flow and views of an app

STATUS: draft, not approved. It waits for the rulings below, and for the UI plan it builds on.

Feature issue: [#1054](https://github.com/maxon-lang/maxon/issues/1054) · Priority: not set

It builds on [Design-ui](Design-ui), section 8 above all. Words such as flow, destination, shell and node are that plan's.

## Goal

An author writes one program for a web site: the data, the screens and how they relate. A screen that is mostly read is a plain
page. A screen that people work in reacts at once. The author picks which for each destination, and writes both the same way.

| Way | Where `update` runs | What goes over the network |
|---|---|---|
| **pages** | on the server, for one request | HTML, links and forms, with no JavaScript |
| **live** | on the server, in a service for each open page | events up, patches down |
| **app** | in the browser, as the UI plan builds it | nothing of the interface |

- **The example:** a notes site. Reading notes and signing in are pages. Editing one with others is live.
- **Done when:** the notes site runs with pages and live screens in one program; it can be read and signed in to with JavaScript off; its
  tests run with no browser and no network; and `docs/` describe the framework.
- **Not the goal:** a database or a mapper of records to tables, a template language, HTTP/2, running over several machines, or `fetch`
  for the app in the browser.
- **Between two designs that both satisfy a stage, take** the one that works with no JavaScript, then the one whose mistake shows
  in a test.

## Rulings

### Decided by the maintainer

| Question | Ruling |
|---|---|
| How do a live page and its server talk? | **WebSockets** (2026-12-24). Events sent down a streamed answer (#538) need less of the server, but `HttpServer` speaks HTTP/1.1, where [browsers open six connections to a site](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events). A few open tabs would use them all up, and the next one would hang. |

### Open

A stage takes the recommendation where no ruling was given. Question 3 is the one decided above.

| # | Question | Recommendation | Needed by |
|---|---|---|---|
| 1 | Where does it live? | **`stdlib/web/`, until packages exist (#36).** It calls nothing of the system, so it could be a package, and moves then. | W1 |
| 2 | How is the way chosen? | **For each destination, by the app, with `pages` as the default.** The framework never picks by itself. | W1 |
| 4 | Who writes the browser's loader, if live comes before U5? | **Live does.** U5 waits for #824 and live does not. The loader applies patches and reports events in both, so U5 then takes it over. | W5 |
| 5 | How long is a live page kept when its connection drops? | **30 seconds,** as a setting. After that it is built anew from its path and the saved data. | W5 |
| 6 | Is signing in with a password part of this? | **Yes, but last.** The library has no function for storing passwords safely, and one is needed first. | W7 |

## Design

### 1. A request

1. The path is read back as a destination. A path that is none gives 404, as a page of the app's own.
2. **`open(visitor, destination)` gives the app's record,** or refuses: not found, not allowed, or sign in first. It runs in the handler, so it
   may wait for a service that has the data.
3. `view` gives the tree, the design system gives the shells, and the UI's writer gives the HTML.

`open` is where rights are checked, once for each request and each live page. **An address is never a right:** a note's number in the path says
which note, and `open` decides whether this visitor may see it.

The framework is an `HttpHandler`. A path outside the flow, such as a feed or a webhook, goes to a handler of the author's own.

### 2. Pages

- **A link is a `GET` and changes nothing.** The types say so: a link holds a destination, and only a button or a form holds a message.
- **A button or a form is a `POST`** to the page's own path. The server calls `open` again, finds the node that the event names, checks that its
  kind and name are still the same, and runs `update`.
- **Then it waits for the work that `update` started,** as `settle` does in a test, up to a deadline.
- **Success answers with a redirect,** so a reload does not send the form twice. A form that was refused answers with the same page, the
  errors beside their fields, and what was typed.

**The app's record lives for one request.** What must last is in the path, in the form or saved. A calculator whose digits are only in its record
cannot be `pages`, and this is easy to miss. So a test of such a destination drops the record after every event (section 7).

### 3. Live

- **The first answer is the same HTML as a page's.** It is there to read before any script runs, and for search engines.
- **Then the loader connects,** and a service for this one page holds the app and its tree. An event is a message to it. After `update`, the two
  trees are compared and the patches sent.
- **Work in the background goes on as in any app:** another service posts a message, and the page changes with nobody touching it.
- **Events and patches are numbered.** After a short break the page says what it has seen, and gets what it missed.
- **After a long break, a deploy or a crash** the page is opened anew from its path. What was being typed is still in the browser, and is sent
  as an event. What was only in the record is lost, and the page says so where a task was open.
- **An idle page costs its record and its tree,** and no green thread. The tree is kept only as far as comparing needs.
- **There is a limit for everything a visitor can cause:** live pages for a session, events in a second, bytes in an event, and messages that wait.

### 4. The ways together

- Moving between destinations of different ways is an ordinary load of a page. Between two live ones it is a patch and a new address.
- A `live` destination with JavaScript off still answers its links and forms as `pages` does. What its record alone held is lost there too, so the
  author says what such a visitor sees: the page, or a note that it needs JavaScript.
- `app` arrives with U6. The server writes the first page, and the program in the browser takes it over.

### 5. Sessions

- **The cookie holds a random number and nothing else.** It is `HttpOnly`, `Secure` and `SameSite=Lax`.
- What belongs to it is behind an interface, `SessionStore`. The framework has one in memory, and an app gives one that lasts.
- Signing in or out changes the number. Signing out ends the live pages of the session.

### 6. Safety

The author should not have to think of these. Each holds without a setting:

| Threat | What stops it |
|---|---|
| script put into a page | text is written as text; links take known schemes; the header allows only the framework's own script and style files, and nothing inline |
| a form sent from another site | a `POST` or a WebSocket is refused unless the browser's own headers (`Sec-Fetch-Site`, else `Origin`) say it comes from this site |
| an action the visitor was never offered | an event names a node of the tree that this visitor gets, never a message |
| a stale page that presses another control | the event carries the kind and name of its node, which must still match |
| a guessed address | `open` checks rights every time |
| a flood of live pages | the limits of section 3 |

### 7. Testing

**`TestSite`** is to this what `TestApp` is to an app. It has no network, takes its clock and random numbers as arguments, and uses the same words:
`goTo`, `press`, `fill`, `text`.

- **It runs a test in each way that the destination can have.** For `pages` it drops the record after every event, so a state that would be lost
  on a real site is lost in the test.
- It can break the connection, hold back a patch, end the server and start it again, and send an event twice.
- It can be two visitors at once.
- A few tests use a real browser: with JavaScript off, with a screen reader, and with a connection that comes and goes.

## What exists

| Needed | Today |
|---|---|
| an HTTP and HTTPS server | `HttpServer`; an idle connection holds no green thread |
| answering after a wait | `HttpExchange.respondLater` |
| cookies | the header names are known; nothing reads or writes a cookie's parts |
| forms | nothing reads a form's body, as far as a quick look showed |
| WebSocket | none, and no way to take a connection over from `HttpServer` |
| random numbers and signing | `Random`, `Hmac` |
| storing passwords | none |
| JSON | `stdlib/text/json`; typed reading and writing is #352 |

## Stage order

| Done | Stage | What it establishes | Waits on | Needs a ruling |
|---|---|---|---|---|
| [ ] | W1 | A request for a destination is answered with a page, and tested with no network | U4 | 1, 2 |
| [ ] | W2 | A form or a button changes something, with JavaScript off, and no other site can send it | W1 | |
| [ ] | W3 | A visitor has a session | W2 | |
| [ ] | W4 | `HttpServer` gives a connection over to a WebSocket | | |
| [ ] | W5 | A destination is live | W3, W4 | 4, 5 |
| [ ] | W6 | One site has pages, live screens and an app in the browser, each taking over from the other | W5, U6 | |
| [ ] | W7 | A visitor signs in with a password | W3 | 6 |

- **W4 needs nothing of the UI** and can be done at any time.
- **U4 is behind U1 to U3, which wait for SIMD.** So this feature waits for SIMD too, although it uses none. Moving U1 off SIMD is the one change
  that would bring it forward, and that is a ruling of the UI plan.
- The feature is done with W1 to W5 and W7. W6 waits for #824 through U6, and may land later.

## Stages

- **W1.** Section 1, the style sheet and pictures served under names that change with their content, a title and a description for each
  destination, and `TestSite`. Shown by: every destination of the notes site read in a browser with JavaScript off; an unknown path; a note that
  the visitor may not see.
- **W2.** Section 2 and the first two rows of section 6. Shown by: a note written with JavaScript off; a reload that writes it once; a refused form
  that keeps what was typed; a form sent from another site refused; a record that holds too much, caught by a test.
- **W3.** Section 5. Shown by: a session that outlives a restart with a store of the app's own; the number changed when the app says who the visitor is; two visitors that see
  their own notes.
- **W4.** Shown by: a public suite of tests for WebSocket servers; a fuzzer over the frames; an idle connection that holds no green thread.
- **W5.** Section 3. Shown by: two people editing one note; a connection broken in the middle of typing with no letter lost; a restart of the server under open
  pages; each limit reached. Recorded in `docs/benchmarks.md`: memory for each idle page, at 10,000 of them, and the time from an event to its patch.
- **W6.** Section 4. Shown by: one site with all three ways; the program in the browser taking over a page while something is being typed.
- **W7.** A function for storing passwords in `stdlib/crypto`, then signing in, with a limit on tries. The function gets a design of its own.

Each stage updates `docs/` in its commit.

## Evidence

**Run:** the second prototype of [Design-ui](Design-ui), which writes a view as HTML, takes a press by the identity of its node, and refuses one that
is not there. **Nothing was served over HTTP for this plan,** and no live page exists.

**Read:** the reference of `HttpServer` and the public names in `stdlib/net/http`.

[`Sec-Fetch-Site`](https://developer.mozilla.org/docs/Web/HTTP/Headers/Sec-Fetch-Site) has been in every main browser since March 2023, by MDN.

**From memory, to be checked in the stage that uses it:** that six connections do not bound WebSockets; what a browser keeps of a form over a reconnect.

## Risks

- **`pages` and `live` are not the same,** and the same code invites the belief that they are. The record that lasts in one and not in the other is the
  sharpest edge. `TestSite` shows it, but only to those who write a test.
- **Every live event is a trip to the server.** It is wrong for drawing, dragging and games, and for a visitor far away. `app` is the answer there, and
  comes last.
- **Memory of live pages** decides how many visitors one machine serves. W5 measures it before anything is promised.
- **A design system on a web site** may look like an app and not like a site. The brand of a site is tokens and custom views; whether that is enough
  shows first in W1.
- **It is a large surface for attackers,** more than anything in `stdlib/` but TLS. Section 6 should be reviewed by someone who did not write it.

## Prior art

- [Phoenix LiveView](https://hexdocs.pm/phoenix_live_view/) is the model for `live`: a process for each page, HTML first, then changes over a socket.
- Rails and Django are the model for `pages`: forms, redirects and sessions that work with no script.

## After this plan

1. Pages kept in a cache, and answers of "not changed".
2. Live pages over several machines.
3. A client for a database, as a feature of its own.
4. Fields that carry files.

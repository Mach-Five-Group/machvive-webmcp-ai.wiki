# Two ways an agent reaches your page

Nearly every WebMCP example demonstrates the same arrangement, and never says it is
one of two. If you are building the other one, the examples quietly mislead — not
because they are wrong, but because the thing they leave out is the thing you need.

This page draws the distinction, then argues that the canonical demo undersells what
the architecture is for.

---

## The external driver

An agent runs **outside** the browser and drives it as a tool. Browser Use,
Playwright, a browser extension, a crawler.

```
agent process  ──drives──>  browser  ──loads──>  your page
```

The page is a **target** it visits. The agent could scrape the DOM instead; WebMCP
simply gives it a better interface than guessing at selectors. It arrives
uninvited, works across sites it has never seen, and leaves.

This is what the examples show, including [webmcp-browser-use](https://github.com/Mach-Five-Group/webmcp-browser-use).

## The embedded assistant

The chat is **on** the page. The model is remote, but there is no browser
automation anywhere — no Playwright, no CDP, no navigation. The agent does not
visit; it is already home.

```
your page ──┬── chat component ──stream──> model endpoint
            └── navigator.modelContext  (tools the chat calls locally)
```

Your application hands its own capabilities to the assistant you shipped inside
it. The implementation details are in
[WebMCP Chat Bridge](./WebMCP-Chat-Bridge); what matters here is that it is a
different shape with different properties.

## How they differ

| | External driver | Embedded assistant |
| --- | --- | --- |
| Who invited the agent | Nobody; it arrived | You did, deliberately |
| What the page is | A target | The host |
| Tool scope | Whatever page it lands on | This application's own capabilities |
| Who writes the agent loop | The framework | You do |
| What WebMCP replaces | DOM scraping and simulated clicks | Nothing — there was no interface before |
| Natural failure | The agent clicks something it should not | The agent calls a tool you exposed |

The last row is the important one. In the first topology you are defending against
an agent; in the second you are equipping one.

## You do not have to choose

The same registry serves both. Tools registered for your embedded assistant are
already visible to an external agent that arrives later, with no extra work.

[machvive.com](https://www.machvive.com/docs/) does exactly this by accident of
good design: it registers `search_docs`, `list_components` and
`get_install_command` for its own purposes, and a Browser Use agent pointed at the
same page finds all three waiting.

Build for the assistant you ship. Get agent-readiness free.

---

## Why `add_to_cart` undersells it

The shopping demo is everywhere because it is instantly legible, not because it is
valuable. An agent adding an item to a cart is barely better than a form.

The demo optimises for recognisability. What it hides is that this architecture has
properties no other tool protocol has — and none of them are about shopping.

### Capability without credentials

The page is already authenticated. A tool call rides that session. The agent never
sees a token, never performs OAuth, never holds anything it could leak.

Compare a server-side tool, which must answer *"who is asking?"* and be given some
way to know. A page-side tool already knows: whoever is logged into this tab, right
now. For anything behind a login, this is often the entire argument.

### The tool surface is application state

`provideContext` replaces the whole toolset, so what the agent can do changes as
the application changes.

`cancel_order` exists only while there is a cancellable order. `approve` appears
only for someone holding that role. `export_report` vanishes when the dataset is
empty.

You are not describing permissions to the model and hoping it respects them. The
model cannot see what it may not do. No other protocol expresses that as naturally,
because no other protocol is re-evaluated on every state change.

### Capability without the data moving

A tool can read IndexedDB, a file the user opened, or a dataset that must never
leave the network — and return an **answer**.

The agent receives a capability, not the contents. `summarise_local_dataset(filters)`
is a fundamentally different proposition from uploading the dataset, and in a
regulated or air-gapped environment it may be the only one available.

### An interface for systems that never got one

Enterprise applications where the web UI is the only interface, and no vendor is
shipping an API. WebMCP turns the UI into an interface without their cooperation.

This is commercially the largest surface, and it is the argument behind
[Business Accelerators](https://machfivemagnet.com/): a conversion page is not
content for a crawler to read, it is functionality for an agent to call.

### Human-in-the-loop by construction

This one only works in the embedded topology, because agent and human share a
surface.

The [magnet bridge](./Magnet-Integration) is built this way: the agent fills in an
enquiry form and opens it; the visitor reviews and submits. The agent cannot
submit, and that is not a limitation to engineer around — it is where consent
lives. An agent that posted someone's email address without them seeing it would
be solving the wrong problem.

In the external topology this pattern is awkward, because there is no human at the
other end. In the embedded one it is the obvious default.

---

## Where to look for the next use case

Most tool surfaces are verbs: create, update, send, delete. That is where the
examples go, and it is the half with the least headroom.

The underexplored half answers a different question:

> **What is true right now, in this session, for this person?**

The model has no way to know that. No amount of context-stuffing substitutes for
asking, because the answer changes between the prompt being written and the tool
being called.

Tools worth prototyping in that direction:

- `current_view()` — what the user is actually looking at, filtered and sorted how
  they left it. The model has been reasoning about a page it cannot see.
- `what_changed_since(timestamp)` — the application knows; the transcript does not.
- `why_is_this_disabled(id)` — the UI already computed the reason. An agent that
  can ask stops guessing at business rules.
- `which_records_match(criteria)` — returns a conclusion over data that never
  crosses the wire.

The pattern underneath: **return conclusions, not contents.** Not `get_document()`
but `which_sections_mention(topic)`. The agent reasons over something it was never
given, which is both cheaper and, where the data is sensitive, the only version
that is permitted at all.

---

## See also

- [WebMCP Chat Bridge](./WebMCP-Chat-Bridge) — implementing the embedded topology
- [Magnet Integration](./Magnet-Integration) — human-in-the-loop in practice
- [webmcp-playground](https://mach-five-group.github.io/webmcp-playground/) — a live page for the external topology
- [webmcp-browser-use](https://github.com/Mach-Five-Group/webmcp-browser-use) — an external driver you can run

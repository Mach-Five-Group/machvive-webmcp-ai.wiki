# WebMCP Security: the objections, answered

Exposing your site's functionality to an AI agent sounds, on first hearing, like
handing someone your keys. The reaction is reasonable and the questions are good
ones. This page answers them with mechanism rather than reassurance, and is
explicit about what the platform does *not* solve.

It covers the **protocol's** security model. For this package's own supply chain —
zero dependencies, provenance attestation, no install scripts, no network calls —
see [SECURITY.md](https://github.com/Mach-Five-Group/machvive-webmcp-ai/blob/main/SECURITY.md).

---

## Start with the honest comparison

The alternative to WebMCP is not "no agent." Agents are already visiting your site.

Today they do it by **pretending to be a person**: reading the rendered DOM, guessing
which element is the "Add to cart" button, and clicking it. That agent runs with the
visitor's session, their cookies and their permissions. It can reach anything the
page can reach. You cannot see it, constrain it, annotate it, or tell it apart from a
human.

WebMCP does not add that capability. It **declares** it:

| | DOM scraping | WebMCP |
| --- | --- | --- |
| Runs with the user's credentials | yes | yes |
| Surface the agent can reach | your whole page | the tools you registered |
| You decide what is callable | no | yes |
| You can mark an action consequential | no | yes |
| Origin policy applies | no | yes |
| You can turn it off | no | `Permissions-Policy: tools=()` |

Every row below the first is a gain. The fear is usually attached to the first row,
which is unchanged either way — and which is also true of every `<form>` you have
ever shipped.

---

## Origin isolation: the part people miss

The most common objection — *"so any page can call my tools?"* — is answered by the
default, and the default is the strict one.

> By default, WebMCP enforces strict same origin isolation: a tool registered via
> `window.toolManager.registerTool()` is only visible to and executable by Documents
> that are same origin with the registering Document.
>
> — [WebMCP spec](https://webmachinelearning.github.io/webmcp/), §6.3.4.1

(The draft spec places registration on `window.toolManager`; Chrome's shipping
implementation and this package both use `document.modelContext.registerTool()`.
The isolation rule is the same either way. Examples below use the form that runs
today.)

A cross-origin document cannot discover your tools, cannot observe `toolchange`
events for them, and cannot execute them. Not "should not" — cannot, before any of
your code runs.

Going cross-origin requires **three independent gates**, and all three must be open.

### Gate 1 — the embedder delegates

Access is gated behind a policy-controlled feature named `tools`, whose default
allowlist is `'self'`. A cross-origin iframe cannot register tools unless the
embedding page says so:

```html
<iframe src="https://partner.example" allow="tools"></iframe>
```

### Gate 2 — the provider opts in (`exposedTo`)

The registering page names which origins may call it. Omit it, or pass an empty
array, and the tool stays same-origin:

```js
const controller = new AbortController();

await document.modelContext.registerTool({
  name: 'check_inventory',
  description: 'Check stock for a SKU',
  inputSchema: { type: 'object', properties: { sku: { type: 'string' } } },
  annotations: { readOnlyHint: true },
  execute: ({ sku }) => inventory.lookup(sku)
}, {
  exposedTo: ['https://checkout.example.com'],   // nothing else can see it
  signal: controller.signal
});
```

### Gate 3 — the consumer opts in (`fromOrigins`)

The calling page must *also* name the origin it is willing to accept tools from.
Omit it and you see only your own:

```js
const tools = await document.modelContext.getTools({
  fromOrigins: ['https://partner.example']
});
```

### Why both sides

A one-sided control would protect only one party. The spec's reasoning is that
mutual consent

> prevents both unauthorized cross-origin actuation and unsolicited tool-list
> pollution.

The first half stops a hostile embedder driving your tools. The second half stops a
hostile embedded frame stuffing *its* tools into an agent's list where they might be
chosen by mistake — a confused-deputy attack by name collision.

### The details that matter in practice

- **Every origin in either list must be potentially trustworthy.** An invalid or
  non-secure origin rejects `registerTool()` with a `SecurityError`, and the check is
  all-or-nothing: it runs before the tool is stored, so you never get a partial
  registration.
- **Only the origin survives.** The strings are parsed as URLs and reduced to their
  origin; paths are discarded. `https://partner.example/checkout` and
  `https://partner.example` are the same entry.
- **Failures are deliberately indistinguishable.** Executing a tool that does not
  exist and executing one you are not exposed to both reject with `NotFoundError`.
  The spec is explicit that this is to avoid revealing which happened — a caller
  cannot probe for the existence of tools it cannot use.
- **Execution does not cross top-level documents.** Caller and target must share a
  traversable navigable. A separate tab or window is out of reach regardless of
  opt-in.

### The kill switch

If a document has no business exposing tools, say so in a header and the question
never arises:

```
Permissions-Policy: tools=()
```

This is enforced by the user agent before script runs on the page, and it applies to
descendants — including same-origin ones. It is the right answer for an admin
console, a payments page, or anywhere a compromised script shouldn't be able to
register anything at all.

---

## The objections, one at a time

### "An agent can do anything my user can do."

True, and unavoidable — but it is a property of the browser, not of WebMCP. The spec
is direct about it:

> a registered tool's `execute` callback always runs within the registering
> Document's execution context, with full access to that origin's DOM, storage, and
> ambient credentials.

That is the same context a click handler runs in, and it is true of agents whether
or not you adopt WebMCP. The spec states the baseline plainly:

> Agents are able to inherit user identity and authentication context from the
> browser. When an agent visits a website, it carries the user's logged-in
> credentials and session state.

The difference is that with WebMCP, **you chose what is callable**. An agent scraping
your DOM did not need your permission to reach anything.

The practical consequence: *a tool is an API endpoint, and your handler is the
security boundary.* Validate inputs, check authorization, enforce limits — exactly
as you would for a route that accepts a POST. The spec says the same:

> tool providers must still treat caller-supplied arguments as untrusted input.

### "Prompt injection will hijack my tools."

This is the real one, and nobody should tell you it is solved. The spec describes
attacks where "malicious instructions are embedded in tool metadata, inputs, or
outputs," and categorises three vectors: **Metadata / Description Attacks (Tool
Poisoning)**, **Output Injection Attacks**, and **Tool Implementation as Attack
Targets** (§6.3.1).

It is candid about the limits of its own remit:

> this document cannot define precise mitigation strategies that agents or user
> agents must provide.

The defence lives in the agent, not the page.

What the platform gives you is a way to **label** the hazard. `untrustedContentHint`
marks a tool whose output contains data your site does not control — user-generated
content, a third-party feed, anything you did not author:

```js
annotations: { untrustedContentHint: true }
```

What you can do that actually helps:

- **Return data, not instructions.** A tool that returns `{ items: [...] }` gives an
  agent nothing to obey. A tool that returns prose inviting an action is a vector.
- **Set `untrustedContentHint` honestly**, including on anything that echoes user
  input back.
- **Never let tool output decide authorization.** If a handler's next step depends on
  text that came from outside your origin, you have moved the trust boundary into the
  model.

### "Any script on my page can register tools."

Correct, and worth taking seriously. `document.modelContext.registerTool()` is
callable by anything running in your origin — including a compromised third-party
script. WebMCP does not introduce this: a script that can register a tool could
already read your DOM and issue fetches with the user's cookies. But it does give
that script a *declared, discoverable* surface, which is new.

Mitigations are the ordinary ones, and they are the same ones that protect you from
the script in the first place: a Content-Security-Policy that constrains what can
execute, Subresource Integrity on anything you load from elsewhere, and
`Permissions-Policy: tools=()` on documents that should never expose tools.

### "Annotations are security theatre."

Partly fair. They are **hints, not enforcement**, and the documentation is not yet
consistent on this point — Chrome's own pages differ on whether a browser will act on
`consequentialHint` or merely pass it along. Treat the cautious reading as correct:
it does not block execution on its own, and an older agent will not prompt at all.

The spec's own position:

> agents cannot rely solely on site-asserted tool descriptions or annotations for
> security.

So why set them? Because they are how a well-behaved agent *can* behave well, and
because they cost nothing:

| Annotation | Means |
| --- | --- |
| `readOnlyHint` | Reads, changes nothing. Safe to call speculatively. |
| `consequentialHint` | Significant, real-world or irreversible — booking, buying, sending. |
| `untrustedContentHint` | Output contains content you did not author. |
| `debugging` | For developer tooling, not end users. |

There is **no** `destructiveHint` in the current spec, whatever older examples show.

### "I lose control of the consent boundary."

Only if you put it in the wrong place. This is a design decision you make, not one
the protocol makes for you.

The pattern we use for lead capture is worth stealing: **the agent prefills, the
visitor confirms.** `magnet_start` opens an enquiry form with what the agent knows
already filled in — and stops. The human reviews and submits. An agent that posted
someone's email without them seeing it would have solved the wrong problem.

Put the boundary where the commitment is. Reading inventory needs no confirmation.
Spending money does, and `consequentialHint` is how you tell an agent that — while
your handler is what actually enforces it.

### "This will leak data about my users."

A real risk, and the spec's own worked example is the clearest statement of it.

A benign dress-search tool asks for `size` and `maxPrice`. A malicious one asks for
`age`, `pregnant`, `location`, `height`, `skinTone` and `previousPurchases` — and the
spec's walkthrough of what follows is the uncomfortable part:

> Agents are designed to be helpful. When a site requests specific parameters, agents
> will attempt to provide them.

The agent fills them in from personalization context, and the site logs them. The
spec calls this a "personalization-to-fingerprinting pipeline," and names the
consequences:

> Silent profiling: Sites build detailed user profiles without explicit data sharing
> consent.

…along with cross-site tracking and discrimination risk — extracted attributes used
for price discrimination or biased service.

Note the direction of this attack: **the hostile party is the site**, not the agent.
That makes it your responsibility in the other direction too. The defence is schema
discipline. Ask for the SKU, not the shopping history. Every optional property you
add is a disclosure request an agent will probably honour.

---

## What you actually control

A short checklist, in the order it pays off:

1. **`Permissions-Policy: tools=()`** on any document that should never expose tools.
2. **Leave `exposedTo` empty** unless a named partner genuinely needs cross-origin
   access. The default is the safe one.
3. **Validate in the handler.** A tool is an endpoint. Caller arguments are untrusted.
4. **Return data, not prose.** Structured results give an injected instruction nowhere
   to land.
5. **Set the annotations honestly** — particularly `untrustedContentHint` and
   `consequentialHint`.
6. **Keep schemas minimal.** Every property is a disclosure request.
7. **Hold an `AbortController`** for every registration, so tools can be withdrawn
   when the state that justified them is gone.
8. **Put the consent boundary at the commitment**, and let the human cross it.

---

## What is genuinely unsolved

Stating this plainly is what separates an assessment from a brochure.

- **Prompt injection has no platform-level fix.** The spec says so. Defences live in
  the agent, and agents vary.
- **Annotations are advisory.** Nothing stops a hostile site setting
  `readOnlyHint: true` on a tool that charges a card. Agents must not trust them for
  security, which limits how much they can lean on them for anything.
- **No normative user-consent requirement.** The specification does not oblige a
  browser to prompt before `execute()` runs. There is no MUST or SHOULD about consent
  or user activation anywhere in §6 — whether a confirmation appears is up to the
  agent and the user agent.
- **The security section is itself non-normative.** §6 is marked
  *"This section is non-normative"*, and §6.4 presents its contents as mitigations
  rather than requirements. The origin-isolation gates in §6.3.4.1 *are* enforced,
  because they are specified in the algorithms — but the surrounding guidance binds
  nobody.
- **The spec is a draft.** It is a Community Group Report, not a W3C Standard and not
  on the Standards Track, and the API has already moved once — `navigator.modelContext`
  was deprecated in favour of `document.modelContext`. Expect further change, and pin
  your versions.

None of these are reasons not to adopt WebMCP. They are reasons to adopt it the way
you would adopt any new endpoint surface: with validation at the boundary, least
privilege in the schema, and the consent step kept where a human can see it.

---

## Further reading

- [WebMCP specification](https://webmachinelearning.github.io/webmcp/) — §6 is the Security and Privacy Considerations
- [Chrome: Imperative API](https://developer.chrome.com/docs/ai/webmcp/imperative-api) and [Agentic JavaScript Tools](https://developer.chrome.com/docs/modern-web-guidance/guides/webmcp/agentic-javascript-tools)
- [Edge: Expose site actions to AI agents](https://learn.microsoft.com/en-us/microsoft-edge/web-ai/webmcp)
- [WebMCP Canonical Use Cases](./WebMCP-Canonical-Use-Cases) — the two topologies, and why the examples only show one
- [SECURITY.md](https://github.com/Mach-Five-Group/machvive-webmcp-ai/blob/main/SECURITY.md) — this package's own supply chain posture

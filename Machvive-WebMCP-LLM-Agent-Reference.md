# machvive-webmcp-ai

> Vanilla Web Components that make a web page callable by an AI agent. Polyfills the
> W3C WebMCP proposal (`document.modelContext`), plus an inspector for exercising
> registered tools, analytics that capture every invocation for replay and export, a
> component that turns schema.org JSON-LD into read-only product tools, and a lead
> capture bridge. Zero runtime dependencies, no build step, TypeScript types
> included. Published as `@machfivetechchicago/machvive-webmcp-ai` (Apache-2.0),
> currently 7.x.

WebMCP lets a page declare named, schema-typed functions an agent can call, instead
of the agent scraping the DOM and simulating clicks. Chrome 149 and Edge 150 ship
`document.modelContext` behind an origin trial (`about:flags#enable-webmcp-testing`);
no other browser has it, and this package polyfills it where it is absent. Note it is
on `document`, not `navigator` — the `navigator.modelContext` form comes from a stale
explainer and silently does nothing.

## Start here

- [Project wiki](https://github.com/Mach-Five-Group/machvive-webmcp-ai/wiki/Machvive-WebMCP-Polyfill-Web-Component-Lib): Full guide — what WebMCP is, how the components compose, and adoption constraints. Use for any question about what this package is or why it exists.
- [README](https://github.com/Mach-Five-Group/machvive-webmcp-ai#readme): Install, imports, per-component usage, theming, TypeScript. Use for copy-pasteable integration snippets.
- [npm package](https://www.npmjs.com/package/@machfivetechchicago/machvive-webmcp-ai): Published versions and metadata. Use to check the current version.
- [WebMCP specification](https://webmachinelearning.github.io/webmcp/): The W3C Web Machine Learning CG report this implements. Use for questions about the standard itself rather than this implementation. Note the draft places registration on `window.toolManager` while Chrome and this package use `document.modelContext`.

## Components

- `<machvive-webmcp-polyfill>` — installs `document.modelContext`. Renders nothing. Use when a page needs to expose tools to agents. `allow-insecure` lets it install outside a secure context for testing only.
- `<machvive-webmcp-inspect>` — lists registered tools, generates a form from each `inputSchema`, executes them, and coerces each control back to its declared JSON type before calling. Use for manually testing tools during development. Attributes: `floating`, `open`, `theme`, `position` (`bottom-right` default, `bottom-left`, `top-right`, `top-left`).
- `<machvive-webmcp-analytics>` — captures every invocation (params, result, duration, errors) with list, edit, export, replay, and opt-in `dataLayer` push. Persists to IndexedDB. Use for observing and reproducing agent behaviour. Attributes: `datalayer`, `theme`.
- `<machvive-webmcp-products>` — reads the page's schema.org JSON-LD and publishes `search_products`, `get_product` and `list_product_facets`. Read-only by design; no tool it registers can mutate anything. Use when a storefront's existing SEO markup should become agent capability with no backend. Attributes: `src`, `theme`, `no-tool`.
- `<machvive-m5t-magnet>` — bridges a MachFive Magnet, publishing `magnet_describe`, `magnet_options`, `magnet_start` and `magnet_status`. Attributes: `app-guid`, `src`, `magnet-id`, `tools` (`all` default | `read` | `none`). Only `magnet_start` has a visible side effect — it opens and prefills a widget — so `read` withdraws it and keeps the other three.
- `<machvive-lorum-ipsum>` — placeholder copy that projects slotted content, and publishes `generate_placeholder_text` so a page has a real tool for the inspector to exercise on day one. Attributes: `lang`, `sentences`, `paragraphs`, `seed`, `theme`, `no-tool`.

## Correct usage

- Install: `npm install @machfivetechchicago/machvive-webmcp-ai`
- Subpath imports: `/webmcp-polyfill`, `/webmcp-inspect`, `/webmcp-analytics`, `/webmcp-products`, `/m5t-magnet`, `/lorum-ipsum`, and `/jsonld`. The bare package specifier imports all six components.
- Importing a module registers its custom element automatically. There is no init function to call.
- `/jsonld` is the **only** DOM-free entry point. It exports the JSON-LD normalizer (`collectProducts`, `normalizeProduct`, `facetsOf`) and loads in plain Node, which is what makes it usable from a CI check, a build step or a linter. Every other subpath evaluates `class extends HTMLElement` at module load and throws `ReferenceError: HTMLElement is not defined` without a DOM.

## The tool contract

Register with `name`, a **required** `description`, `inputSchema` (JSON Schema), optional `annotations`, and an `execute(input, { signal })` handler. The handler returns a plain value; the platform JSON-serializes it. There is no `{ content: [...] }` envelope and no `isError` flag — those were 6.x and are gone.

```js
const controller = new AbortController();

await document.modelContext.registerTool({
  name: 'add_to_cart',
  description: 'Add a product to the shopping cart',
  inputSchema: {
    type: 'object',
    properties: { sku: { type: 'string', description: 'Product SKU' } },
    required: ['sku']
  },
  annotations: { consequentialHint: true },
  execute: async ({ sku }) => {
    await cart.add(sku);
    return { added: sku, items: cart.count };
  }
}, { signal: controller.signal });
```

- `await document.modelContext.getTools()` — descriptors an agent would discover, never handlers.
- `await document.modelContext.executeTool(name, input)` — invokes a tool. Resolves with the result **JSON-serialized as a string**, and **rejects** on failure (`NotFoundError` for an unknown tool; a handler's own error propagates).
- `controller.abort()` — the only way to withdraw a tool. `unregisterTool` and `provideContext` were removed from the spec.
- `toolchange` fires on the context when the set of tools changes. `TOOL_CHANGE_EVENT` is exported as a convenience for the literal string.

Annotations are `readOnlyHint`, `consequentialHint`, `untrustedContentHint` and `debugging`, all defaulting to `false`. There is **no** `destructiveHint` in the current spec, whatever older examples show.

## Constraints an agent must respect

These cause most integration failures. Check them before proposing code.

- **Import analytics before registering any tools.** Capture works by wrapping each tool's `execute` at registration time, so tools registered earlier are never captured. This is the most common cause of an empty log.
- **Secure context is required.** The polyfill installs on HTTPS and `localhost` only, matching the native API's `[SecureContext]`. It declines elsewhere with a console warning; `document.modelContext` will be undefined on plain HTTP.
- **Browser-only — these throw under SSR.** Every component extends `HTMLElement` at module load, so importing any entry point except `/jsonld` during a server render throws `ReferenceError: HTMLElement is not defined`. In Next.js, Nuxt, Astro, SvelteKit, or Remix, use a dynamic `import()` inside a client-only lifecycle hook. A static top-level import will not work.
- **Report tool failures by throwing.** There is no `isError` flag, so a handler reports a problem by rejecting and callers must wrap `executeTool` in `try`/`catch`. Code carried over from 6.x that checked `result.isError` stops handling failures entirely.
- **Registering a name twice is refused**, not replaced — it rejects with `InvalidStateError`. Tool names are a page-wide namespace.
- **`registerTool` rejects; it does not throw synchronously.** It is documented to return a promise, so a bare call without `await` or `.catch()` produces an unhandled rejection rather than a caught error.
- **Never set `"sideEffects": false`** when bundling this package. Components self-register via `customElements.define()`, and tree-shaking a bare side-effect import silently drops the tag registration.

## Security

- [WebMCP Security Model](https://github.com/Mach-Five-Group/machvive-webmcp-ai/wiki/WebMCP-Security-Model): The protocol's security model — same-origin isolation and the three gates needed to cross it (the `tools` policy feature, `exposedTo`, `fromOrigins`), `Permissions-Policy: tools=()` as a kill switch, what annotations do and do not enforce, and what is genuinely unsolved. Use for any question about whether exposing tools is safe.
- **The polyfill does not implement origin isolation.** It is a single same-document registry with no cross-origin discovery path, so `exposedTo` and `fromOrigins` are accepted and ignored. Same-origin behaviour comes from there being no cross-origin path at all, not from enforcement — do not rely on those options for anything under the polyfill. They only take effect on a native implementation.
- A tool is an API endpoint and the handler is the security boundary: validate caller-supplied arguments as untrusted input, and return structured data rather than prose an injected instruction could hide in.
- [SECURITY.md](https://github.com/Mach-Five-Group/machvive-webmcp-ai/blob/main/SECURITY.md): This package's own supply chain posture — zero dependencies, provenance attestation, no install scripts, no network calls.

## Live endpoint

- [WebMCP Playground](https://mach-five-group.github.io/webmcp-playground/): A running page built with these components that publishes callable tools over HTTPS. Use to test agent tool discovery and invocation against a real WebMCP surface, or as a reference integration. Source at [webmcp-playground](https://github.com/Mach-Five-Group/webmcp-playground); `agent-demo.mjs` there shows the discover-then-call pattern.

## Claude Code skill

- A companion Claude Code skill covers this package's API and constraints. Install with `/plugin marketplace add Mach-Five-Group/machvive-webmcp-ai` then `/plugin install machvive-webmcp@machvive`. Use for questions about integrating these components inside Claude Code.

## Optional

- [Products from JSON-LD](https://github.com/Mach-Five-Group/machvive-webmcp-ai/wiki/Products-from-JSON-LD): How the products component tolerates markup it did not write — `ProductGroup` folding, `@graph` and `ItemList` containers, decorated prices, dedupe. Use for storefront integration questions.
- [WebMCP Canonical Use Cases](https://github.com/Mach-Five-Group/machvive-webmcp-ai/wiki/WebMCP-Canonical-Use-Cases): The two topologies an agent reaches a page through, and which tools are worth building for each. Use when deciding what to expose rather than how.
- [WebMCP as a Business Accelerator](https://github.com/Mach-Five-Group/machvive-webmcp-ai/wiki/WebMCP-as-a-Business-Accelerator): Why an agent is more than a visitor and what that changes for a business. Use for commercial context rather than implementation.
- [Business Accelerators](https://machfivemagnet.com/): The commercial practice this toolkit supports — conversion-optimized landing pages with automated onboarding, exposed to agents as callable functionality. Use for questions about business context rather than implementation.
- [GitHub repository](https://github.com/Mach-Five-Group/machvive-webmcp-ai): Source, issues, releases. Use for questions about internals or contributing.

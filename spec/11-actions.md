# JTOX Actions & State

Version: 1.2.0-draft

<!-- 1.2.0-draft (C30): added §3.4 Query Actions (query.set/toggle/setPage/clear) — Tier-1 local
     verbs (no lifecycle) that mutate the visitor's `query.*` selections for a browsable datasource;
     renumbered the former §3.4/§3.5/§3.6 (Form/Platform-Specific/Script Handlers) to §3.5/§3.6/§3.7.
     Placed `query.*` in the §4.5 `attributes.action` precedence list (alongside `state.*`) and
     added the §8 renderer requirements for it. Implements R28C §13 QD7/QD10 — query.* is
     explicitly a Tier-1 local mutation, NOT an action handle (no lifecycle, unlike §4.5). -->
<!-- 1.1.0-draft (C29): added §4.5 Action Handles & Lifecycle — the node-level `actions` declaration
     block (twin of `state`), the `actions.*` read scope (.status/.result/.error), the async action
     lifecycle (idle→pending→success|error), and the `attributes.action` resolution precedence.
     Corrected §5's flow note: the platform exposes the outcome as STATE (an action handle); the
     THEME renders feedback — the platform never injects UI. See R28B §11 / COSMOS-C29. -->

---

## 1. Overview

JTOX is declarative — templates describe structure and intent, not behavior. The action
system is how templates express interactive intent without prescribing implementation.

An action says "the user wants to do this." The renderer decides how to make it happen.

This document defines:
- The action model (how templates declare interactive intent)
- Namespaced action identifiers (standard and platform-specific)
- Local component state (client-side UI state managed by the renderer)
- The `state` binding scope

---

## 2. The Action Model

Interactive elements declare actions via `attributes`:

```json
{
  "type": "button",
  "attributes": {
    "action": "navigate",
    "payload": { "href": "/products" }
  },
  "children": [{ "type": "text", "content": "Shop Now" }]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `action` | Yes | string | Action identifier (dot-notation namespace) |
| `payload` | No | object | Data associated with the action. Values can be literals or `$bind` objects. |
| `trigger` | No | string | When the action fires. Defaults to `"click"`. See Section 2.1. |

The renderer maps action identifiers to platform-specific behavior. A React renderer
might dispatch to a state manager. A server-side renderer might generate a form submission.
JTOX defines the intent; the renderer defines the mechanism.

### 2.1 Action Triggers

By default, actions fire on `click` (user clicks or taps the element). The `trigger`
property overrides this with a different semantic event:

```json
{
  "type": "select",
  "attributes": {
    "action": "state.set",
    "payload": { "key": "selectedSize", "value": { "$bind": "self.value" } },
    "trigger": "change",
    "options": [
      { "label": "Small", "value": "s" },
      { "label": "Medium", "value": "m" },
      { "label": "Large", "value": "l" }
    ]
  }
}
```

#### Standard Triggers

| Trigger | Meaning | Common Elements | Renderer Mapping (Web) |
|---|---|---|---|
| `"click"` | User clicks or taps (default) | button, link, container, image | `onClick` |
| `"change"` | Element value changes | select, input | `onChange` |
| `"submit"` | Form is submitted | form | `onSubmit` |
| `"mount"` | Element enters the page | any | `useEffect` on mount |
| `"hover"` | User hovers over element | any | `onMouseEnter` |
| `"blur"` | Element loses focus | input, select, textarea | `onBlur` |

Triggers are semantic — they describe the user intent, not the DOM event. A `"change"`
trigger on a `select` means "the user picked a different option." The renderer maps it
to the appropriate platform event (`onChange` in React, `change` event in vanilla JS,
value observer in native mobile).

#### Rules

- If `trigger` is omitted, the action fires on `"click"`
- If `trigger` is an unknown value, the renderer SHOULD ignore the action and log a warning
- `"mount"` fires once when the element first renders — useful for analytics tracking,
  lazy data loading, or initial state setup
- `"hover"` is a hint — touch devices may not support hover. Renderers SHOULD provide
  a fallback (e.g., treat as click on mobile) or ignore gracefully
- `"submit"` on a `form` element prevents the default browser form submission and
  fires the action instead

#### The `self` Binding

When `trigger` is `"change"`, the element's current value is available via `self.value`
in the payload. This is a special binding that resolves to the element's runtime value:

```json
{
  "type": "input",
  "attributes": {
    "inputType": "search",
    "placeholder": "Search products...",
    "action": "state.set",
    "payload": { "key": "searchQuery", "value": { "$bind": "self.value" } },
    "trigger": "change"
  }
}
```

`self.value` is only meaningful with `"change"` and `"blur"` triggers on form elements
(`input`, `select`, `textarea`). On other elements or triggers, `self.value` resolves
to `null`.

#### Examples

**Variant selector that updates displayed price:**

```json
{
  "type": "select",
  "attributes": {
    "action": "state.set",
    "payload": { "key": "selectedVariant", "value": { "$bind": "self.value" } },
    "trigger": "change",
    "options": { "$bind": "props.product.variants" }
  }
}
```

**Analytics tracking on section view:**

```json
{
  "type": "container",
  "styles": ["hero-section"],
  "attributes": {
    "action": "analytics.track",
    "payload": { "event": "section_view", "section": "hero" },
    "trigger": "mount"
  },
  "children": [...]
}
```

**Image preview on hover:**

```json
{
  "type": "image",
  "attributes": {
    "src": { "$bind": "scope.product.thumbnail" },
    "alt": { "$bind": "scope.product.title" },
    "action": "state.set",
    "payload": { "key": "previewImage", "value": { "$bind": "scope.product.image_full" } },
    "trigger": "hover"
  }
}
```

### Which Elements Support Actions

Actions can be declared on any element via `attributes.action`. In practice, actions
are most common on:
- `button` — click actions
- `link` — navigation (though `link` also has `href` for simple navigation)
- `form` — form submission (`trigger: "submit"`)
- `input`, `select`, `textarea` — value change actions (`trigger: "change"`)
- `container`, `image` — mount/hover actions

---

## 3. Action Namespaces

Actions use dot-notation namespaces to organize intent by domain. The JTOX spec defines
standard namespaces. Platforms add their own.

### 3.1 Navigation

| Action | Payload | Description |
|---|---|---|
| `navigate` | `{ href, target? }` | Navigate to a URL |

```json
{
  "type": "button",
  "attributes": {
    "action": "navigate",
    "payload": {
      "href": { "$bind": "props.product.url" },
      "target": "_blank"
    }
  }
}
```

`target` is optional. Values follow web conventions: `_self` (default), `_blank`.
Non-web renderers interpret `target` as appropriate for their platform.

### 3.2 State Actions

State actions modify local component state (see Section 4).

| Action | Payload | Description |
|---|---|---|
| `state.set` | `{ key, value }` | Set a state variable to a specific value |
| `state.toggle` | `{ key }` | Toggle a boolean state variable |
| `state.increment` | `{ key, min?, max?, step? }` | Increment a numeric state variable |
| `state.decrement` | `{ key, min?, max?, step? }` | Decrement a numeric state variable |

```json
{
  "type": "button",
  "attributes": {
    "action": "state.increment",
    "payload": { "key": "quantity", "max": 99, "step": 1 }
  },
  "children": [{ "type": "text", "content": "+" }]
}
```

Rules:
- `key` MUST reference a state variable declared on an ancestor node
- `step` defaults to `1` for increment/decrement
- If `min` or `max` is specified, the value is clamped (not wrapped)
- `state.toggle` only works on boolean state variables
- `state.set` can set any type — the `value` in the payload becomes the new state value

### 3.3 UI Actions

UI actions control visibility of overlays, drawers, modals, and similar UI elements.

| Action | Payload | Description |
|---|---|---|
| `ui.open` | `{ target, data? }` | Open a named UI element |
| `ui.close` | `{ target }` | Close a named UI element |
| `ui.toggle` | `{ target }` | Toggle a named UI element |

```json
{
  "type": "button",
  "attributes": {
    "action": "ui.open",
    "payload": { "target": "mobile-menu" }
  },
  "children": [{ "type": "text", "content": "Menu" }]
}
```

`target` is a string identifier that matches an overlay's `meta.id` (see
[Overlays](13-overlays.md)). The renderer maps it to the corresponding overlay and
manages its visibility.

`data` is an optional object passed to the overlay as `props`. Values can be literals
or `$bind` objects — they are resolved when the action fires. See
[Overlays §3.1](13-overlays.md) for details.

### 3.4 Query Actions

Query actions mutate the visitor's live query selections for a `browsable` datasource (see
[Settings §3 "browsable"](07-settings.md)) — the same filters/sort/page/search values read
through the `query.*` binding scope (see [Bindings §3 "Query Scope"](03-bindings.md)). They
are **Tier-1 local** actions: no lifecycle, no action handle (contrast §4.5 below, which is
for asynchronous *operations* like `cart.add`). Changing a filter is not an operation — it is
a page-global, platform-resolved state change, the twin of `state.*` but URL-backed instead
of node-scoped.

| Action | Payload | Description |
|---|---|---|
| `query.set` | `{ key, value }` | Set a query selection to a specific value (a single-select facet, a sort field, or a search term) |
| `query.toggle` | `{ key, value }` | Toggle a value within a multi-select query selection (e.g. a tag facet where more than one value may be active) |
| `query.setPage` | `{ page }` | Navigate to a specific page of the current query's results |
| `query.clear` | `{ key? }` | Clear one query selection (`key` given) or all of them (`key` omitted) |

```json
{
  "type": "button",
  "attributes": {
    "action": "query.toggle",
    "payload": { "key": "tags", "value": { "$bind": "scope.tag.value" } }
  },
  "children": [{ "type": "text", "content": { "$bind": "scope.tag.label" } }]
}
```

Rules:
- `key` MUST reference a facet, sort field, or search key the datasource declares via
  `browsable` (see [Settings §3](07-settings.md)) — a `query.*` action on an undeclared key
  is a no-op (bounded queries; see the JTOX conceptual-boundary protocol)
- `value` MUST be one of the facet's declared allowed values (an enum member, or within a
  declared range) — the renderer MUST NOT forward an out-of-range or undeclared value
- `page` in `query.setPage` MUST be clamped to `1..total_pages` (not wrapped)
- `query.toggle` is valid only on a facet declared multi-select; on a single-select facet,
  use `query.set`
- The renderer resolves a `query.*` action into a URL change (so the query state is
  shareable/bookmarkable and survives a reload) and triggers a **platform re-resolution** of
  the affected datasource — never a client-side recompute. The theme never manipulates the
  URL directly.
- `query.*` actions are page-global: firing one on a control in one template can change what
  every template reading `query.*` (or the datasource it drives) renders — unlike `state.*`,
  which is scoped to the declaring node and its descendants

### 3.5 Form Actions

| Action | Payload | Description |
|---|---|---|
| `form.submit` | `{ formId? }` | Submit a form |
| `form.reset` | `{ formId? }` | Reset form fields to defaults |

```json
{
  "type": "button",
  "attributes": {
    "action": "form.submit",
    "payload": { "formId": "contact-form" }
  },
  "children": [{ "type": "text", "content": "Send Message" }]
}
```

If `formId` is omitted, the action targets the nearest ancestor `form` node.

### 3.6 Platform-Specific Actions

Platforms define their own action namespaces for domain-specific behavior. These are
NOT part of the JTOX spec — they are renderer extensions.

Examples of platform-specific namespaces:

| Namespace | Example Actions | Platform |
|---|---|---|
| `cart.*` | `cart.add`, `cart.remove`, `cart.update` | E-commerce platforms |
| `wishlist.*` | `wishlist.add`, `wishlist.remove` | E-commerce platforms |
| `auth.*` | `auth.login`, `auth.logout` | Platforms with authentication |
| `analytics.*` | `analytics.track` | Platforms with analytics |

```json
{
  "type": "button",
  "attributes": {
    "action": "cart.add",
    "payload": {
      "productId": { "$bind": "props.product.id" },
      "variantId": { "$bind": "props.selectedVariant.id" },
      "quantity": { "$bind": "state.quantity" }
    }
  },
  "styles": ["primary"],
  "children": [{ "type": "text", "content": "Add to Cart" }]
}
```

Renderers MUST handle unknown actions gracefully — the element renders but the action
does nothing. Renderers SHOULD log a warning for unknown actions in development mode.

Renderers SHOULD document their supported platform-specific actions in their renderer
metadata (see 09-renderer-contract.md, Section 6).

### 3.7 Script Handlers

Templates with scripts can define custom handler functions. These are invoked via the
`handler` action namespace:

```json
{
  "type": "button",
  "attributes": {
    "action": "handler.onSelect",
    "payload": { "args": ["option-a"] }
  },
  "children": [{ "type": "text", "content": "Select A" }]
}
```

The `payload.args` array is passed as positional arguments to the handler function.
See [Scripts §5](12-scripts.md) for the full handler specification.

---

## 4. Local Component State

State is client-side UI state managed by the renderer. It enables interactive patterns
like quantity selectors, tabs, accordions, and toggles — without custom JavaScript.

### 4.1 Declaring State

Any element node can declare local state via the `state` property:

```json
{
  "type": "container",
  "state": {
    "quantity": { "type": "number", "default": 1 },
    "expanded": { "type": "boolean", "default": false }
  },
  "children": [...]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `type` | Yes | string | `"string"`, `"number"`, `"boolean"` |
| `default` | Yes | any | Initial value (must match declared type) |

### 4.2 State Scope

State variables are available via the `state` binding scope:

```json
{ "$bind": "state.quantity" }
{ "$bind": "state.expanded" }
```

State is scoped to the declaring node and all its descendants. A child node can read
and modify state declared by any ancestor. Sibling nodes that are not descendants of
the declaring node cannot access the state.

```
container (declares state.quantity)
  ├── button (can read/modify state.quantity) ✓
  ├── text (can read state.quantity) ✓
  └── container
        └── text (can read state.quantity) ✓

sibling-container (CANNOT access state.quantity) ✗
```

### 4.3 State Shadowing

If a descendant declares a state variable with the same name as an ancestor's state,
the descendant's state shadows the ancestor's within its subtree:

```json
{
  "type": "container",
  "state": { "active": { "type": "boolean", "default": false } },
  "children": [
    {
      "type": "text",
      "content": { "$bind": "state.active" }
    },
    {
      "type": "container",
      "state": { "active": { "type": "boolean", "default": true } },
      "children": [
        {
          "type": "text",
          "content": { "$bind": "state.active" }
        }
      ]
    }
  ]
}
```

The outer text reads the outer `active` (false). The inner text reads the inner
`active` (true). This follows standard lexical scoping rules.

### 4.4 State Types

| Type | Default Value | Valid `state.*` Actions |
|---|---|---|
| `"string"` | `""` | `state.set` |
| `"number"` | `0` | `state.set`, `state.increment`, `state.decrement` |
| `"boolean"` | `false` | `state.set`, `state.toggle` |

State types are intentionally limited. State is for simple UI toggles and counters,
not for complex data management. Complex state belongs in the platform's data layer
(props, context) or in scripted components (platform-specific).

---

## 4.5 Action Handles & Lifecycle

Where `state` (§4) is local UI state the *theme* writes, an **action handle** is a declared handle
whose lifecycle the *platform* writes. It is the twin of the `state` block — declared on a program
root, read through a binding scope, seeded per instance — but platform-mutable, not theme-mutable.
Handles are how a theme *observes* an asynchronous platform action (add-to-cart, sign-in, save) so
it can render pending / success / error feedback itself.

> **Principle.** The platform provides *state*, never UI. It writes only `status`/`result`/`error`.
> The theme decides what each state looks like. There are no platform-injected spinners or toasts.

### Declaring handles

A root node (`section`/`overlay`/`page`/`component`) declares handles in an `actions` block:

```json
{
  "type": "section",
  "actions": {
    "save": { "op": "account.updateProfile" }
  },
  "children": [ ... ]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `op` | Yes | string \| `$bind` | The platform verb this handle invokes (§3.6). A literal (`"cart.update"`), or a `$bind` for a reusable component that receives its verb as a prop (e.g. `{ "$bind": "props.onRemove" }`), resolved per instance. |

Like `state`, an `actions` block is declared at the program root; each section and each component
instance gets its **own** handles (fresh per instance — a component rendered once per `each` row
has independent handles).

### Firing a handle

A control fires a handle by naming it in `attributes.action`:

```json
{ "type": "button", "attributes": { "action": "save", "payload": { "...": "..." } } }
```

`attributes.action` resolves in this precedence:

1. **A declared handle name** → an observable async action: the renderer sets the handle to
   `pending`, invokes the handle's `op` with the resolved `payload`, then writes `success`/`error`.
2. **A `state.*` action** (§3.2) or a **`query.*` action** (§3.4) → local/page-global mutation,
   no lifecycle.
3. **Any other verb** (`cart.add`, `ui.open`, `navigate`, `handler.*`, …) → fired as today
   (fire-and-forget; no observable lifecycle).

A raw verb stays a one-liner; declare a handle only when you want to render its status.

### Reading a handle — the `actions.*` scope

| Path | Type | Description |
|---|---|---|
| `actions.<name>.status` | string | `idle` → `pending` → `success` \| `error`. Re-invoking resets to `pending` (clearing prior `result`/`error`). |
| `actions.<name>.result` | any | The operation's result on success (its result contract). |
| `actions.<name>.error` | object \| null | `{ message, code? }` on failure; `null` otherwise. |

```json
{
  "type": "conditional",
  "test": { "$bind": "actions.save.status" }, "operator": "eq", "value": "pending",
  "children": [{ "type": "text", "content": { "$bind": "i18n.common.saving" } }]
}
```

```json
{
  "type": "conditional",
  "test": { "$bind": "actions.save.status" }, "operator": "eq", "value": "error",
  "children": [{ "type": "text", "content": { "$bind": "actions.save.error.message" } }]
}
```

### Lifecycle

```
idle ──fire──▶ pending ──▶ success   (result set; affected resource refetched by the platform)
                     └───▶ error      (error set; the theme renders the message)
re-fire from success/error ──▶ pending (result/error cleared)
```

The platform owns the transitions and any resource refresh; the theme owns every rendered
affordance. SSR seeds every handle to `idle`; handles activate on client hydration (§9).

### State vs. query vs. handle — at a glance

| | `state` (§4) | `query` (§3.4) | `actions` (§4.5) |
|---|---|---|---|
| Declared on | a node | nothing — declared on the **datasource setting** via `browsable` (see [Settings §3](07-settings.md)) | a program root |
| Written by | the theme (via `state.*`) | the visitor, via `query.*` actions; resolved by the **platform** into a URL | the **platform** (the action lifecycle) |
| Read via | `state.*` | `query.*` | `actions.*` (`.status`/`.result`/`.error`) |
| Scope | the declaring node + descendants | page-global (URL-backed) | the declaring instance |
| Has a lifecycle? | No | **No** — Tier-1, same as `state.*` | **Yes** — `idle→pending→success\|error` |
| Purpose | local UI toggles/counters | filter/sort/paginate/search a browsable datasource | observe an async platform operation |

Both `state` and `query` are **Tier-1 local** (no lifecycle, no handle) — they differ only in
scope and who ultimately resolves the value (the renderer, in-memory, for `state`; the platform,
via the URL and a re-fetch, for `query`). Only `actions` (Tier-2, asynchronous *operations*)
carries a lifecycle.

Platform verbs and their payload/result contracts are renderer-defined (§3.6); an AppAstra
renderer publishes them in an operation registry (see the AppAstra THEME_SPEC).

---

## 5. Complete Example: Quantity Selector with Add to Cart

This example combines state, state actions, and a platform-specific action:

```json
{
  "type": "container",
  "styles": ["product-actions"],
  "state": {
    "quantity": { "type": "number", "default": 1 }
  },
  "children": [
    {
      "type": "container",
      "styles": ["quantity-selector"],
      "children": [
        {
          "type": "button",
          "styles": ["qty-btn"],
          "attributes": {
            "action": "state.decrement",
            "payload": { "key": "quantity", "min": 1 }
          },
          "children": [{ "type": "text", "content": "−" }]
        },
        {
          "type": "text",
          "content": { "$bind": "state.quantity" }
        },
        {
          "type": "button",
          "styles": ["qty-btn"],
          "attributes": {
            "action": "state.increment",
            "payload": { "key": "quantity", "max": 99 }
          },
          "children": [{ "type": "text", "content": "+" }]
        }
      ]
    },
    {
      "type": "button",
      "styles": ["primary", "add-to-cart"],
      "attributes": {
        "action": "cart.add",
        "payload": {
          "productId": { "$bind": "props.product.id" },
          "quantity": { "$bind": "state.quantity" }
        }
      },
      "children": [{ "type": "text", "content": "Add to Cart" }]
    }
  ]
}
```

### Interaction Flow

```
1. Page loads → state.quantity = 1 (default)
2. User clicks "+" → state.increment { key: "quantity", max: 99 }
   → Renderer updates state.quantity to 2
   → Text node re-renders showing "2"
3. User clicks "+" again → state.quantity becomes 3
4. User clicks "Add to Cart" → cart.add { productId: "abc", quantity: 3 }
   → Renderer invokes the platform operation for this verb
   → The platform performs it and exposes the outcome as STATE — an action handle's
     status/result/error (§4.5). The THEME renders any pending/success/error UI;
     the platform never injects UI of its own.
```

---

## 6. Complete Example: Accordion

```json
{
  "type": "each",
  "source": { "$bind": "settings.items" },
  "as": "item",
  "children": [
    {
      "type": "container",
      "styles": ["accordion-item"],
      "state": {
        "open": { "type": "boolean", "default": false }
      },
      "children": [
        {
          "type": "button",
          "styles": ["accordion-header"],
          "attributes": {
            "action": "state.toggle",
            "payload": { "key": "open" }
          },
          "children": [
            { "type": "text", "content": { "$bind": "scope.item.title" } }
          ]
        },
        {
          "type": "conditional",
          "test": { "$bind": "state.open" },
          "children": [
            {
              "type": "container",
              "styles": ["accordion-body"],
              "children": [
                { "type": "text", "content": { "$bind": "scope.item.body" } }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

Each accordion item has its own `state.open` because the `state` declaration is inside
the `each` loop — each iteration creates a new state scope.

---

## 7. Complete Example: Tab Navigation

```json
{
  "type": "container",
  "styles": ["tabs"],
  "state": {
    "activeTab": { "type": "number", "default": 0 }
  },
  "children": [
    {
      "type": "container",
      "styles": ["tab-headers"],
      "children": [
        {
          "type": "each",
          "source": { "$bind": "settings.tabs" },
          "as": "tab",
          "children": [
            {
              "type": "button",
              "styles": ["tab-header"],
              "attributes": {
                "action": "state.set",
                "payload": {
                  "key": "activeTab",
                  "value": { "$bind": "scope.$index" }
                }
              },
              "children": [
                { "type": "text", "content": { "$bind": "scope.tab.label" } }
              ]
            }
          ]
        }
      ]
    },
    {
      "type": "each",
      "source": { "$bind": "settings.tabs" },
      "as": "tab",
      "children": [
        {
          "type": "conditional",
          "test": { "$bind": "scope.$index" },
          "operator": "eq",
          "value": { "$bind": "state.activeTab" },
          "children": [
            {
              "type": "container",
              "styles": ["tab-panel"],
              "children": [
                { "type": "text", "content": { "$bind": "scope.tab.content" } }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

---

## 8. Renderer Requirements for Actions & State

### MUST

1. Support the `state` property on element nodes
2. Maintain state values with correct scoping (declaring node + descendants)
3. Handle `state.set`, `state.toggle`, `state.increment`, `state.decrement` actions
4. Resolve `state.*` bindings against the nearest ancestor's state declaration
5. Re-render affected nodes when state changes
6. Handle unknown actions gracefully (ignore, don't crash)
7. Support the `trigger` property on action attributes
8. Default to `"click"` trigger when `trigger` is omitted
9. Resolve `self.value` bindings for `"change"` and `"blur"` triggers on form elements
10. Handle `query.set`, `query.toggle`, `query.setPage`, `query.clear` actions (§3.4) by
    resolving them into a URL change and a platform re-resolution of the affected `browsable`
    datasource — reject a `key`/`value` not declared by that datasource's exposed facets/sorts
11. Resolve `query.*` bindings against the current request's/page's query state (server-initial;
    re-resolved on the client after a `query.*` action, without a full page reload)
12. Re-render every node bound to `query.*` — and the datasource(s) it drives — when the query
    state changes

### SHOULD

1. Support `navigate`, `ui.open`, `ui.close`, `ui.toggle`, `form.submit`, `form.reset`
2. Clamp `state.increment`/`state.decrement` to `min`/`max` when specified
3. Log warnings for actions targeting undeclared state keys
4. Document supported platform-specific action namespaces in renderer metadata
5. Support all standard triggers: `click`, `change`, `submit`, `mount`, `hover`, `blur`
6. Provide graceful fallback for `hover` on touch devices
7. Clamp `query.setPage`'s `page` to `1..total_pages` rather than rejecting an out-of-range value outright
8. Represent `query.*` state in the URL such that a shared/bookmarked link reproduces the same result set on reload

### MAY

1. Define additional action namespaces (e.g., `cart.*`, `wishlist.*`)
2. Implement action chaining (multiple actions from one interaction)
3. Implement action feedback (loading states, success/error indicators)
4. Optimize state updates (batching, memoization)

---

## 9. SSR Considerations

State is a client-side concept. On the server:

- State variables resolve to their `default` values
- State actions are inert (buttons render but don't trigger actions)
- `conditional` nodes that test `state.*` evaluate against defaults

This means the server-rendered output shows the initial state. Client-side hydration
activates the state system and makes actions functional.

Theme authors should design templates so the default state produces a sensible initial
render. For example, an accordion with `state.open` defaulting to `false` renders all
panels collapsed — the server output is valid and usable.

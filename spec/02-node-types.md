# JTOX Node Types

Version: 1.2.0-draft

<!-- 1.2.0-draft (C29): §9 documents the root-level `actions` declaration block (platform-written
     action handles) alongside the theme-written `state` block. See Actions & State §4.5. -->
<!-- (C30, no version bump): §9 gained a short "Query State" clarification — verified that
     `query.*` (R28C §13) needs NO node-level declaration block (it is page-global + URL-sourced,
     unlike `state`/`actions`); added a cross-reference only, no new capability. See COSMOS-PLAN-C30
     Phase 1 task 8 / decision D-B. -->

---

## 1. Overview

Every object in a JTOX tree is a **node**. Every node MUST have a `type` field. Nodes are
organized into five categories:

| Category | Purpose | Types |
|---|---|---|
| **Element** | Visible UI elements | `container`, `heading`, `paragraph`, `span`, `link`, `button`, `image`, `video`, `icon`, `list`, `listItem`, `table`, `tableRow`, `tableCell`, `form`, `input`, `select`, `textarea`, `label`, `nav`, `main`, `aside`, `article`, `figure`, `figCaption`, `separator`, `richtext` |
| **Text** | Text content with formatting | `text` |
| **Reference** | Includes another template | `component` (with `$ref`) |
| **Structural** | Named regions within a parent | `block` |
| **Control** | Rendering flow control | `each`, `conditional`, `slot` |
| **Root** | Top-level structural units | `section`, `component`, `page`, `header`, `footer`, `layout`, `overlay`, `fragment` |

A renderer MUST support all node types in the spec version it claims to implement.

---

## 2. Common Node Properties

These properties are available on ALL node types (except where noted):

```json
{
  "type": "string (required)",
  "meta": {
    "id": "string — unique identifier within the document",
    "name": "string — human-readable name (for tooling/editors)",
    "description": "string — purpose description (for tooling/editors)"
  },
  "styles": ["array of style identifiers"],
  "attributes": { "key-value pairs — platform-specific attributes" },
  "children": ["array of child nodes"]
}
```

| Property | Required | Description |
|---|---|---|
| `type` | Yes | The node type. Must be one of the defined types. |
| `meta` | No | Metadata for tooling. Renderers MAY ignore this. |
| `styles` | No | Array of style identifier strings. See [Styles](04-styles.md). |
| `attributes` | No | Key-value pairs passed to the rendered element. Values can be literals or `$bind` objects. |
| `children` | No | Ordered array of child nodes. Not all types accept children (see per-type docs). |

---

## 3. Element Nodes

Element nodes render visible UI elements. They map to platform-specific elements at render
time (e.g., `container` → `<div>` on web, `View` on React Native).

### 3.1 Structural Elements

#### `container`

A generic grouping element. The most common structural node.

```json
{
  "type": "container",
  "styles": ["card", "elevated"],
  "children": [...]
}
```

**Web mapping:** `<div>` (default), or `<section>`, `<article>`, etc. via `tag` override.
**Accepts children:** Yes.

#### `nav`

A navigation region.

```json
{
  "type": "nav",
  "styles": ["main-nav"],
  "children": [...]
}
```

**Web mapping:** `<nav>`
**Accepts children:** Yes.

#### `main`

The primary content area of a page.

```json
{
  "type": "main",
  "children": [...]
}
```

**Web mapping:** `<main>`
**Accepts children:** Yes.

#### `aside`

Supplementary content (sidebars, callouts).

```json
{
  "type": "aside",
  "children": [...]
}
```

**Web mapping:** `<aside>`
**Accepts children:** Yes.

#### `article`

A self-contained piece of content.

```json
{
  "type": "article",
  "children": [...]
}
```

**Web mapping:** `<article>`
**Accepts children:** Yes.

#### `figure` / `figCaption`

A figure with optional caption.

```json
{
  "type": "figure",
  "children": [
    { "type": "image", "attributes": { "src": "photo.jpg", "alt": "A photo" } },
    { "type": "figCaption", "children": [{ "type": "text", "content": "Photo caption" }] }
  ]
}
```

**Web mapping:** `<figure>` / `<figcaption>`
**Accepts children:** Yes.

#### `separator`

A thematic break or visual divider.

```json
{ "type": "separator" }
```

**Web mapping:** `<hr>`
**Accepts children:** No.

#### `fragment`

An invisible grouping node. Renders its children without a wrapping element.

```json
{
  "type": "fragment",
  "children": [...]
}
```

**Web mapping:** React Fragment / no wrapper.
**Accepts children:** Yes.

### 3.2 Text Elements

#### `heading`

A heading with a level (1-6).

```json
{
  "type": "heading",
  "level": 2,
  "children": [
    { "type": "text", "content": "About Us" }
  ]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `level` | Yes | `1-6` | Heading level. 1 is the highest. |

**Web mapping:** `<h1>` through `<h6>` based on `level`.
**Accepts children:** Yes (text nodes and inline elements).

#### `paragraph`

A block of text.

```json
{
  "type": "paragraph",
  "children": [
    { "type": "text", "content": "This is a paragraph with " },
    { "type": "text", "content": "bold text", "format": { "bold": true } },
    { "type": "text", "content": "." }
  ]
}
```

**Web mapping:** `<p>`
**Accepts children:** Yes (text nodes and inline elements).

#### `span`

An inline container for text or inline elements.

```json
{
  "type": "span",
  "styles": ["highlight"],
  "children": [
    { "type": "text", "content": "highlighted text" }
  ]
}
```

**Web mapping:** `<span>`
**Accepts children:** Yes (text nodes and inline elements).

#### `label`

A label for a form element.

```json
{
  "type": "label",
  "attributes": { "for": "email-input" },
  "children": [{ "type": "text", "content": "Email" }]
}
```

**Web mapping:** `<label>`
**Accepts children:** Yes.

### 3.3 Interactive Elements

#### `link`

A hyperlink.

```json
{
  "type": "link",
  "attributes": {
    "href": "/products",
    "target": "_blank"
  },
  "children": [
    { "type": "text", "content": "View Products" }
  ]
}
```

| Property | Required | Description |
|---|---|---|
| `attributes.href` | Yes | The link destination. Can be a `$bind` object. |

**Web mapping:** `<a>`
**Accepts children:** Yes.

#### `button`

An interactive button.

```json
{
  "type": "button",
  "attributes": {
    "action": "add-to-cart",
    "payload": { "productId": { "$bind": "props.product.id" } }
  },
  "styles": ["primary", "large"],
  "children": [
    { "type": "text", "content": "Add to Cart" }
  ]
}
```

**Note on interactivity:** JTOX does not define event handlers. The `action` attribute
declares the **intent** (what should happen). The renderer maps actions to platform-specific
event handling. See [Interactivity](#interactivity) below.

**Web mapping:** `<button>`
**Accepts children:** Yes.

### 3.4 Media Elements

#### `image`

A visual image.

```json
{
  "type": "image",
  "attributes": {
    "src": { "$bind": "props.product.image_url" },
    "alt": { "$bind": "props.product.title" },
    "width": 400,
    "height": 300
  }
}
```

| Property | Required | Description |
|---|---|---|
| `attributes.src` | Yes | Image source URL. Can be a `$bind` object. |
| `attributes.alt` | Yes | Alternative text for accessibility. Can be a `$bind` object. |

**Web mapping:** `<img>`
**Accepts children:** No.

#### `video`

A video element.

```json
{
  "type": "video",
  "attributes": {
    "src": "/videos/intro.mp4",
    "poster": "/images/intro-poster.jpg",
    "autoplay": false,
    "controls": true
  }
}
```

**Web mapping:** `<video>`
**Accepts children:** No (source elements are handled via attributes).

#### `icon`

A named icon reference.

```json
{
  "type": "icon",
  "attributes": {
    "name": "shopping-cart",
    "size": 24
  }
}
```

**Note:** Icon resolution is renderer-specific. The `name` is a semantic identifier.
The renderer maps it to an icon library (Lucide, Material Icons, SF Symbols, etc.).

**Accepts children:** No.

### 3.5 List Elements

#### `list`

An ordered or unordered list.

```json
{
  "type": "list",
  "attributes": { "ordered": false },
  "children": [
    { "type": "listItem", "children": [{ "type": "text", "content": "First item" }] },
    { "type": "listItem", "children": [{ "type": "text", "content": "Second item" }] }
  ]
}
```

**Web mapping:** `<ul>` or `<ol>` based on `ordered` attribute.
**Accepts children:** Yes (`listItem` nodes only).

#### `listItem`

A single item in a list.

**Web mapping:** `<li>`
**Accepts children:** Yes.

### 3.6 Table Elements

#### `table` / `tableRow` / `tableCell`

Tabular data.

```json
{
  "type": "table",
  "children": [
    {
      "type": "tableRow",
      "attributes": { "header": true },
      "children": [
        { "type": "tableCell", "children": [{ "type": "text", "content": "Product" }] },
        { "type": "tableCell", "children": [{ "type": "text", "content": "Price" }] }
      ]
    }
  ]
}
```

**Web mapping:** `<table>`, `<tr>`, `<td>` / `<th>` (based on `header` attribute on row).
**Accepts children:** Yes (table → tableRow → tableCell → any).

### 3.7 Form Elements

#### `form`

A form container. A form submits in one of **two mutually exclusive** ways.

**1. Dispatched submission** — `attributes.action` names a platform verb or an action handle, and
the renderer wires a handler. This is the interactive path: the renderer owns the interaction and
MUST suppress the element's native default, so the form does **not** navigate.

```json
{
  "type": "form",
  "attributes": { "action": "auth.signIn" },
  "children": [...]
}
```

**2. Native submission** — `attributes.submitTo` names a **URL**, and the form submits the way an
HTML form does: the browser serializes the named fields into the query string and navigates. No
handler is wired, so this works **with scripting unavailable**.

```json
{
  "type": "form",
  "attributes": { "method": "get", "submitTo": "/search" },
  "children": [
    { "type": "input", "attributes": { "inputType": "search", "name": "q" } }
  ]
}
```

| Property | Values | Notes |
|---|---|---|
| `attributes.action` | verb or handle name | Dispatched submission. MUST NOT appear with `submitTo`. |
| `attributes.submitTo` | root-relative URL (`/…`) | Native submission target. Requires `method: "get"`. |
| `attributes.method` | `get` | Required when `submitTo` is present. |

**Constraints on `submitTo`.** Each names its enforcement point, because they differ in what
context is needed to check them:

| # | Constraint | Enforced by |
|---|---|---|
| 1 | **`method` MUST be `get`.** `POST` submission is not specified: it needs request-forgery protection and a host write surface that the dispatched path already owns. | Renderer (MUST reject) + validator |
| 2 | **`submitTo` and `action` MUST NOT both appear on the same node.** They request contradictory behavior — a wired action suppresses the native default `submitTo` depends on. | Renderer (MUST reject) + validator |
| 3 | **`submitTo` MUST be same-origin and root-relative** — begins with `/`, and MUST NOT begin with `//` or carry a scheme. | Renderer (MUST reject a **literal** value; a `$bind` is unknowable at compile time) + validator |
| 4 | **A form with `submitTo` MUST NOT contain a password field**, at any depth. Native GET submission puts every named field in the URL, and therefore in browser history, server logs, and the `Referer` header of later requests. Credentials MUST use the dispatched path. | **Validator** — requires subtree traversal, which is a whole-document concern rather than a per-node one |

Constraints 1–3 are local to the node, so a renderer can and MUST fail on them rather than emit
markup it knows to be wrong. Constraint 4 is a policy rule over a subtree; a renderer MAY check it,
but the validator is its enforcement point so that violations surface before publish rather than at
render.

Only fields with a `name` are submitted; a field without one is inert on the native path.

**Web mapping:** `<form action="…" method="get">` (`submitTo` → `action`; see §3.7.1).
**Accepts children:** Yes.

#### `input`

A text input field.

```json
{
  "type": "input",
  "attributes": {
    "inputType": "email",
    "placeholder": "Enter your email",
    "required": true
  }
}
```

| Property | Values | Default |
|---|---|---|
| `attributes.inputType` | `text`, `email`, `password`, `number`, `tel`, `url`, `search`, `date` | `text` |

`inputType` is the JTOX-canonical name and a renderer MUST map it to the platform's own type
attribute (§3.7.1) — it is a **normative mapping**, not an informational note. On the web a
renderer that emits `inputType` verbatim is non-conformant: the field silently degrades to an
untyped text box.

**Web mapping:** `<input type="…">` (`inputType` → `type`; see §3.7.1).
**Accepts children:** No.

#### `select`

A dropdown selection.

```json
{
  "type": "select",
  "attributes": {
    "options": [
      { "label": "Small", "value": "s", "selected": true },
      { "label": "Medium", "value": "m" },
      { "label": "Large", "value": "l" }
    ]
  }
}
```

| Property | Values | Default |
|---|---|---|
| `attributes.options` | array of `{ label, value, selected? }` — or a `$bind` to such an array | required |
| `attributes.value` | **not meaningful on a `select`** — see below | — |

##### The current choice

**A `select`'s current choice is carried by its options, and by nothing else.** An option is the
selected one when its own `selected` is true; a platform-supplied option set may express the same thing
as `is_active` (as `props.{key}_sorts` does — see [Settings §3](07-settings.md)), and a renderer MUST
treat either as the selection.

**`attributes.value` is NOT meaningful on a `select`, and a conformant renderer MUST ignore it** — on
every rendering path, server and client alike. This follows from HTML rather than being an arbitrary
restriction: there is no `value` attribute on `<select>`. The current choice is expressed as
`<option selected>`, so a renderer has nowhere to put a select-level `value` and no reason to want one.

This rule exists for **both** emitters, and that is the load-bearing part. A renderer that honours
`value` on one path and ignores it on another will disagree with itself: the server marks the correct
`<option selected>`, the client then assigns an empty `value` and clears it, and the control ends up
showing no selection **only when scripting is enabled**. That is not a hypothetical — it shipped, as
`B098`, because this section previously specified neither behaviour and two emitters each chose one.

Authoring consequence: do not bind a select's selection twice. Binding `options` to a platform payload
that already carries the active flag **and** binding `value` to the visitor's explicit choice creates
two sources of truth which disagree whenever the visitor has not chosen yet — the platform's default is
active, the explicit choice is empty. The options payload is the single source; a validator SHOULD warn
on a `select` that binds `attributes.value`.

**Web mapping:** `<select>` with `<option>` children; the selected option carries `selected`.
**Accepts children:** No (options are in attributes).

#### `textarea`

A multi-line text input.

```json
{
  "type": "textarea",
  "attributes": {
    "placeholder": "Your message...",
    "rows": 5
  }
}
```

**Web mapping:** `<textarea>`
**Accepts children:** No.

#### 3.7.1 Attribute name mapping

Most attributes reach the platform **verbatim** — the key an author writes is the key that is
emitted. A small, fixed set is **renamed per node type**, because the JTOX name and the platform
name differ:

| Node type | JTOX attribute | Web attribute | Why they differ |
|---|---|---|---|
| `form` | `submitTo` | `action` | JTOX already uses `action` for the platform-verb key (§11), so the submission target needs its own name. |
| `input` | `inputType` | `type` | `type` is overloaded across platforms; `inputType` names the field's input mode unambiguously. |

Rules for the mapping:

- It is **per node type**. `inputType` on a node that is not an `input` is not mapped and carries no
  meaning.
- A renderer MUST apply it to both literal and `$bind` values — a bound `submitTo` is legal.
- It MUST NOT be extended silently. Every rename lives in this table; an attribute absent from it
  passes through unchanged.

**Choosing between `inputType` and a raw platform attribute.** `inputType` is canonical and SHOULD
be preferred, but its value set is deliberately a common subset (§3.7) and does not cover every
field kind a real form needs — `hidden` is the obvious omission, and `checkbox`, `radio`, `file` and
`submit` are others. For a field kind outside that set, an author MAY write the platform attribute
directly (`type` on the web), which reaches the platform through ordinary passthrough. The rule:

> Use `inputType` when the value is in its declared set; otherwise use the platform attribute.

This is a pragmatic accommodation, not a design goal. A future revision SHOULD either widen
`inputType`'s value set to cover the full field vocabulary or drop it in favour of the platform
attribute — carrying two names for one concept, where one is strictly less capable, is a wart.

> **Why verbatim passthrough is the default, and why that is a hazard.** Because unrecognized
> attributes pass through untouched, a renderer that fails to implement a mapping produces markup
> that looks plausible and is quietly wrong — the attribute is emitted under its JTOX name and the
> platform ignores it. A conformance suite SHOULD assert each row of this table directly.

#### Progressive enhancement

Native submission exists so that navigation-shaped interactions keep working when scripting does
not. A control whose job is to *go somewhere* — a search box, a filter form, a pager — SHOULD be
expressible without a handler:

- prefer `submitTo` over a dispatched action for submissions that navigate;
- render such a form so it is complete in the initial response, with field values resolved
  server-side, so a reload or a shared URL reproduces the same state;
- layer handler-driven refinement **on top** where scripting is available, rather than making it a
  precondition for the control working at all.


### 3.8 Richtext Element

#### `richtext`

A binding node that renders rich text content from a richtext setting. The template
declares where the content goes and how the wrapper is styled. The renderer reads the
bound setting value and generates the inner content — children are NOT declared in the
template.

```json
{
  "type": "richtext",
  "content": { "$bind": "settings.body" },
  "styles": ["article-content"]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `content` | Yes | `$bind` object | Binds to a `richtext` setting. The renderer resolves the value and walks it to produce output. |
| `styles` | No | array | Style identifiers applied to the wrapper element. |

**How it works:**

1. The renderer resolves `content` via `$bind` to get the richtext setting value
2. The setting's `format` field (see [Settings](07-settings.md)) tells the renderer
   how to interpret the value (e.g., `"html"`, `"slate"`, `"jtox"`, `"markdown"`)
3. The renderer walks or converts the value into rendered output
4. The output is wrapped in an element with the declared `styles`

**Content model:** The structure of the richtext value (what nodes or markup are valid
inside it) is defined by the platform, not by JTOX. Different platforms may use different
formats and content models. The `format` field on the richtext setting is the contract
between the editor that writes the value and the renderer that reads it.

**Web mapping:** `<div>` wrapper (default). Inner HTML is produced by the renderer from
the bound value.
**Accepts children:** No (children are generated from the bound content, not declared).

---

## 4. Text Nodes

Text nodes are leaf nodes that contain text content. They cannot have children.

```json
{
  "type": "text",
  "content": "Hello, world!"
}
```

### Properties

| Property | Required | Type | Description |
|---|---|---|---|
| `content` | Yes | `string` or `$bind` object | The text content |
| `format` | No | Format object | Inline text formatting |

### Format Object

```json
{
  "format": {
    "bold": true,
    "italic": false,
    "underline": false,
    "strikethrough": false,
    "code": false,
    "superscript": false,
    "subscript": false
  }
}
```

All format properties are optional and default to `false`.

### Text with Link

```json
{
  "type": "text",
  "content": "Click here",
  "format": { "bold": true },
  "link": { "href": "/about", "target": "_blank" }
}
```

The `link` property wraps the text in a hyperlink. This is for inline links within
paragraphs. For standalone links, use the `link` element type.

### Bound Text

```json
{
  "type": "text",
  "content": { "$bind": "props.product.title" }
}
```

When `content` is a `$bind` object, the renderer resolves it at render time.

---

## 5. Reference Nodes

Reference nodes include another JTOX document by path. They are the composition mechanism.

### `component`

The `component` type serves two roles:

**As a reference node** (in a parent template) — includes a component template by path:

```json
{
  "type": "component",
  "$ref": "/components/product-card",
  "props": {
    "product": { "$bind": "props.item" }
  }
}
```

| Property | Required | Description |
|---|---|---|
| `$ref` | Yes | Path to the component template (theme-relative) |
| `props` | No | Data to pass to the component's scope |

**As a root node** (in a component template file) — the top-level node of a component:

```json
{
  "$jtox": "1.1",
  "type": "component",
  "meta": { "id": "product-card", "name": "Product Card" },
  "styles": ["product-card"],
  "children": [...]
}
```

| Property | Required | Description |
|---|---|---|
| `meta.id` | Yes | Component identifier (matches the directory name) |
| `styles` | No | Style identifiers applied to the component's root element |

**Web mapping:** `<div>` (when used as a root node).
**Accepts children:** Yes.

Components are self-contained widgets with their own settings, styles, and optionally
scripts. They receive data via `props` from the parent section or component. Components
are reusable across sections — a `product-card` component can be used by any section
that displays products.

See [Composition](05-composition.md) for `$ref` resolution rules.

---

## 5a. Structural Nodes

Structural nodes define named regions within a parent template. They do not reference
external documents — their content is inline.

### `block`

A named structural region within a section or component template. Blocks group child
nodes under a unique `id` that external systems (editors, renderers) can use to identify,
reorder, or control visibility of template regions.

```json
{
  "type": "block",
  "id": "price",
  "meta": { "name": "Price Display" },
  "children": [
    {
      "type": "container",
      "styles": ["price-display"],
      "children": [
        { "type": "text", "content": { "$bind": "props.product.selling_price.unit_amount" } }
      ]
    }
  ]
}
```

| Property | Required | Description |
|---|---|---|
| `id` | Yes | Unique identifier within the parent template |
| `meta.name` | Yes | Human-readable name (for tooling/editors) |
| `children` | Yes | The block's content — standard JTOX nodes |

**Blocks vs Components:** Components are reusable across sections, have their own
settings/styles/scripts, and are referenced via `$ref` to external template files.
Blocks are inline structural regions within a parent template — they have no own
settings, no scripts, no separate files. They inherit their parent's binding scope
(`props`, `settings`, `state`, `computed`). Blocks are the unit of structural control
within a section or component.

**Scope:** Blocks do NOT create a new binding scope. `{ "$bind": "props.product.title" }`
inside a block resolves from the parent section or component's scope, not from any
block-specific scope.

**Nesting:** Blocks cannot contain other blocks. They contain elements, text, and
control flow nodes only. If a block needs a component, the component `$ref` should be
at the section level, not nested inside a block.

**Rendering:** A renderer walks block children the same way it walks any other children
array. The `id` and `meta.name` are metadata — the renderer MAY use them for
identification (e.g., injecting `data-block-id` attributes) but MUST render the
children regardless.

---

## 6. Control Flow Nodes

Control flow nodes affect rendering logic without producing visible elements themselves.

### `each`

Iterates over a data source and renders its template for each item.

```json
{
  "type": "each",
  "source": { "$bind": "props.products" },
  "as": "product",
  "limit": { "$bind": "settings.maxItems" },
  "children": [
    {
      "type": "component",
      "$ref": "/components/product-card",
      "props": { "product": { "$bind": "scope.product" } }
    }
  ]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `source` | Yes | `$bind` object or array literal | The data to iterate over |
| `as` | Yes | string | Variable name for the current item (accessed via `scope.{as}`) |
| `limit` | No | number or `$bind` | Maximum items to render |
| `offset` | No | number or `$bind` | Items to skip from the start |
| `children` | Yes | array | Template to render for each item |

**Scope:** Inside an `each` node, `scope.{as}` refers to the current item, and
`scope.$index` refers to the zero-based iteration index.

See [Control Flow](06-control-flow.md) for details.

### `conditional`

Renders children only when a condition is met.

```json
{
  "type": "conditional",
  "test": { "$bind": "props.product.on_sale" },
  "children": [
    {
      "type": "span",
      "styles": ["sale-badge"],
      "children": [{ "type": "text", "content": "On Sale!" }]
    }
  ]
}
```

| Property | Required | Type | Description |
|---|---|---|---|
| `test` | Yes | `$bind` object | The value to test. Truthy = render, falsy = skip. |
| `children` | Yes | array | Nodes to render when test is truthy |
| `fallback` | No | array | Nodes to render when test is falsy |

See [Control Flow](06-control-flow.md) for truthiness rules and comparison operators.

### `slot`

A placeholder for dynamic content injection. Used in layouts and page templates.

```json
{
  "type": "slot",
  "name": "main-content"
}
```

| Property | Required | Description |
|---|---|---|
| `name` | Yes | Identifier for this slot. The parent template fills it. |
| `children` | No | Default content if the slot is not filled |

See [Composition](05-composition.md) for slot filling rules.

---

## 7. Root Nodes

Root nodes define top-level structural units. They are the entry points of JTOX documents.

### `section`

A self-contained page region (hero banner, product grid, testimonials, etc.).

```json
{
  "$jtox": "1.0",
  "type": "section",
  "meta": { "id": "product-grid", "name": "Product Grid" },
  "placement": ["page"],
  "styles": ["product-grid-section"],
  "children": [...]
}
```

| Property | Required | Description |
|---|---|---|
| `placement` | No | Array of allowed positions: `"page"`, `"header"`, `"footer"` |

**Web mapping:** `<section>`
**Accepts children:** Yes.

### `page`

A page region — a collection of sections that form the main content area. The rendering
pipeline fills the page's sections slot with the sections configured for this page.

```json
{
  "$jtox": "1.0",
  "type": "page",
  "meta": { "id": "home", "name": "Home Page" },
  "styles": ["content-area"],
  "allowedSections": ["/sections/hero", "/sections/product-grid", "/sections/testimonials"],
  "defaultSections": [
    { "ref": "/sections/hero", "static": false },
    { "ref": "/sections/product-grid", "static": false }
  ],
  "children": [
    { "type": "slot", "name": "sections" }
  ]
}
```

| Property | Required | Description |
|---|---|---|
| `allowedSections` | No | Whitelist of section `$ref` paths this page permits |
| `defaultSections` | No | Sections pre-populated when a page is created from this template |
| `sectionRules` | No | Constraints on section combinations (see [Composition](05-composition.md)) |

**Web mapping:** `<main>` (default). Override with `tag` property.
**Accepts children:** Yes (typically a single sections `slot`).

### `header`

A header region — a collection of sections that form the site header. Works identically
to `page` but renders as `<header>` and occupies the header slot in the layout.

```json
{
  "$jtox": "1.0",
  "type": "header",
  "meta": { "id": "default", "name": "Default Header" },
  "styles": ["site-header", "header-sticky"],
  "allowedSections": ["/sections/announcement-bar", "/sections/main-nav"],
  "defaultSections": [
    { "ref": "/sections/main-nav", "static": true }
  ],
  "children": [
    { "type": "slot", "name": "sections" }
  ]
}
```

| Property | Required | Description |
|---|---|---|
| `allowedSections` | No | Whitelist of section `$ref` paths this header permits |
| `defaultSections` | No | Sections pre-populated when a header is created from this template |
| `sectionRules` | No | Constraints on section combinations |

**Web mapping:** `<header>` (default). Override with `tag` property.
**Accepts children:** Yes (typically a single sections `slot`).

### `footer`

A footer region — a collection of sections that form the site footer. Works identically
to `page` and `header` but renders as `<footer>` and occupies the footer slot in the layout.

```json
{
  "$jtox": "1.0",
  "type": "footer",
  "meta": { "id": "default", "name": "Default Footer" },
  "styles": ["site-footer"],
  "allowedSections": ["/sections/footer-links", "/sections/copyright-bar"],
  "defaultSections": [
    { "ref": "/sections/footer-links", "static": false },
    { "ref": "/sections/copyright-bar", "static": true }
  ],
  "children": [
    { "type": "slot", "name": "sections" }
  ]
}
```

| Property | Required | Description |
|---|---|---|
| `allowedSections` | No | Whitelist of section `$ref` paths this footer permits |
| `defaultSections` | No | Sections pre-populated when a footer is created from this template |
| `sectionRules` | No | Constraints on section combinations |

**Web mapping:** `<footer>` (default). Override with `tag` property.
**Accepts children:** Yes (typically a single sections `slot`).

### Region Symmetry

`page`, `header`, and `footer` are all "regions" — structural containers that hold
collections of sections. They share the same properties and behavior:

| Property | page | header | footer |
|---|---|---|---|
| Default HTML tag | `<main>` | `<header>` | `<footer>` |
| `styles` | ✅ | ✅ | ✅ |
| `tag` override | ✅ | ✅ | ✅ |
| `allowedSections` | ✅ | ✅ | ✅ |
| `defaultSections` | ✅ | ✅ | ✅ |
| `sectionRules` | ✅ | ✅ | ✅ |
| Sections slot | ✅ | ✅ | ✅ |

The only difference is their semantic role and default HTML tag.

### `layout`

Wraps a page with header and footer. The outermost structural unit. A layout controls
the full page shell — which header appears, which footer appears, and how the page
content is wrapped.

Layouts reference their header and footer templates via `$ref`. This makes the layout
self-contained — it controls its own shell, similar to how Shopify layouts directly
include their header/footer markup.

```json
{
  "$jtox": "1.1",
  "type": "layout",
  "meta": { "id": "default", "name": "Default Layout" },
  "styles": ["layout-default"],
  "children": [
    { "type": "header", "$ref": "/headers/default" },
    { "type": "slot", "name": "page" },
    { "type": "footer", "$ref": "/footers/default" },
    { "type": "slot", "name": "overlays" }
  ]
}
```

A minimal layout can reference a different header and omit the footer entirely:

```json
{
  "$jtox": "1.1",
  "type": "layout",
  "meta": { "id": "minimal", "name": "Minimal Layout" },
  "styles": ["layout-minimal"],
  "children": [
    { "type": "header", "$ref": "/headers/minimal" },
    {
      "type": "main",
      "styles": ["content-area"],
      "children": [{ "type": "slot", "name": "page" }]
    },
    { "type": "slot", "name": "overlays" }
  ]
}
```

**Header/footer resolution:**
- If the layout has a child with `type: "header"` and `$ref` → render that header
- If the layout has no header child → no header is rendered
- Same for footer
- `theme.json`'s `defaultHeader`/`defaultFooter` are only used for backward
  compatibility with legacy layouts that use slots instead of `$ref`

The layout is the authority. A blank layout with no header/footer refs produces
a page with only content and overlays — no shell at all.

**Web mapping:** `<div>` (default). Override with `tag` property.
**Accepts children:** Yes — `$ref` nodes for header/footer, slots for page/overlays, structural wrappers.
```

### `overlay`

A hidden UI surface that appears on top of page content when triggered by a `ui.open`
action. Overlays are independently themed with their own templates, settings, styles,
and optionally scripts.

```json
{
  "$jtox": "1.0",
  "type": "overlay",
  "meta": { "id": "image-viewer", "name": "Image Viewer" },
  "styles": ["overlay-fullscreen"],
  "attributes": {
    "role": "dialog",
    "aria-label": "Image Viewer"
  },
  "children": [...]
}
```

| Property | Required | Description |
|---|---|---|
| `meta.id` | Yes | Unique identifier — the `ui.open` target. |

**Visible by default:** No. Hidden until `ui.open` is called with a matching `target`.
**Web mapping:** Renderer-specific (`<dialog>`, `<aside>`, `<div>`).
**Accepts children:** Yes (elements, components, blocks, control flow — no sections).

See [Overlays](13-overlays.md) for the full overlay specification.

---

## 8. The `tag` Override (Web Hint)

For web renderers, any element node MAY include a `tag` property to override the default
HTML tag mapping:

```json
{
  "type": "container",
  "tag": "section",
  "children": [...]
}
```

This renders as `<section>` instead of `<div>`. The `tag` property is a **renderer hint** —
non-web renderers SHOULD ignore it.

**Valid `tag` values:** Any valid HTML5 element tag name.

**Rule:** `tag` does not change the node's semantic type. A `container` with `tag: "section"`
is still a `container` for validation, binding scope, and composition purposes.

---

## 9. Interactivity Model

JTOX is declarative — it does not define event handlers, callbacks, or imperative logic.
Instead, interactive elements declare **actions** via attributes:

```json
{
  "type": "button",
  "attributes": {
    "action": "cart.add",
    "payload": {
      "productId": { "$bind": "props.product.id" },
      "quantity": { "$bind": "state.quantity" }
    }
  }
}
```

| Property | Description |
|---|---|
| `action` | A namespaced action identifier (e.g., `navigate`, `state.toggle`, `cart.add`) |
| `payload` | Data associated with the action (can contain `$bind` objects) |

The renderer is responsible for mapping action identifiers to actual behavior. A React
renderer might dispatch to a state manager. A server-side renderer might map it to a form
submission. JTOX defines the intent; the renderer defines the mechanism.

### Standard Action Namespaces

| Namespace | Actions | Description |
|---|---|---|
| `navigate` | `navigate` | URL navigation |
| `state.*` | `state.set`, `state.toggle`, `state.increment`, `state.decrement` | Local UI state |
| `ui.*` | `ui.open`, `ui.close`, `ui.toggle` | Overlay visibility control (see [Overlays](13-overlays.md)) |
| `form.*` | `form.submit`, `form.reset` | Form operations |
| `handler.*` | `handler.{name}` | Script-defined event handlers (see [Scripts](12-scripts.md)) |

See [Actions & State](11-actions.md) for the full action system, local component state,
and platform-specific action namespaces.

### Local Component State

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

State variables are available via the `state` binding scope (`{ "$bind": "state.quantity" }`)
and are modified by `state.*` actions. State is scoped to the declaring node and its
descendants. See [Actions & State](11-actions.md) for details.

### Action Handles (platform-written)

Where `state` is local UI state the *theme* writes, a program root (`section`, `component`,
`overlay`, `page`) MAY declare **action handles** whose lifecycle the *platform* writes — the
twin of the `state` block:

```json
{
  "type": "section",
  "actions": {
    "save": { "op": "account.updateProfile" }
  },
  "children": [...]
}
```

A control fires a handle by naming it in `attributes.action` (`"action": "save"`); the theme
reads the handle's lifecycle through the `actions` binding scope
(`{ "$bind": "actions.save.status" }` → `idle`/`pending`/`success`/`error`, plus `.result` and
`.error`). The platform writes only this state; the theme renders any pending/success/error UI.
Handles are declared on a root and seeded per instance (each component instance gets its own).
See [Actions & State §4.5](11-actions.md).

Renderers MAY define additional action namespaces for their platform (e.g., `cart.*` for
e-commerce). Unknown actions MUST be handled gracefully — the element renders but the
action does nothing.

### Query State (page-global, no node declaration)

Unlike `state` and `actions` above, the visitor's live query selections (filters, sort, page,
search — the `query.*` binding scope) are **not declared on any node**. They are page-global
and URL-sourced: a `browsable` **datasource setting** (see [Settings §3](07-settings.md))
declares which facets/sorts a query may touch, and the query state itself lives in the request
URL, not in a node's `state`/`actions` block. A control mutates it via the `query.*` action
namespace (`query.set`/`toggle`/`setPage`/`clear`). See [Actions & State §3.4](11-actions.md)
for the verbs and [Bindings §3 "Query Scope"](03-bindings.md) for reading it.

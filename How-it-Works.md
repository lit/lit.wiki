This is a deep-dive into how lit-html works, what makes it fast, what could be improved, and how the code is organized. It's intended for contributors, security reviewers, web platform engineers, library authors, or simply those who are very interested in the inner workings of the library

lit-html enables fast initial rendering, and fast updates that minimally update DOM when state changes. And it does this without computing diffs like virtual-DOM libraries must do. The key that enables this is separating static parts of templates from the dynamic parts, and never updating the static parts after the initial render.

# Foundational Pieces

lit-html relies on two platform features: JavaScript Tagged Template Literals and the HTML `<template>` Element. They are key to it's operation.

## JavaScript Tagged Template Literals

lit-html's rendering process starts with defining a template with a [tagged template literal](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#Tagged_templates).

Far from just string interpolation, a _tagged_ template literal is essentially a function call that passes the strings literals and the values of expressions to the tag function.

This code:
```js
let tag = (strings, ...values) => {
  console.log('strings: ', strings);
  console.log('values: ', values);
};
let text = 'abc';
tag`<div>${text}</div>`
```
prints:
```bash
strings: ["a", "b", raw: Array(2)]
values: [1]
```

A tag function can return any object, it does not have to return a string.

The first argument to the tag is a special array of strings. It retains its identity across multiple evaluations of the tagged literal. We can see this if we put the tagged literal in a function:

```js
let counts = new Map();
let count = (strings) => {
  let c = counts.get(strings) || 0;
  counts.set(strings, c++);
  console.log(`literal ${strings.join('')} seen ${c} time(s)`);
};
let f = (text) => count`abc`;
let g = (text) => count`def`;
f();
f();
g();
```

Prints:

```bash
literal abc seen 1 time(s)
literal abc seen 2 time(s)
literal def seen 1 time(s)
```

So the strings argument can be used as a cache key. lit-html uses this to do template preparation work only the first time it renders a template.

## The HTML `<template>` Element

The [`<template>` element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/template) is a container for _inert_ HTML content. Its content is parsed, but it's not rendered, scripts don't run, styles don't apply, Custom Elements don't upgrade, etc. It's a little like a DocumentFragment with `innerHTML`.

A template can be cloned or imported into a Document, which makes the cloned nodes active.

# Phases of Template Rendering

Templates go through distinct phases when rendering. Some of the work for rendering happens the first time a template is rendered anywhere on a page, some the first time a template is rendered to a particular container, and some when a template instance is updated with new data.

## Define

Templates are defined with the `html` template tag. This tag does very little work - it only captures the current values and a reference to the strings object, and returns this as a `TemplateResult.

lit-html syntax is configurable via `TemplateProcessor`s. The specifics of using a `.`, `@`, and `?` prefixes for attribute names to denote property, event and boolean attribute bindings is only how the default `TemplateProcessor` works. It's important that the syntax of a template is fixed at definition time so that it's meaning and behavior doesn't change if it's rendered by a different library. That is - it's the template _author_ who needs to control the syntax, not the code that renders.

So, `TemplateResult` also contains a reference to the `TemplateProcessor` to be used.

lit-html ships with two template tags: `html` and `svg`. The `svg` tag is for defining SVG _fragment_ templates: it ensures that the elements created are in the SVG namespace.

The default `html` and `svg` tags are extremely simple, just:

```ts
export const html = (strings: TemplateStringsArray, ...values: unknown[]) =>
    new TemplateResult(strings, values, 'html', defaultTemplateProcessor);
```

And the `TemplateResult` constructor is also very simple:

```ts
  constructor(
      strings: TemplateStringsArray, values: unknown[], type: string,
      processor: TemplateProcessor) {
    this.strings = strings;
    this.values = values;
    this.type = type;
    this.processor = processor;
  }
```

This means that evaluating a template expression can be _extremely_ fast. It's only as expensive as the JavaScript expressions in the template, two function calls and an object allocation.

## Prepare

When a template is rendered for the very first time on a page, it must be prepared. Preparation creates a `<template>` element that be cloned to create new instanced, and metadata about the expressions in a template so that updatable Parts can be created for the instance.

### 1. Join the strings literals with a marker string.

This is like a string interpolation that disregards the values of the expressions. For each expression, lit-html does some backtracking on the preceding string literal to determine if the expression is in a text position (ie, `<p>${}</p>`) or an attribute position (ie, `<p class=${}</p>`). This marker is a comment node (`<!-- lit -->`) for text positions, and a sentinel string (`{{-lit-}}`) for attribute positions.

For attributes with expressions, we append a suffix to the attribute name. This is so that special-cased attributes like `style` and `class` and many SVG attributes aren't handled by the browser at a point when they contain marker expressions. (IE and Edge parse the `style` attribute value and discard it if it's invalid CSS for instance).

The template: `<p class=${c}>${text}</p>` is transformed into the HTML string: `<p class={{-lit-}}><!-- lit --></p>`.

Generating the HTML is currently the responsibility of `TemplateResult`, mostly because it must be slightly customized for SVG. `SVGTemplateResult` wraps the template content in an `<svg>` tag so that when cloned the contents are in the SVG namespace.

### 2. Create a `<template>` element

The HTML string from step 1 is simply used to set the `innerHTML` of a new `<template>` element.

### 3. Create a lit-html `Template` object

The `Template` class does most of the heavy-lifting for preparing a template. It walks the tree of nodes in a `<template>` element finding the markers inserted in step 1. If a marker is found, either in an attribute, as a marker comment node, or in text content, the depth-first index of the node is recorded, along with the type of expression (`'text'` or `'attribute'`) and the name of the attribute.

`Template` has to do different work for specific Node types:

#### Element

Each attribute must be checked for the presence of an expression marker.

When we find an attribute that has a expression marker, we remove the attribute and create the expression metadata object that records its location and name.

### Text

Usually text-position markers will be comment nodes, but inside `<style>` and `<script>` tags the markup that _looks_ like a comment (`<!-- lit -->`) will just be inserted as _text_ in the script or style. So we must search for the marker as text. If found we split the Text node and insert a comment marker.

_Note: We could possibly do better here. See: https://github.com/Polymer/lit-html/issues/755_

### Comments

Comment usually either an expression marker, or a user-written comment with no expression associated with them. Occaisionally though a user may have written an expression inside a comment. This is especially easy to do with IDEs that help comment out code sections and are inline-html aware. We might see a comment like `<!--<div>${text}</div>--!>` in the template text, so we must scan comments for marker text.

## Create

When a template is rendered to a container or Part for the first time, we clone the template and walk the contents so that we can associate nodes with expression metadata by depth-first-index. We we get to a node that has an associated expression we call the `TemplateProcessor` with the node and expression metdata to create a Part, either a `NodePart`, `AttributePart`, `PropertyPart`, `EventPart` or `BooleanAttibutePart` based on expression position and/or attribute name.

_TODO: describe import/adopt/upgrade ordering issues_

## Update
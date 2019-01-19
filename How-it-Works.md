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

## Define

Templates are defined with the `html` template tag. This tag does very little work - it only captures the current values and a reference to the strings object.

## Prepare

When a template is rendered for the very first time, it must be prepared.

### Join the strings literals with a marker string.

This is like a string interpolation that disregards the values of the expressions. For each expression, lit-html does some backtracking on the preceding string literal to determine if the expression is in a text position (ie, `<p>${}</p>`) or an attribute position (ie, `<p class=${}</p>`). This marker is a comment node (`<!-- lit -->`) for text positions, and a sentinel string (`{{-lit-}}`) for attribute positions.

The template: `<p class=${c}>${text}</p>` is transformed into the HTML string: `<p class={{-lit-}}><!-- lit --></p>`

## Create

## Update
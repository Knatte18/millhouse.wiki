# Linked-slug format â€” background

This is a demo proposal file to illustrate the linked-slug format.

## The idea

In Home.md, a task heading can carry the slug in brackets:

```
## Some human-readable title [task-slug]
```

When there is a proposal file at `proposals/<slug>`, the bracketed slug
becomes a clickable link to the proposal. When there is no proposal, it
is plain text.

## Why

- The slug stays visible on the rendered wiki page (addresses the
  "slug is invisible in HTML-comment variant" problem).
- Clicking the slug jumps straight to the background material.
- The presence vs absence of a link tells you at a glance whether there
  is more to read.

## Parsing

One regex handles both variants:

```regex
^##\s+(.+?)\s+\[\[?([a-z][a-z0-9-]*)\]?\](?:\([^)]+\))?\s*$
```

Group 1 = title, group 2 = slug. The optional `(...)` at the end captures
the link target when present.
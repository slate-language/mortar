# The components

Every prop, every default, and every sentence a component refuses with.

**Two rules hold for all of them and are not repeated in the tables.**

- **Every component takes an optional `class`, appended to its own** — never substituted. A library
  whose class could be replaced is a library whose stylesheet stops applying the moment anybody
  reaches for it.
- **Every component checks the props it is about to use, and a refusal names the prop.** It is a
  fault and not a result: a prop of the wrong shape is a defect in the program that wrote the tag,
  and it unwinds to a `Boundary` like any other render fault.

  ```
  Pagination's `total` is a whole number of things, and is "40"
  Avatar's `size` is one of "small", "medium", "large", and is "huge"
  Toast's `messages`, item 1, has no `id`
  ```

**A navigational prop is a function and not a string.** `href` on `TagList`, `Pagination` and
`Segmented` is handed the label, the page number or the value, and answers an address — because the
component knows the value and the application knows what a value means as a URL.

---

## Theme

| prop | default | what it is |
|---|---|---|
| `theme` | `null` | `"light"` or `"dark"`. With none, the theme is whatever `themeAtom` already holds |
| `onChange` | `null` | called with the theme after every later change; never for the seed and never on mount |
| `children` | `[]` | |

Renders `<div class="mortar" data-theme="…">`, which is what every stylesheet in the library selects
a dark page on. The value comes from a module-level atom, `themeAtom`, that every `Theme` and every
`useTheme()` read and write directly.

**`theme` seeds the atom; it does not control it.** Handing it in writes the atom once, for this
render; a later `useTheme()` toggle from anywhere in the tree is the atom's own value after that,
not fought by a `theme` prop a caller kept passing. The ordinary use is a server seeding a fresh
per-request store from the request's cookie — see the README's "Theming" section.

**An atom holding something that is neither word is the default, quietly.** A `theme` prop is the
program's own value and refuses if it is neither word; the atom is not something `Theme` can refuse
on the caller's behalf; the same default applies rather than a fault.

**Refuses**: a `theme` prop that is neither word — that one comes from the program, so it is the
program's mistake and says so.

## `useTheme()`

Answers `[theme, setTheme]`, straight off `themeAtom` — it **is** a hook. With no `Theme` above it,
the theme is `"light"` until something seeds or sets it, and the setter always works.

## Page

| prop | default | what it is |
|---|---|---|
| `brand` | `null` | the text of the brand link; with none, no link is rendered |
| `brandHref` | `"/"` | where the brand goes |
| `nav` | `null` | an element: what stands at the right of the header |
| `search` | `null` | an element: what stands beside the brand |
| `footer` | `null` | an element; with none, no `<footer>` is rendered |
| `skipLabel` | `"Skip to content"` | |
| `mainId` | `"main"` | what the skip link points at and what `<main>` carries |
| `children` | `[]` | the content of `<main>` |

**The header's pieces are slots and not props**, so a search form on one board and a project picker
on another are both an element the application already knows how to build.

## VisuallyHidden

| prop | default | what it is |
|---|---|---|
| `tag` | `"span"` | `"span"` or `"legend"` |
| `children` | `[]` | |

`clip-path`, not `display: none` — a hidden element is not announced at all, and the point of this
one is to be announced.

## Avatar

| prop | default | what it is |
|---|---|---|
| `name` | `"?"` | the person's name; the first letter is the fallback and the `alt` of the picture |
| `src` | `null` | the picture; with none, the letter |
| `size` | `"small"` | `"small"`, `"medium"`, `"large"` |

## Byline

| prop | default | what it is |
|---|---|---|
| `name` | `"?"` | |
| `src` | `null` | the avatar's picture |
| `href` | `null` | the person's page; with none the name is a `<span>` and not an empty link |
| `at` | `0` | epoch seconds |
| `size` | `"small"` | the avatar's size |

## Timestamp

| prop | default | what it is |
|---|---|---|
| `at` | `0` | epoch seconds |
| `show` | `"date"` | `"date"` or `"moment"` — the whole stamp is in `datetime` and `title` either way |

**It never asks what time it is now**, which is a hydration rule and not a style: a server rendering
*"4 minutes ago"* and a page adopting it a second later would disagree about the text, and a mismatch
is a fault by design. UTC, for the same reason.

## Photo

| prop | default | what it is |
|---|---|---|
| `src` | `null` | with none, nothing at all is rendered |
| `alt` | `""` | required to be text; `""` is the right answer for a decorative picture |

## Card

| prop | default | what it is |
|---|---|---|
| `title` | `null` | |
| `href` | `null` | with one, the title is a link |
| `level` | `"h2"` | `"h2"`, `"h3"`, `"h4"` — `h1` is refused: a card is never what the page is about |
| `children` | `[]` | |

A `<div>`. `ThreadCard` is an `<li>`, which is what `CardList` is a `<ul>` for.

## ThreadCard

| prop | default | what it is |
|---|---|---|
| `title` | `""` | |
| `href` | `null` | |
| `level` | `"h2"` | |
| `name` | `"?"` | who started it |
| `src` | `null` | their picture |
| `authorHref` | `null` | their page |
| `at` | `0` | epoch seconds |
| `excerpt` | `""` | with `""`, no paragraph is rendered |
| `tags` | `[]` | words, or records carrying a `label` |
| `tagHref` | `null` | a function of the label |
| `replies` | `0` | *1 reply*, *2 replies* |
| `children` | `[]` | anything else the row wants |

## CardList

| prop | default | what it is |
|---|---|---|
| `children` | `[]` | `ThreadCard`s, which are `<li>` |

## Post

| prop | default | what it is |
|---|---|---|
| `title` | `null` | |
| `level` | `"h1"` | `"h1"`, `"h2"`, `"h3"` — the post at the top of a thread is what the page is about |
| `name` | `"?"` | |
| `src` | `null` | |
| `authorHref` | `null` | |
| `at` | `0` | |
| `body` | `""` | **text, and rendered as text** — a post containing `<script>` contains eight characters |
| `photo` | `null` | |
| `alt` | `""` | |
| `tags` | `[]` | |
| `tagHref` | `null` | |
| `compact` | `false` | a reply: an `<li>` with less furniture |
| `children` | `[]` | |

## PostList

| prop | default | what it is |
|---|---|---|
| `children` | `[]` | compact `Post`s |

## Tag

| prop | default | what it is |
|---|---|---|
| `label` | `""` | |
| `href` | `null` | with `onChoose` and no `href` it is a `<button type="button">`; with neither it is a `<span>` |
| `count` | `null` | rendered inside the link, so the whole pill is one target |
| `current` | `false` | `aria-current="true"` |
| `onChoose` | `null` | called with the label on a plain left click, which is then prevented |

**With `href`, a tag is an anchor. With only `onChoose` and no `href`, it is a `<button
type="button">` instead** — the shape for a tag with no address, such as one that only filters a
list already on the page.

## TagList

| prop | default | what it is |
|---|---|---|
| `tags` | `[]` | words, or records carrying a `label` and optionally a `count` |
| `href` | `null` | a function of the label |
| `current` | `null` | the label being filtered by |
| `onChoose` | `null` | |

An empty list renders **nothing at all**, rather than a `<ul>` announced as a list of nothing. Each
tag follows `Tag`'s own three shapes above.

## Pagination

| prop | default | what it is |
|---|---|---|
| `page` | `1` | |
| `size` | `20` | refused at `0` rather than divided by |
| `total` | `0` | how many rows there are; `0` is one page |
| `href` | `null` | a function of the page number |
| `onChoose` | `null` | called with the page number |
| `unit` | `"items"` | the word after the total |

A step with nowhere to go does not render at all — not a disabled link, since **there is no such
thing as a disabled anchor.**

## Segmented

| prop | default | what it is |
|---|---|---|
| `options` | `[]` | words, or records carrying a `value` and optionally a `label` |
| `value` | `null` | the one in force |
| `href` | `null` | a function of the value |
| `onChoose` | `null` | called with the value |
| `label` | `null` | with one, the group is a `<nav aria-label>`; with none it is not a landmark |

**With `href`, each choice is an anchor. With only `onChoose` and no `href`, each choice is a
`<button type="button">` instead** — the shape for a choice with no address, such as a theme kept
in a cookie.

## SortControls

`Segmented` with `sort` in place of `value` and `label` defaulting to `"Sort"`.

## Tabs

| prop | default | what it is |
|---|---|---|
| `tabs` | `[]` | records carrying an `id`, a `label` and a `panel`, and there has to be at least one |
| `selected` | `null` | the tab in force; with it the component is controlled |
| `initial` | `null` | which tab an *uncontrolled* `Tabs` starts on — the first one by default |
| `onSelect` | `null` | called with the id of the tab chosen |
| `label` | `null` | names the `role="tablist"`; with none it is unnamed |
| `id` | `"m-tabs"` | what the tabs and the panels are identified by, for `aria-controls` and `aria-labelledby` |

**It is the choice with no address, which is what separates it from `Segmented`.** A sort order or a
filter is part of the page's URL — somebody can bookmark it, send it to somebody else and press back
out of it — and `Segmented` is a list of anchors for exactly that reason. Several panels of one page
shown one at a time are not an address, and nothing here is an anchor.

**It is controlled by `selected` and uncontrolled without it.** A tab press has to change what is
showing whether or not the application is holding the answer, so the component keeps its own and
`selected`, where it is given, wins over it on every render.

**Every panel is rendered and the unselected ones carry `hidden`**, so a trip to another tab and back
keeps whatever a panel had in it — a half-filled form, a scroll position.

The keyboard, which is the WAI-ARIA tabs pattern:

- **selection follows focus** — this is *automatic activation*, so an arrow key moves the caret to
  the next tab and selects it in the same motion, and a reader arrowing along the row sees each
  panel as they pass it;
- **ArrowLeft** and **ArrowRight** move along the row and **wrap** at both ends; **Home** and **End**
  go to the first and the last;
- the caret lives in exactly one tab — the selected one is `tabindex="0"` and every other is `-1`,
  so a Tab press enters the row at the tab in force and the next one leaves the row altogether;
- the panel is `tabindex="0"`, which is what a Tab press out of the row lands on and the only way
  into a panel whose content has nothing focusable in it.

Refused: a `tabs` that is not a list, an empty one, an item that is not a record or carries no text
`id` or `label`, two items naming the same `id`, and a `selected` or an `initial` naming no tab.

## EmptyState

| prop | default | what it is |
|---|---|---|
| `title` | `"Nothing here"` | |
| `detail` | `null` | |
| `children` | `[]` | what to do about it |

`role="status"` — polite. `Problem` is the one that interrupts.

## Problem

An [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) problem document, rendered for a person.

| prop | default | what it is |
|---|---|---|
| `problem` | `null` | the whole document: `type`, `title`, `status`, `detail`, `instance`, `errors` |
| `title` | `null` | overrides the document's |
| `detail` | `null` | overrides the document's; this is the sentence |
| `status` | `null` | overrides the document's |
| `errors` | `[]` | overrides the document's `errors` or `mismatch` |
| `reason` | `null` | a function turning one row into a sentence |

`type` and `instance` are shown to nobody: they are for a machine and for a log. With nothing to say,
**nothing is rendered** — which is what lets a page write `<Problem detail={note}/>` unconditionally.

The default `reason` — exported as `problemReason` — reads a row's own `detail`, then
`{ path | pointer | name, wanted, got }`, and says *"title is missing"* for a `got` of `"nothing"`.

## Live

| prop | default | what it is |
|---|---|---|
| `live` | `"polite"` | `"polite"` or `"assertive"` |
| `atomic` | `false` | |
| `children` | `[]` | |

**Rendered even when it is holding nothing**, which is the whole point: a screen reader watches
regions it already knows about, so a region created at the same moment as its text announces nothing.

## Toast

| prop | default | what it is |
|---|---|---|
| `messages` | `[]` | records carrying an `id` and a `text`, and optionally a `tone` |
| `live` | `"polite"` | |
| `onDismiss` | `null` | called with the message's id; with none, no button is rendered |
| `dismissLabel` | `"Dismiss"` | |

`tone` is `"info"`, `"good"` or `"danger"`. The `id` is what keys the row, so an arriving message
inserts one element.

## Form

| prop | default | what it is |
|---|---|---|
| `action` | `""` | |
| `method` | `"post"` | `"get"` or `"post"` |
| `enctype` | `null` | `"multipart/form-data"` for a form carrying a file |
| `csrf` | `null` | the token, written as a hidden field |
| `csrfName` | `"_csrf"` | |
| `onSubmit` | `null` | with none, the browser posts the form, which is the fallback |
| `label` | `null` | `aria-label`, for a page with more than one form on it |
| `children` | `[]` | |

**A `get` form carrying a `csrf` is refused**: a double-submit token is about a request that changes
something, and putting one on a search box would put it in the address bar of every search anybody
sent to anybody else.

**Three classes give a form a different shape**, and they are the library's own — hand one to
`class`, which is appended and never substituted.

| `class` | what it is for |
|---|---|
| `card` | the form is the thing on the page: a raised panel, its own border and its own padding |
| `m-doing` | one button and no fields — signing out, deleting a post — laid out inline |
| `m-search` | a search box in a header: one line, a pill on a sunken ground, and the field's label kept for a screen reader instead of printed over the box |

`m-search` is the one that reaches into `Field`'s own layout, and it is why a header's search box
does not need a `search` prop on `Field`.

## Field

| prop | default | what it is |
|---|---|---|
| `name` | `""` | |
| `label` | `null` | with none, the name |
| `kind` | `"text"` | the input's `type`; `"file"` is refused and names `FileInput` |
| `value` | `null` | **`null` leaves the attribute off**, which is what makes the field uncontrolled |
| `error` | `null` | rendered under the control, `aria-describedby` and `aria-invalid` wired to it |
| `hint` | `null` | rendered under the error |
| `required` | `false` | |
| `placeholder` | `null` | |
| `autocomplete` | `null` | |
| `id` | `null` | with none, `"f-" + name` |
| `onInput` | `null` | |

**A `required` field is marked with a `*` after its label**, drawn by the stylesheet from the
`required` attribute itself rather than from a second prop — so the mark and the browser's own
refusal to submit cannot come apart.

**A control is drawn as a well and comes up to the raised colour under the caret**, which is what
makes the field being filled in the lightest thing on the surface.

## TextArea

| prop | default | what it is |
|---|---|---|
| `name` | `""` | |
| `label` | `null` | |
| `value` | `""` | the **default** value — a textarea's text is what it started as |
| `rows` | `5` | |
| `error`, `hint`, `required`, `placeholder`, `id`, `onInput` | | as `Field` |

**A textarea is set in the reading face**, because what goes into it is a person's writing and
`Post` is about to publish it in that face.

## FileInput

| prop | default | what it is |
|---|---|---|
| `name` | `""` | |
| `label` | `null` | |
| `accept` | `null` | the `accept` attribute, and where the hint comes from |
| `maxSize` | `null` | bytes; `5242880` reads *"up to 5 MB"* |
| `hint` | `null` | with none, built from `accept` and `maxSize` |
| `error`, `required`, `id`, `onInput` | | as `Field` |

**The hint is built rather than written out again**, so the sentence a person reads and the `accept`
a browser enforces cannot disagree.

## Button

| prop | default | what it is |
|---|---|---|
| `kind` | `"button"` | `"button"`, `"submit"`, `"reset"` |
| `variant` | `"primary"` | `"primary"`, `"quiet"`, `"danger"` |
| `disabled` | `false` | |
| `onClick` | `null` | |
| `label` | `null` | `aria-label`, for a button whose content is an icon |
| `children` | `[]` | |

**`kind` defaults to `"button"` and not to `"submit"`, which is the opposite of HTML's default and is
deliberate**: a `<button>` inside a form with no `type` submits it.

## Actions

| prop | default | what it is |
|---|---|---|
| `children` | `[]` | the row a form's buttons stand in |

---

## Menu

| prop | default | what it is |
|---|---|---|
| `items` | `[]` | records carrying an `id`, a `label` and optionally an `onChoose`, a `disabled` and a `danger`, and there has to be at least one |
| `label` | *required* | what the button says |
| `align` | `"start"` | which edge of the button the list hangs from — `"start"` or `"end"` |
| `id` | `"m-menu"` | what the button, the list and every item are identified by |

**It is the control for an ACTION, which is what separates it from every other list-shaped control
here.** A filter, a sort order and a page number are values that stay chosen and can be changed back,
so `TagList`, `SortControls`, `Segmented` and `Pagination` are all anchors that work on a page whose
script never ran. A menu's rows happen the moment they are pressed, and `onChoose` is called with the
item's `id`.

**The whole list is rendered and carries `hidden`**, so a server sends what the actions are and a
hydrating page has nothing to correct. Only the *opening* needs a browser, which is what separates it
from `Confirm` — a modal renders nothing at all without a document.

**A disabled item carries `aria-disabled` rather than `disabled`**, so it is still announced and still
says what it is called; no arrow key stops on it and no press chooses it. A `danger` item wears the
library's one colour for *this cannot be taken back*.

The keyboard, which is the WAI-ARIA menu button pattern:

- **the button** — **ArrowDown**, **Enter** and **Space** open the menu on the first item and
  **ArrowUp** opens it on the last;
- **inside the list** — **ArrowDown** and **ArrowUp** move and **wrap**, skipping disabled items;
  **Home** and **End** go to the first and the last;
- **Enter** and **Space** choose, which calls `onChoose(id)`, closes the menu and gives the caret back
  to the button; **Escape** closes and gives the caret back without choosing;
- **Tab** closes and is otherwise left to the browser, so the caret carries on out of the component
  the way it was going;
- every item is `tabindex="-1"` and the button is the one stop, so a menu of nine actions is one Tab
  press rather than ten.

**A click anywhere else closes it, and a click inside it is not stopped.** While the menu is open a
listener sits on the document's `<body>` and climbs from the click's target to the nearest element
carrying `data-m-menu`, which is the menu's root; the menu stays open only where that attribute is
this menu's `id`. Nothing inside the menu stops a click, so a handler further up the page still sees
every one. A second `Menu`'s button is inside a different root, which is what lets it close the first
one on the way past — so two menus on one page need two `id`s, which their ids already require.

Refused: an `items` that is not a list, an empty one, an item that is not a record or carries no text
`id` or `label`, an item whose `onChoose` is not a function or whose `disabled` or `danger` is not a
boolean, two items naming the same `id`, a missing `label`, and an `align` that is neither word.

---

## Tooltip

| prop | default | what it is |
|---|---|---|
| `text` | *required* | the words, which have to say something |
| `placement` | `"top"` | which side of the trigger the note is on — `"top"`, `"bottom"`, `"start"` or `"end"` |
| `delay` | `300` | how many milliseconds a pointer waits before the note appears |
| `id` | `"m-tooltip"` | what the note is identified by, and what `aria-describedby` points at |
| `children` | *required* | the trigger, and there is exactly one of it |

**It is a description of its trigger and it holds nothing of its own.** The words say again, at more
length, what the control already says — what an icon button does, what an abbreviation stands for.
Anything only the tooltip knows is information a reader on a phone never sees and a reader on a
keyboard sees only where the caret goes, so it belongs in the page instead: a `Field`'s `hint`, an
`EmptyState`, a `Problem`. Nothing in a note can be pressed or selected.

```slate
<Tooltip text="Delete this thread"><Button variant="danger" label="Delete" onClick={remove}/></Tooltip>
```

**The trigger is the single child and it comes back unchanged but for one attribute.** Where it is a
plain tag it is given `aria-describedby` pointing at the note, which is what makes the words a
description of the control; where it is a text child or a component of the application's own — an
attribute handed to either is nowhere at all — the wrapper carries it instead.

**The note is rendered and carries `hidden`**, so a server sends the description and a hydrating page
has nothing to correct. Only the *showing* needs a browser, which is `Menu`'s arrangement rather than
`Confirm`'s.

What shows and hides it:

- **a pointer entering** shows it after `delay` and **a pointer leaving** hides it at once — the wait
  is what keeps a note from flashing open on the way past every control on a toolbar;
- **the caret arriving** shows it immediately and **the caret leaving** hides it, a caret being
  somewhere on purpose;
- **Escape** hides it while it is shown and **leaves the caret exactly where it was** — a tooltip is
  something that appeared beside the reader, not a place the reader went, which is the whole of what
  separates this from `Menu`;
- the events are on the wrapper rather than on the trigger, the trigger being an element this
  component did not write.

**It does not measure anything, so it does not reposition at a viewport edge.** `placement` says which
side the note is on and the stylesheet puts it there; a note on the `end` of a control against the
edge of the window runs off it, and the answer is naming another side. On a screen narrower than
26rem the two side placements go underneath instead, there being no room beside anything.

Refused: a `text` that is not text or is empty, a `placement` that is none of the four words, a
`delay` that is not a whole number of milliseconds or is below zero, an `id` that is not text, and no
child or more than one child.

---

## Confirm

| prop | default | what it is |
|---|---|---|
| `open` | `false` | whether the question is being asked |
| `title` | — | the question, and it is required |
| `detail` | `null` | the sentence under it, usually what cannot be undone |
| `confirmLabel` | `"Confirm"` | the destructive answer |
| `cancelLabel` | `"Cancel"` | the safe one |
| `tone` | `"danger"` | `"primary"`, `"quiet"`, `"danger"` — the confirm button's variant |
| `onConfirm` | `null` | |
| `onCancel` | `null` | Escape, the backdrop, and the cancel button all reach this |
| `id` | `"m-confirm"` | what the title and the detail are identified by, for `aria-labelledby` |

**It renders nothing at all where there is no document — open or closed.** A modal is script-only: it
exists to interrupt, and interrupting is something only a running page can do. A server rendering the
same tree emits nothing, and the page's no-script answer to a destructive action is the plain form it
was always going to submit. Every other component in this library renders on both hosts.

**It goes through a portal into the document's `<body>`**, which is what lets a `Confirm` written
inside a list row escape the row — a row with an `overflow`, a `position` or a `z-index` of its own
would otherwise clip the panel or stack something over it.

**It is not a native `<dialog>`.** `dom` has no `showModal`, so there is nothing to open one
with; what is here is a backdrop and a panel carrying `role="dialog"` and `aria-modal="true"`, which
is what a browser gives a native dialog anyway.

The focus rules, which are the whole of what makes it a modal rather than a box:

- opening remembers what held the caret and puts it on the **cancel** button, which is the safe one;
- **Escape** and a click on the **backdrop** are `onCancel`; a click inside the panel is neither;
- **Tab** cycles the two buttons and leaves the page behind them alone;
- closing gives the caret back to what held it, if that element is still on the page.

---

## The words a prop may be

Each of these is exported, so an application rendering its own control over the same set does not
write the strings out again.

| | |
|---|---|
| `Themes` | `light dark` |
| `Sizes` | `small medium large` |
| `Shows` | `date moment` |
| `CardLevels` | `h2 h3 h4` |
| `PostLevels` | `h1 h2 h3` |
| `LiveManners` | `polite assertive` |
| `Tones` | `info good danger` |
| `FormMethods` | `get post` |
| `ButtonKinds` | `button submit reset` |
| `ButtonVariants` | `primary quiet danger` |

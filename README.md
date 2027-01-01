# Tests for litehtml

This repository contains tests for [litehtml](https://github.com/litehtml/litehtml).
Rendering tests depend on the environment. The currently supported Linux
distributions are Ubuntu 24.04 and Fedora 40.

## Requirements

Building the tests requires CMake 3.20 or newer, C99 and C++17 compilers,
pkg-config, and development packages for GTK3, GdkPixbuf, fontconfig, Cairo,
Pango and PangoCairo. `LITEHTML_PATH` must point to a litehtml source checkout
that provides the `litehtml_render2png` library target.

For Ubuntu, install the build dependencies with:

```shell
sudo apt-get install -y --no-install-recommends --no-install-suggests 
    build-essential cmake clang-tidy pkg-config libcairo2-dev libpango1.0-dev libgtk-3-dev
```

GoogleTest is fetched during configuration by default. To use installed
GoogleTest headers and libraries instead, configure with `-DEXTERNAL_GTEST=ON`.

## Running tests locally

From the root of this repository, run:

```shell
cmake -S . -B build -DLITEHTML_PATH=/absolute/path/to/litehtml
cmake --build build -j4
ctest --test-dir build --output-on-failure -j4
```

The renderer library is always built for the tests. To also build the
`render2png` executable, configure with `-DLITEHTML_BUILD_RENDER2PNG=ON`.
The executable is disabled by default and runs as
`build/render2png path/to/page.html output.png`.

## Running tests in Docker

The provided script builds and runs the tests in a container:

```shell
./run_render_tests.sh /absolute/path/to/litehtml 4
```

The arguments are the path to the litehtml checkout and the number of threads
to use for building and testing. The script reuses the `litehtml-build:latest`
image if it already exists. Rebuild that image after updating the Dockerfile:

```shell
docker build -t litehtml-build:latest .
```

The `manage-tests` tool also reuses this image.

## Running tests from the litehtml repository

From a litehtml checkout with a compatible test-suite pin:

```shell
cmake -S . -B build-tests -DLITEHTML_BUILD_TESTING=ON
cmake --build build-tests
ctest --test-dir build-tests/litehtml-tests-build --output-on-failure
```

This workflow fetches a pinned commit of this repository, so it does not use
local or newly published changes until the pin is updated. Build this checkout
directly as described above to test local changes.

## 2D transform regressions

`render/transform-search-icon.htm` reduces the Harvard search field's
`top:50%; transform:translateY(-50%)` centering. It covers different field/icon
sizes, auto-height wrappers, padding/borders, and a custom-property/math offset.

`render/transform-translate.htm` covers 2D translation syntax, lengths,
percentages, relative units, math, chained functions, `translate3d()` (the z
coordinate is parsed and ignored), inheritance, unchanged normal flow, and
`none`/invalid-declaration controls. Its unsupported-function case checks that a
list mixing `translate` with the unsupported `rotate3d()` is ignored entirely,
rather than partly applied. Chrome supports `rotate3d()`, so that one case is
intentionally excluded from subject/reference geometry checks.

`render/transform-translate-context.htm` covers nested translation, clipping,
stacking, and absolute/fixed descendants of translated containing blocks,
including zero translations and padded/bordered ancestors.

The first three use independent, explicitly positioned reference pages in
`render/support/`, without transforms. Generate their golden PNGs from those
references with `build/render2png`. Supported-case subject/reference geometry
was cross-checked in Chrome.

`render/transform-rotate.htm`, `render/transform-scale.htm`,
`render/transform-skew.htm` and `render/transform-matrix.htm` cover the painted
2D functions: angle units, clockwise rotation, percentage and negative scale
factors, skew angles, affine matrices, default and explicit origins, composition
order (including translate), padding/border reference boxes, nesting, upper-case
function names, and invalid argument lists. `render/transform-origin.htm` covers
all keyword forms (including swapped order and single-axis keywords), lengths,
percentages, `initial`/`unset`/`inherit`, invalid values, and the rule that an
origin does not affect translations. `render/transform-invalid.htm` covers
unsupported 3D functions, malformed argument lists, the 32-function limit, the
CSS-wide keywords, an upper-case function-name control, and the documented
limitation that internal table boxes are not transformable (that row is excluded
from the Chrome comparison). `render/transform-stacking.htm` covers stacking
contexts, z-index order, negative z-index children, and absolute/fixed
descendants of painted transforms, including nested transformed ancestors.

`render/transform-overflow-clip.htm` covers overflow clipping with painted
transforms: scaled and rotated children, a rounded clip, a transformed clip box
clipping an untransformed oversized child, a nested transformed clip ancestor
(its clip must not be distorted by the inner transform), a single-axis
`overflow-x: clip` band with a rotated child, an `overflow: visible` control and
a three-card row with rounded `overflow:hidden` thumbs. Its golden was
generated with `build/render2png`; solid-colour geometry was cross-checked
against headless Chrome.

`render/transform-overflow-clip-hover.htm` and its `.cfg` reproduce the Linuxiac
three-card images: moving the pointer over the cards triggers
`transform: rotate(5deg) scale(1.2)` on each `<img>`, while the rounded
`overflow:hidden` thumbnails keep the cards the same size and crop the images.

`render/bbc-news-topnav-hover.htm` reproduces the BBC News top navigation wrapper:
its `overflow-x: hidden` wrapper computes `overflow-y: auto`, and the
absolutely positioned divider with `transform: translateY(-50%)` must not add a
spurious vertical scroll range or overlay scrollbar while hovering a menu item.
`render/scrollbar/transform-absolute-contained.htm` isolates the contained
absolute transformed box with no bar, and
`render/scrollbar/transform-absolute-overflow.htm` is the control where a
post-transform box extends the scroll range and still shows its thumb. Goldens
were generated with `build/render2png`; the same scroll-range and overlay-bar
behavior is checked by `litehtml/tests/stacking_context_test.cpp` and
`litehtml/tests/scrollbar_test.cpp`.

These goldens were generated with `build/render2png`. Painted-transform geometry
was cross-checked against headless Chrome; only antialiasing (±1 px) differs,
apart from the intentionally unsupported cases noted above.

## Linuxiac header layout regressions

`render/container-auto-margins.htm` covers horizontal auto margins on block-level
grid and flex containers: centering, a single auto margin, border-box sizing,
max-width constraints, and overflowing widths. Inline-level and floating
containers remain start-aligned.

`render/image-height-intrinsic-header.htm` covers an auto-width logo whose
definite height is inherited from its link. Its intrinsic width must reflect
that height and its aspect ratio, so nested grid/flex headers leave enough room
for an adjacent wrapping icon strip. Square and non-square logos are covered;
a narrower strip must still wrap.

Both use fixed 800x600 viewports and independent reference pages in
`render/support/`, with explicit margins or positions rather than the behavior
under test. Their golden images come from those references through `render2png`.
The geometry was cross-checked against Chrome; only border-corner antialiasing
differs in the margin test.

## Horizontal direction regressions

`render/direction-flex.htm`, `render/direction-grid.htm`, `render/direction-table.htm`, and
`render/direction-logical.htm` cover RTL layout, LTR overrides, and logical/physical property
precedence. Their goldens come from independent positioned reference pages in `render/support/`;
subject and reference images were cross-checked in Chrome. Text and vertical writing are excluded.
Scrolling, collapsed borders, positioned grid areas, and dynamic direction changes are covered by
the litehtml native tests.

`render/css-multicol/rtl-columns.htm` and `render/css-multicol/rtl-fragmentation.htm` cover
multi-column layout in RTL: the first column starts at the inline-start (right) edge, including
when fewer columns are used than `column-count`; `column-fill: auto` fills right to left;
`column-rule` gaps, `column-span: all`, and an LTR control are included. The fragmentation page
covers sliced and cloned block decorations, nested clones, and inline backgrounds split across
RTL columns. Both goldens come from `render2png` and were cross-checked against Chrome (only
text line breaking differs).

## Multi-column shrink-to-fit intrinsic width

`render/css-multicol/intrinsic-width.htm` covers shrink-to-fit multi-column containers with
absolute, inline-block and float positioning, `column-count` 2 and 3, column gaps, and a
`column-width` floor combined with a definite count. `render/cbs-nav-flyout.htm` (plus its
`.cfg` hover position) reproduces the CBS News navigation flyout: a `column-count: 2` absolute
popup with 16px padding, a 1px border and `min-width: 164px` items must be 362px wide rather
than the 198px single-column intrinsic width. Both goldens come from `render2png`; box geometry
was cross-checked against headless Chrome. `litehtml/tests/multicol_layout_test.cpp` checks the
same widths, gaps, `column-span: all` spanners, min/max-content contributions, and single-column
controls deterministically.

## Details disclosure

`render/bbc-news-nojs-menu.htm` reproduces the BBC News no-script navigation menu: a closed
`<details>` renders only its summary hamburger icon, and `render/bbc-news-nojs-menu-click.htm`
uses its `.cfg` summary click to verify the 320px menu opens. `render/details-disclosure.htm`
covers closed/open/nested details, first-summary activation, author display overrides and
`[open]` styling, while `render/details-close-click.htm` verifies clicking an open summary
closes it. Goldens were generated with `build/render2png`; BBC menu geometry was cross-checked
against headless Chrome with JavaScript disabled at 800x600. `litehtml/tests/details_test.cpp`
and `litehtml/tests/style_match_test.cpp` check the layout, click toggling and dynamic
`[open]` selector invalidation deterministically.

## Indefinite flexible grid rows

`render/grid/grid-indefinite-fr-row-span.htm` checks an auto-height grid with
`grid-template-rows: min-content minmax(0, 1fr)` and a side item spanning both rows,
verifying that the flexible row receives its item's max-content height. `render/bbc-news-index-grid.htm`
reproduces the section boundary on the BBC News index page where the top-stories grid is
followed by the row containing the Boko Haram headline. Goldens were generated with
`build/render2png`; box geometry was cross-checked against headless Chrome at 800x600.
`litehtml/tests/css_grid_test.cpp` checks the spanning-item case and a flex factor below one.

## Percentage-height images in flex-nested grids

`render/css-grid/replaced-element-percentage-height-in-grid-nested-in-flex-001.html` and
`render/css-grid/replaced-element-percentage-height-in-grid-nested-in-flex-002.html` check
that a percentage-height image resolves against its grid area, not the whole grid. Both render
a 100px green square, matching Chrome. `litehtml/tests/css_grid_test.cpp` also checks the row
positions, intrinsic image size, fixed rows, constraints and indefinite-height grids.

## Physical overflow regressions

`render/overflow-axes.htm` covers single-axis clipping at the padding edge, cross-axis computed
values, shorthand order and validation, cascade and custom-property substitution, float
containment with `clip` versus `hidden`, and flex/grid automatic minimum sizing on each axis.
`render/overflow-axes-wheel.htm` sends a diagonal wheel event to an `overlay`/`clip` box and checks
that only the horizontal axis scrolls.
Generate the 800x600 goldens by rendering the explicit-geometry references in `render/support/`.

Two existing goldens reflect the new behavior: `css21/fixed-table-layout-009.htm` clips text
at the padding edge, and `css-grid/grid-items/grid-item-minimum-size-single-axis-scroll-container.html`
no longer includes an extra 100px of blank height from the scrollable grid row.

`render/scroll-ensure-visible.htm` uses the `ensurevisible` render2png key to scroll an
`overflow: hidden` container so a middle target is at the scrollport top.
`render/scroll-ensure-visible-nested.htm` covers nested hidden scroll containers with padding and
borders, `render/scroll-ensure-visible-axes.htm` covers simultaneous vertical and horizontal
revealing, and `render/scroll-ensure-visible-clip.htm` confirms an `overflow: clip` container is not
scrolled.

`render/focus-scroll-overflow.htm` uses keyboard-origin focus to reveal a link below the visible
area of an `overflow: hidden` container; `render/focus-scroll-overflow-input.htm` covers an input,
`render/focus-scroll-overflow-nested.htm` covers nested hidden containers, and
`render/focus-scroll-overflow-mouse.htm` confirms mouse-origin focus does not scroll the container.

`render/scroll-keyboard.htm` uses the `keyscroll` render2png key after a click inside an
`overflow: auto` container to scroll it down by 40px, and `render/scroll-keyboard-focus.htm`
checks Page Down after keyboard focus tracks the focused link's container;
`render/scroll-keyboard-home.htm` pre-scrolls with a wheel event and returns to the top with Home,
`render/scroll-keyboard-horizontal.htm` scrolls a horizontal container right, and
`render/scroll-keyboard-none.htm` confirms the key scrolls nothing without a tracked container.

## Percentage max-width image regressions

`render/image-percentage-max-width-flex.htm` reduces the Linuxiac article-list
layout: a percentage-capped image wrapper inside nested flex containers must
not force its ancestors to the image's natural width. It covers two available
widths, an enclosing grid, and a square-image control.

`render/image-percentage-max-width-intrinsic.htm` checks that cyclic percentage
maximum widths allow replaced content to shrink while retaining padding,
margins, and an explicit minimum width in its min-content contribution.
Fixed maximum widths and max-content sizing remain unchanged.

`render/image-percentage-max-width-specified.htm` checks that an explicit
CSS width or HTML width attribute does not overwrite that compressible
min-content contribution. It covers table/inline-block ancestors, widths
larger and smaller than the natural image width, an explicit minimum width,
and unchanged max-content and fixed-max-width controls.

All three use fixed 800x600 viewports and independent explicit-size reference pages
in `render/support/`. Their golden PNGs are generated from those references
with `build/render2png`; subject/reference geometry was checked in Chrome.

## Percentage flex-basis in row containers

`render/flex-percentage-basis-support-box.htm` reduces the Linuxiac Support Me
box at two sidebar widths. A non-growing `flex-basis:100%` item with
`min-width:0`, border-box sizing, padding, and dashed borders must fill its
auto-width block flex container without collapsing or wrapping one word per line.
Its percentage-capped, explicitly sized image must also shrink inside its
table figure and inline-block link instead of covering the box's right border.

`render/flex-percentage-basis-row.htm` checks fractional and calculated
percentage bases in auto-width, percentage-width, padded border-box, and
max-width-constrained containers. Fixed, auto, content, and shrink-to-fit
inline-flex controls preserve the other sizing paths. Percentage bases use the
container's resolved inner width, even when its CSS width is not an absolute
length.

Both use fixed 800x600 viewports. Their golden PNGs come from independent
explicit-width, non-flex reference pages in `render/support/`, rendered with
`build/render2png`. Subject/reference geometry was cross-checked in Chrome.
The support-box reference uses integer-pixel image sizes; Chrome's border
rounding at fractional display scales can differ by less than one pixel.
The untouched Linuxiac fixture was also checked at actual 1200, 1400, and
1600px viewports: the support box is 320px wide, matching the sidebar and
neighboring widgets, with a 268px content width after padding and borders
and a 268x134px image contained within it.

## Flex percentage content-box sizing

`render/flex-percentage-width-column.htm` reduces the GitHub issues page: a
column flex container with percentage width, border-box sizing, padding, and
non-stretched items must resolve a `width:100%` child against its content box,
not its border box, so the child does not overflow into the padding.

`render/flex-percentage-min-max-row.htm` covers percentage `min-width` and
`max-width` on row flex items inside a padded border-box container. Both use
fixed 800x600 viewports. Their golden PNGs are generated with
`build/render2png`; the geometry was cross-checked in Chrome.

## Multi-line column shrink-to-fit width

`render/flex/multiline-shrink-to-fit.htm` covers column flex containers with
`flex-wrap: wrap` and shrink-to-fit width. The four cases keep a 100px width when
the height is auto, become 200px when `height: 30px` wraps items into two columns,
stay 100px inside a 150px containing block while auto-height, and become 150px when
`height: 35px` wraps a second column and fit-content clamps the max-content 200px
width to the containing block. The golden was generated with `build/render2png`;
box geometry (widths 100/200/100/150 and the 5px bottom strip) was cross-checked
against headless Chrome. `litehtml/tests/css_math_test.cpp` also covers max-height
wrapping, `column-gap` between generated lines, `nowrap`, and the min-content floor
deterministically.

## Custom-property initial values and constrained content

`render/custom-property-initial.htm` covers the guaranteed-invalid initial value
of a custom property: direct and aliased `initial` values select `var()` fallbacks
and block inherited values, including when an invalid alias is used by a
descendant. It also checks inheritance, cascade priority, missing variables,
case-insensitive `initial`, and valid empty/string values that must not select
fallbacks.

`render/custom-property-theme-width.htm` reduces the Linuxiac theme's
`--true: initial` / `--false: ""` switch pattern. Its heading and image rows
check centered viewport/percentage widths and a maximum-width clamp.

Both use fixed 800x600 viewports. Their golden images come from independent
explicit-width reference pages in `render/support/`, rendered with `render2png`;
the geometry was cross-checked against Chrome. The untouched Linuxiac fixture
was also checked with actual engine viewports of 1200, 1400, and 1600px. At
1400px both content blocks are 1260px wide with 70px side margins, matching
Chrome.

## Positioned percentage-padding regressions

`render/positioned-percentage-padding-*.htm` and
`render/fixed-percentage-padding.htm` cover containing-block padding bases,
static offsets, exact-width layout, and replaced images. Their `.cfg` files
fix the viewport at 800x600. The sibling golden images are rendered from
independent pixel-sized reference pages in `render/support/`, verified to
match the subject pages in Chrome. The runner compares the golden PNGs;
it does not evaluate the HTML `rel=match` links.

## Positioned auto-height after width resolution

`render/abspos-auto-height-opposing-insets.htm` covers absolutely positioned
boxes with `left:0; right:0` whose resolved width changes their auto height:
both vertical insets auto, bottom-anchored, top-anchored, both vertical insets
definite (fill control), and an explicit-height control. The page uses
fixed-size flex cells and solid fills; its non-white content matches Chrome
pixel-for-pixel at 800px (`python3 render.py --repo . -w 800 --no-bestfit`).

`render/mdn-nav-menu-auto-height.htm` condenses the MDN header dropdown that
exposed the bug: an absolutely positioned panel spans the wider menu from a
narrow menu tab and contains a three-column grid of definition lists. Its auto
height must come from the final resolved width rather than the narrow static
layout pass, so the panel ends directly after its columns. The Ahem text is
transparent and drives only line wrapping; its non-white content also matches
Chrome pixel-for-pixel at 800px.

Both pages use fixed viewports (`bestfit: false`). Their goldens were generated
with `build/render2png` and cross-checked against Chrome with `render.py` using
the repository fonts.

## Inline break and line-height regressions

`render/inline-break-heights-*.htm` covers consecutive, leading, and trailing
breaks, nested inline fonts, explicit line-height, vertical alignment, and
whitespace/alignment at forced breaks. The three pages exercise
quirks, limited-quirks, and standards modes with the suite's Ahem font. In the
first two modes all eight boxes in the first row have equal heights; in
standards mode the larger parent font makes the last pair taller.

Their golden images come from Chrome through `render.py --repo . -w 800`,
using the sibling viewport configs, and are converted to RGBA for the runner's
byte comparison. Existing references affected by the corrected standards-mode
strut, per-inline half-leading, and resulting baselines were also checked
against Chrome and refreshed with the test renderer. These retain the test
renderer's font rasterization and whole-pixel font metrics; they do not
rebaseline unrelated Chrome/litehtml differences.

## Block-in-inline fragments

`render/css21/inline-box-001.htm` and `render/css21/inline-box-002.htm`
cover CSS 2.1 §9.2.1.1 box generation when an inline box contains an in-flow
block box. The first test verifies that the split inline box keeps its start
border on the first fragment and its end border on the last fragment, leaving
the facing edges open. The second verifies that relative positioning on the
inline box translates the contained block box together with the inline
fragments. Their goldens come from `build/render2png`; the border and
solid-colour box geometry was cross-checked against headless Chrome with
`render.py --repo . -w 800 --no-bestfit` (text rasterization differs, so the
goldens retain the test renderer's output).

## Fragmented backgrounds and box-decoration-break

`render/inline-background-{slice,continuity}.htm`,
`render/inline-decoration-break-clone.htm`, and
`render/css-multicol/box-decoration-break-{slice,clone}.htm` cover continuous
background positioning under the default `slice` value and independent
decorations under `clone`. Coverage includes images crossing a line break,
repeat phase, percentage sizing, contain/cover, gradients, multiple layers,
origin/clip boxes, nested and empty inlines, forced breaks, margins, rounded
borders, shadows, and nested column fragments. Clone tests also check that
repeated padding and borders affect line fitting and column balancing.

The pages use Ahem and fixed 800x600 viewports. The continuity golden comes
directly from Chrome and matches litehtml exactly. The other four goldens
come from independent, unfragmented reference pages in `render/support/`:
explicit windows onto one long decorated box for slice, and individually
sized decorated boxes for clone. They use the test renderer's existing
border/shadow rasterization. Their geometry was cross-checked against Chrome;
Chrome currently fails to paint bottom-aligned background images in cloned
column fragments, so that case follows the independent reference instead.
The runner compares PNGs; it does not follow the HTML `rel=match` links.

The existing `css-multicol/breaking-blocks.htm.png` reference was refreshed
for the continuous dotted-border phase and sliced inline borders; its text
and layout are unchanged. Page fragmentation/pagination remains unsupported
and is not covered by these tests.

## Baseline of inline-level form controls

`render/form-control-baseline.htm` and `render/form-control-baseline-padding.htm` cover the baseline
of form controls in an inline formatting context (CSS 2.1 §10.8):

- a `<button>` uses its content baseline, while a replaced control that paints a vertically centred
  label uses the baseline of that label; both align their text with surrounding inline text;
- the label sits in the content box, so borders and paddings move the alignment baseline by the same
  amount and a padded control stays on the line baseline;
- controls without such a label — checkbox, radio, textarea, image input and listbox select — keep the
  replaced-element baseline at their bottom margin edge.

The second page uses the same label next to plain text with large paddings and borders. Both goldens
were checked against Chrome: in every row the control's label glyphs and the surrounding text occupy
the same pixel rows. The golden of `render/button-inline-content.htm` was refreshed because its
text-only `#wide` button now sits on the line baseline of the adjacent content buttons.

## Form control shape when stretched

`render/form-control-shape.htm` covers checkbox and radio painting when their CSS box is not square:
200x100 and 100x200 controls keep the full layout box, while the container draws the native control
in a square/circle of the shorter side centred in it, matching Chrome. Default-size (13x13) checked
and unchecked controls stay on the page as a control for the unchanged square case. The golden was
generated with `build/render2png`; the painted extents and control placement were cross-checked
against headless Chrome at the same 800 px viewport, while native border rasterization differs, so
the golden comes from litehtml.

## `appearance` values and control drawing

`render/appearance/controls.htm` covers `appearance: auto` versus `none` on checkboxes and
radios (checked/unchecked, disabled, default 13px size, and stretched non-square boxes), dropdown
selects (marker and selected-label width), listbox rows, text input/textarea/button content.
`render/appearance/values.htm` covers the initial `auto` value, legacy keyword rejection,
declaration ordering (`none` then invalid, invalid then `none`), CSS-wide `inherit`/`initial`/`unset`,
and the no-op on a non-control.

The goldens are generated with `build/render2png`. `appearance: auto` invokes the container's full
`draw_checkbox`/`draw_radio` callbacks; container default sizes come from `get_checkbox_size` /
`get_radio_size` (13x13 in the Cairo container) and CSS width/height override them per axis.
`appearance: none` skips those callbacks and uses author CSS only. The built-in stylesheet supplies
no border, background, width or height for checkbox/radio, so unstyled `appearance: none` controls
are invisible. The goldens of `form-control-baseline.htm`, `focus-checkbox-keyboard.htm`,
`acid1.htm` and `css21/c5526c-display-000.htm` were refreshed for the new container-drawn native
checkbox/radio controls.

## Text indent of buttons and replaced control labels

`render/form-control-text-indent.htm` covers `text-indent` in normal `<button>` content layout
and in the label painter of a button-like `<input type=submit|reset|button>`:

- the label's first line box starts at the indent, so a `<length>` indent is part of the control's
  shrink-to-fit width and moves the centred label by the full indent (a negative indent shrinks the
  box and moves the label left);
- with a definite width the label is centred in the line box left after the indent, so it moves by
  half of the indent;
- a percentage indent contributes nothing to the intrinsic size and resolves against the final
  content width;
- a button with visible overflow paints a label shifted outside its box, while a button with clipped
  overflow and a button-like input clip it at the padding box.

The boxes use explicit paddings, borders and fonts so their geometry can be compared with Chrome.
The golden comes from `render2png`, because the page contains text; the label offsets relative to
each control box were cross-checked with headless Chrome at the same 800 px viewport.

## Button content layout

The [HTML button definition](https://html.spec.whatwg.org/multipage/form-elements.html#the-button-element)
labels a button by its contents, not by its type or submission value. The
[suggested rendering rules](https://html.spec.whatwg.org/multipage/rendering.html#button-layout)
require a formatting context, button-specific display behavior and fit-content auto sizing.

- `render/button-empty-content.htm` covers all button types, comments, collapsed whitespace,
  empty/hidden descendants, preserved spaces, breaks and submission values.
- `render/button-default-empty{,-quirks}.htm` checks the default 16x6 empty-button box in
  standards and quirks modes, with native painting replaced by a solid fill.
- `render/button-content-layout.htm` compares plain and nested text, whitespace, wrapping,
  line-height, vertical centering, overflow, text-indent and actual/empty content baselines.
- `render/button-layout-modes.htm` covers display normalization, generated content, contents,
  flex/grid content and item sizing, and absolute positioning with opposing insets.

These five goldens come directly from system Chrome at device scale 1, using `render.py --repo . -w 800`,
and are padded with white to the fixed 800x600 viewport and converted to RGBA.
Explicit Ahem metrics and solid fills avoid font and border-rasterization differences; border and
background colors match so Cairo's border joins cannot change corner pixels.

Existing button-content, focus, form-control, flex intrinsic-contribution and table-height references
affected by the corrected layout were refreshed with `render2png` after reviewing the button
geometry against Chrome. These retain Cairo/Pango text and border rasterization; the focus
references also retain their configured keyboard/mouse actions.

The default `<button>` theme approximates Chrome on Linux: its one-pixel painted border plus padding
reserves the same space as Chrome's native border area. Native painting is not a CSS conformance
requirement, and author overrides use ordinary CSS boxes. Buttons, inputs, selects and textareas
share a default of 13.333333px Arial. In `render/form-control-default-font.htm` the first two
rows should look identical; the last row uses an explicit author font.

## Overflow clipping of out-of-flow boxes

`render/overflow-hidden-*` and the re-enabled `render/css21/abspos-overflow-*` tests cover the
CSS 2.1 §11.1.1 clipping rules:

- an absolutely positioned box is not clipped by the `overflow` of a **static** ancestor between it
  and its containing block (`overflow-hidden-absolute-child`, `overflow-hidden-absolute-deep`,
  `css21/abspos-overflow-001..009`, `012`);
- it is clipped by the `overflow` of its positioned containing block
  (`overflow-hidden-absolute-positioned-ancestor`);
- a fixed box is not clipped by any ancestor (`overflow-hidden-fixed-child`);
- in-flow boxes (including `position:relative`) stay clipped by every ancestor
  (`overflow-hidden-relative-child`).

The pages use only solid colour boxes, so their goldens are pixel-identical between `render2png` and
Chrome; the geometry was cross-checked with `render.py -w 800 --no-bestfit`. The `*.cfg` files pin the
viewport to 800x600 (`bestfit: false`) so the escaping boxes are visible.

## Sticky positioned boxes

`render/sticky-containing-block.htm` reduces the GitHub file-header overflow: a full-width top bar
is followed by a 768px content area (16px side margins), a zero-height `position:sticky` wrapper,
and an absolutely positioned bar with `width:100%`. The bar must resolve its percentage width against
the sticky wrapper and stop at `x=784`, leaving the right gutter instead of extending to the viewport
edge. The sticky wrapper also has `z-index:4`, so it paints above the content below it.

`render/sticky-stacking-context.htm` checks that sticky is recognized as a positioned box: a sticky
box with `z-index:auto` creates a stacking context that confines a positioned child with
`z-index:10` below a later sibling with `z-index:1`, and a sticky box with `z-index:2` paints above a
later in-flow sibling while keeping its normal-flow height.

Both pages use solid colour boxes and fixed 800x600 configs. Their goldens are rendered from
independent absolute-position reference pages in `render/support/` with `build/render2png`, and the
geometry was cross-checked against Chrome with `render.py --repo . -w 800 --no-bestfit`.
Scroll-time sticky offsets and clamping are not covered because they are not implemented.

## Segmented control centering and content-box percentage heights

`render/segmented-control-vertical-centering.htm` reduces the GitHub file-header segmented control
with `Preview`, `Code`, and `Blame` buttons in a 32px flex control. Its non-last items have an
absolutely positioned `::after` separator, buttons use `height:100%` with 4px padding (0 for the
pressed item), and the bordered `.content` flex span uses `height:100%` around a 22px Ahem label.
All three labels must share the same vertical center. This covers both the anonymous-block bug that
broke inline button percentage heights when an out-of-flow block child was present and the
border-box bug that resolved child percentages against the parent's padding box instead of its
content box.

`render/box-sizing-content-height.htm` compares equal-geometry `border-box` and `content-box`
parents, a nested `border-box` chain, and a 50%-height child. `render/inline-out-of-flow-percentage-height.htm`
checks that an inline-block `height:100%` child still fills a fixed-height block containing an
absolutely positioned `::after` divider, and that the divider is painted at its inset.

The three pages use fixed 800x600 configs. Their goldens are generated from independent
absolute-position reference pages in `render/support/` with `build/render2png`. Chrome geometry was
cross-checked with `render.py --repo . -w 800 --no-bestfit`: the two solid-colour pages match pixel
for pixel, and the segmented control matches box/separator/text positions with only the Ahem glyph
rasterization shifted by 1px between Chrome and Cairo while all three label centers stay aligned.
On `html/github-litehtml-using.html`, all three label line boxes now resolve to the same vertical
center inside the 28px segmented control while the page width remains 800px.

## Paint order of atomic inline-level boxes

`render/css21/inline-table-zorder-001..005.htm` (including the re-enabled `002` and `005`) and
`render/css21/inline-block-zorder-001..005.htm` cover the CSS 2.1 Appendix E §E.2 painting order:

- step 4 paints the backgrounds and borders of the in-flow, non-positioned block-level descendants
  before step 7 paints the inline-level content, so the inline-level box paints above a block
  background that overlaps it through a negative margin (`001`, `004`);
- within step 7 the inline-level boxes paint in tree order, so of two overlapping inline-level
  siblings the later one paints on top (`003`, `004`);
- step 7.2.1 treats an `inline-block` or `inline-table` — and, per CSS Display 3, an `inline-flex` or
  `inline-grid` — as if it created a new stacking context, so everything inside it, including its
  own block-level descendants, paints as one group in that inline pass instead of in the block pass
  before the parent's other blocks (`002`, `005`).

The pages only use solid colour boxes. The goldens of the two re-enabled tests were produced with
`render2png` and are pixel-identical to the `inline-table-zorder-001` and `inline-table-zorder-004`
goldens, which their `rel=reference` links point at.

## Opacity compositing

`render/opacity/` covers the CSS `opacity` property, which is composited by the container (Cairo
groups in `container_cairo`):

- `opacity-001.htm` — the number form over a red sibling; the layer is 20% blue, so the overlap is
  `#cc0033` (blue over red) and the uncovered part is `#ccccff` (blue over the white page);
- `opacity-002.htm` — the `20%` form around two overlapping opaque children; the overlap is
  `#ccccff`, proving the children are composited inside one layer and do not blend with each other;
- `opacity-003.htm` — nested `opacity: .5` layers multiply, so black over white composites to
  `#bfbfbf` (25%);
- `opacity-004.htm` — the opacity element is earlier in the tree but paints in the stack-level-0
  layer, above a later in-flow sibling (`#cc0033` in the overlap);
- `opacity-005.htm` — `opacity: 0` hides the element but does not remove it from focus: the `.cfg`
  focuses the invisible link and `.wrap:focus-within` turns the wrapper background yellow.

The solid-colour boxes and fixed colours make the expected pixels independent of fonts and of the
Cairo version, so the goldens can be checked against the values above.

## Blend modes

`render/blending/` covers `mix-blend-mode` (Compositing 1), which is composited by the container
(Cairo groups in `container_cairo`):

- `mix-blend-mode.htm` — all 18 keywords over a solid `#3366cc` backdrop with a `#cc8833` box, plus a
  swatch whose invalid `sideways` value is ignored and paints like `normal`; `plus-lighter` adds and
  `plus-darker`, which has no Cairo operator, is drawn normally;
- `mix-blend-mode-isolation.htm` — an element paints into one isolated group, so its children do not
  blend with each other; a blend mode creates a stacking context painted above a later in-flow
  sibling; blending happens after opacity; and a child blends with its opacity group's own backdrop.

The blend regions are solid-colour boxes, so their expected pixels are independent of fonts and of
the Cairo version, and the results match Chrome within ±1 per channel; the labels use the bundled
Noto fonts, and the new tests render byte-identically in the Docker image.

## Inline `vertical-align` with a length or percentage

`render/vertical-align-length-percentage.htm` covers CSS 2.1 §10.8.1: `vertical-align: 8px` raises an
inline box and a negative value lowers it, a percentage refers to the element's own `line-height`
(the page compares `25%` of the inherited line-height with `25%` of a 64px own line-height), a
`<sup style="vertical-align: 0.4em">` is raised by its own font size (the mail-newsletter superscript
case), an inline-block with `10px` moves its box, and a raised box makes its line taller, moving the
following block. The last row checks that a table cell still aligns at the baseline for a length
(CSS 2.1 §17.5.3), next to `top`, `middle` and `bottom` controls.

The CSS 2.1 nominal-length tests
`css21/vertical-align-{007,008,019,020,031,032,043,044,055,056,067,068,091,092}.htm` (px, pt, pc,
cm, mm, in, ex and their `+` forms) were enabled; their Ahem box geometry matches Chrome exactly.
The nominal-percentage tests `css21/--vertical-align-103/104.htm` still fail and stay disabled.

## Fixed table layout

`render/table-layout-fixed-*.htm` and the re-enabled
`render/css21/fixed-table-layout-*` tests (including `004`, `005`, `006`, `009`, `010`, `012`,
`013`–`016`) cover the CSS 2.1 §17.5.2.1 fixed table-layout algorithm:

- only first-row cells and `<col>` elements set column widths; later rows are ignored
  (`table-layout-fixed-first-row.htm`);
- a `<col>` width beats a first-row cell width, and `<colgroup>` widths are ignored
  (`table-layout-fixed-col-vs-cell.htm`, `table-layout-fixed-colgroup.htm`);
- a `colspan` cell's width is divided over the columns it spans
  (`table-layout-fixed-colspan.htm`);
- pixel column widths widen the table, percentage columns resolve against the table width, and
  auto columns share the remaining space (`table-layout-fixed-overflow-table.htm`,
  `table-layout-fixed-percent.htm`);
- an auto-width table falls back to the automatic layout algorithm
  (`table-layout-fixed-auto-width.htm`), including when the containing block constrains it.

The enabled `render/css21/margin-right-applies-to-{001..007,013,014}.htm` tests cover that
fallback: margins on internal table boxes (row groups, rows, columns, cells) do not apply, while a
table's own `margin-right` reduces the available width and the automatic algorithm shrinks the
numeric column widths instead of overflowing the table. Their box geometry matches Chrome.

The enabled CSS 2.1 min/max table sizing tests follow Chrome's behavior for the effects CSS 2.1
leaves undefined (§10.4, §10.7), guided by CSS Tables 3:

- `render/css21/max-height-applies-to-{001,002,003}.htm` cover row-group, header-group and
  footer-group height. Chrome treats a row-group `height` as a minimum for its rows and ignores a
  row-group `max-height`, so the box is 96×288 (matching the enabled `max-height-applies-to-004.htm`
  row test, whose golden is also 96×288).
- `render/css21/max-height-applies-to-{013,014}.htm` cover table and inline-table max-height:
  the specified 3in height is capped to 96px, while row/cell intrinsic content remains a floor.
- `render/css21/max-width-applies-to-{005,007}.htm` cover column-group and table-cell max-width:
  a column group keeps `width: 3in` as its min-content width (288×96, matching the enabled
  `max-width-applies-to-006.htm` column test), while a table-cell max-width clamps the specified
  cell width to 96×96.
- `render/css21/min-width-applies-to-{005,006,013,014}.htm` cover column/column-group and
  table/inline-table min-width: the 96px floor is distributed over the columns and the cell fills
  96×96.

All 11 goldens were generated with `build/render2png` and their box geometry was cross-checked
against headless Chrome. The 96×288 and 288×96 goldens intentionally follow Chrome rather than the
tests' "square" assertion text.

The pages use solid colour boxes and `bestfit: false` configs pinning the viewport to 800x600, so
their geometry is pixel-identical between `render2png` and Chrome (verified with `render.py`).

The goldens for `css21/float-applies-to-005..007`, `css21/font-applies-to-014`,
`css21/text-align-applies-to-014`, and `css21/text-indent-applies-to-013` were refreshed because their
`table-layout: fixed; width: 100%` tables now fill their containing block as browsers do.

The goldens for `css21/border-applies-to-007`, `border-color-applies-to-007`,
`border-style-applies-to-013`, and `border-style-applies-to-014` were refreshed for the corrected
auto-width fixed-layout table sizing; their box right edges now match Chrome.

A table cell's `height` is now a minimum row height (CSS 2.1 §17.5.3), so empty cells with a
declared height get painted backgrounds/borders and rows no longer collapse. Goldens in the
`css21/*-applies-to-*` family that relied on `td { height: … }` were refreshed for this corrected
behavior; their box heights were cross-checked against Chrome.

## Automatic table layout: spanning cells and repeated layout

- `render/table-colspan-width-order.htm` — the minimum and maximum widths of cells spanning several
  columns are distributed narrowest span first (grid order otherwise), so a wide span only adds what
  its columns still lack: a colspan=4 cell of 400px over a colspan=2 cell of 300px makes a 400px
  table, as does colspan=8 over colspan=2, and equal spans keep grid order. The first table was
  500px wide when the widths were distributed in grid order.
- `render/table-cell-valign-repeated-layout.htm` — a floated table inside a middle or bottom aligned
  cell is measured and then laid out again with the cell's laid out children kept; the vertical
  alignment must move the content from where it is instead of shifting it twice, so the header
  paragraph stays at the top of its cell and is not drawn over the rows below (the mail-newsletter
  header case). The `.cfg` keeps `bestfit` on so `render2png` renders the document twice.
- `render/css21/column-width-001.htm` and `column-width-002.htm` — a `<col>` width and a
  `<colgroup>` width each set the only column to `1in` even though the cell asks for `0.5in`; the
  larger width wins in automatic layout, so the orange column box matches the `1in` blue reference
  (`96x96` in both render2png and Chrome).

Their box geometry is pixel-identical to Chrome, and the new tests render byte-identically in the
Docker image.

## Table overflow clipping and the `rules` attribute

`render/css21/table-layout-002.htm` (`table-layout: fixed`) and `table-layout-003.htm`
(`table-layout: inherit` from the parent `div`) check that `overflow: hidden` on a table clips the
cell content (CSS 2.1 §11.1.1): the two 8-character Ahem cells of the 5em-wide table overflow their
40 px columns, and the table stops them at its own 80 px box instead of painting over the page. The
black table bar has to be exactly as wide as the black reference bar below it. Both pages render the
same and share identical goldens.

`render/css21/table-layout-applies-to-005.htm` covers the other half of the property: `table-layout`
does not apply to `display: inline-block`, so the anonymous table inside it uses the automatic
algorithm and gives both columns the width of the longest cell (10 Ahem characters = 160 px). The
320 px table overflows its 160 px inline-block and has to be as wide as the 20em blue reference bar.

`render/css21/table-columns-example-001.htm` checks the HTML `rules` presentational hint (HTML 4.01
§11.2.6) against the equivalent CSS: `.col1 { border-style: none solid }` in a `border-collapse:
collapse; border-style: hidden` table versus `<table rules="cols">`. Both halves must draw the same
vertical rules between the columns; the CSS half differs only in line width (3 px against 1 px).

These pages use solid colour boxes and Ahem text, so their goldens come from `render2png`; the box
geometry (table and bar widths, rule positions, cell sizes) is identical to Chrome, verified with
`render.py -w 800 --no-bestfit --repo .`. One documented difference remains in
`table-layout-applies-to-005`: litehtml sizes a line box that holds only atomic inline-level boxes by
the boxes themselves, so the line under the `inline-block` is 4–5 px shorter than in browsers (the
inline-block's baseline is its bottom margin edge here, and the block strut's descent — CSS 2.1
§10.8 — is not added). The bar widths, which the test asserts, are the same in both engines.

`render/css21/inline-table-002b.htm` (the `table-cell`-inside-`span` variant of
`inline-table-002a.htm`) checks that the anonymous `inline-table` generated around the cell stays in
the inline formatting context: `abcde` is one line, and a `display: block` box inside the cell does
not split the inline boxes around the table (CSS 2.1 §9.2.1.1, §17.2.1). Its golden is identical to
`inline-table-002a.htm.png`, like the `inline-table-zorder-002/005` pair.

## Table captions

`render/css21/caption-vs-table-box-001.htm`, `caption-vs-table-box-002.htm`,
`table-caption-002.htm`, `table-caption-003.htm` and `table-caption-margins-001.htm` cover the
CSS 2.1 §17.4 caption rules:

- a caption is a block box inside the table wrapper, outside the table border/padding box, with its
  own margin, border and padding (`caption-vs-table-box-001..002`, including `inline-table`);
- caption margins do not collapse with the table's margins (`table-caption-margins-001`);
- multiple captions and captions between rows are moved above the table in document order
  (`table-caption-002`);
- a caption between cells splits the anonymous rows, so the cells fall into separate rows
  (`table-caption-003`);
- a table without rows or columns still honours a specified width and height
  (`table-caption-margins-001`).

These are text-rendering tests, so their goldens come from `render2png`; box and line geometry was
cross-checked against Chrome with `render.py --no-bestfit -w 800 --repo .`. The goldens for
`css21/basic-css-table-001.htm` and `css21/basic-html-table-001.htm` were refreshed because the table
border no longer surrounds the caption.

## Negative margin collapsing

`render/css21/c411-vt-mrgn-000.htm` (re-enabled CSS 1/2.1 vertical formatting test) checks that
adjoining vertical margins collapse per CSS 2.1 §8.3.1: the largest positive margin plus the most
negative one. In the test's two-column table, `p.eight`'s `margin-bottom:-1cm` followed by `p.nine`'s
`margin-top:-1cm` collapses to `-1cm` (not the summed `-2cm`), so the left test column has the same
height and box positions as the right control column and the middle-aligned cells are identical.

## Margin collapsing

The previously disabled CSS 2.1 §8.3.1 margin-collapse regressions in
`render/css21/--margin-collapse-*.htm` (49 tests: the numeric collapse-through, clearance,
mixed-sign and nested-chain cases plus the `--margin-collapse-clear-*.htm` group, excluding the
paged-media test noted below) are re-enabled under their `margin-collapse-*.htm` names. Their
goldens were generated with `build/render2png` and the box geometry was cross-checked against
headless Chrome at 800x600 with `render.py`. They cover

- mixed positive/negative margin chains collapsing to the largest positive margin plus the most
  negative one, including nested empty wrappers;
- empty blocks collapsing through their own border edges, leading collapsed-through children
  joining the parent's top-margin chain, and collapsed-through descendants not inflating
  following-sibling positions or document bounds;
- clearance on self-collapsing blocks and cleared empty children, including a cleared
  collapsed-through block whose margins collapse with following siblings but not with the
  parent's bottom margin;
- relative and absolute descendants whose placement depends on a collapsed-through ancestor.

The deterministic unit coverage for these rules is in `litehtml/tests/table_layout_test.cpp` and
`litehtml/tests/inline_layout_test.cpp`.

Special cases:

- `render/css21/--margin-collapse-160.htm` remains disabled: it uses `page-break-after` and paged
  media, which litehtml does not paginate. Its continuous screen layout matches Chrome.
- `render/css21/margin-collapse-103.htm.cfg` sets `height: 152` so `render2png` does not clip the
  fixed-position green box at y=64px (the document height is 54px; the box is viewport-fixed).
- `render/css21/margin-collapse-164.htm` uses the CSS 2.1 §9.5.2 clearance result that matches the
  test's no-red reference; Chrome shows the other permitted result (a red strip), so the golden
  follows litehtml's no-red output.

## Clearance and collapsed margins

`render/css21/clear-clearance-calculation-001.htm`, `003`, and `004` cover the CSS 2.1 §9.5.2
clearance calculation together with §8.3.1 margin collapsing:

- `001` checks that clearance is not introduced when the cleared box's hypothetical top border edge
  is already below the relevant float.
- `004` checks equality at the float bottom: clearance is still introduced, its value is negative
  (`50px - 75px`), and the top margin does not collapse with the preceding sibling.
- `003` checks that an empty cleared block's margins collapse through to its following sibling and
  that its border edge is positioned as if it had a non-zero bottom border.

Their box geometry was cross-checked against headless Chrome at 800x600; the goldens are generated
with `render2png`. The existing goldens for `margin-collapse-clear-002.htm`, `003.htm`,
`page-container-005.htm`, and `flex/multiline-shrink-to-fit.htm` were refreshed to the Chrome-verified
positions so they no longer encode the old clearance offset (the clear paragraphs follow the
floats' bottom edges directly).

## Clear on inline-level boxes

`render/css21/clear-applies-to-008.htm` (re-enabled CSS 2.1 "Clear on inline elements" test)
checks CSS 2.1 §9.5.2: `clear` applies to block-level elements only, so the inline
`<span class="clear">A</span>` after the `float: left` block keeps `PASS` on a single line beside
the float instead of moving `ASS` below it. litehtml previously applied the inline `clear` when
creating the line box in `render_item_inline_context::new_box()`; `formatting_context::get_cleared_top()`
now ignores `clear` for inline-level boxes and keeps it for block-level boxes, floats and clearing
`<br>` breaks. The golden was generated with `build/render2png` and the single-line geometry was
cross-checked against headless Chrome with `render.py --repo . --no-bestfit -w 800`;
`litehtml/tests/inline_layout_test.cpp` covers cleared inline and inline-block boxes beside a
float deterministically.

## Table height algorithm and cell baselines

`render/css21/table-height-algorithm-001.htm`, `004`, `009`, `010`, `011`, `012`, `016`, `019`–`026`,
`029`, `031`, `032` cover the CSS 2.1 §17.5.3 height and `vertical-align` rules for tables:

- a table with `height: auto` is as tall as its rows plus cell spacing and borders, and a cell's
  `height` is a minimum row height (`001`, `004`, `009`, `010`);
- `sub`, `super`, `text-top`, `text-bottom` and `<length>`/`<percentage>` values of `vertical-align`
  on a table cell behave as `baseline` (`019`–`024`);
- cells with `vertical-align: baseline` share the row baseline, which is the largest distance from a
  cell-box top to its baseline; the remaining cells are placed at the top, middle or bottom afterwards
  (`011`, `012`, `016`, `029`);
- a cell's baseline is the baseline of its first in-flow line box or table row, and an `inline-table`
  uses the baseline of its first row (`025`, `031`, `032`);
- a caption does not move the baseline of the table it belongs to (`031`, `032`);
- a button's label defines the baseline of the control, so a button and a block next to it line up
  (`026`).

`render/table-baseline-nested-no-overlap.htm` checks that an empty anonymous context before a nested
table does not supply the cell baseline, and that rows grow to contain baseline-shifted cells.
Spanning cells use the aligned row heights and the spacing between rows; a cell's specified minimum
height is not increased merely because its content shifts to the row baseline.

`render/css21/table-valign-002.htm` (re-enabled dbaron test, "Table Cell Vertical Alignment with
Specified Height") checks that baseline alignment moves the cell *content*, not the cell box: the cell
background still covers the whole row, so the three floats produce a single yellow stripe across the
blue box. It is covered by the rule that internal table elements have no margins (CSS 2.1 §17.5) and
that a cell's content margins do not collapse through the cell (CSS 2.1 §8.3.1);
`render/table-cell-child-margin.htm` and `render/inline-block-child-margin.htm` check that rule
directly for a first child's `margin-top` and a last child's `margin-bottom` — the cell or
`inline-block` background covers those margins and the row/box includes them. Those two box pages use
only solid colour boxes, so their goldens are pixel-identical to Chrome (verified with headless
Chrome at the same viewport); `table-valign-002` contains text, so its golden comes from `render2png`
with the box geometry cross-checked against Chrome.

Tables inherit the font properties of their ancestors in standards mode (§6.2), so `em` lengths inside
a table resolve against the inherited font size. The HTML4-era reset of the table font
(`font-size: medium`, `font-weight: normal`, `font-style: normal`) is applied in quirks mode only,
matching Gecko.

These pages mix Ahem box tests with text-rendering tests, so their goldens come from `render2png`;
the box, row and baseline geometry was cross-checked against Chrome with headless Chrome using the
`fonts/` directory and `serif`/`sans-serif` aliases (see `render.py`).

The goldens for `render/acid1.htm`, `render/css21/c5526c-display-000.htm`,
`render/css21/floats-wrap-bfc-005.htm` and `render/table-flex-github.htm` were refreshed because their
tables now inherit the page font, and the goldens for `render/button-inline-content.htm`,
`render/button-inline-formatting.htm` and `render/focus-checkbox-keyboard.htm` because form controls
are baseline-aligned like in browsers. The goldens for
`render/css21/table-anonymous-block-014.htm` and `render/css21/table-caption-optional-002.htm` were
refreshed because the baseline of an `inline-table` is now the baseline of its first row.
The `empty-cells-applies-to-002`, `003`, and `005` and `table-height-algorithm-012` and `025`
goldens were refreshed for the corrected row heights; their visible content is unchanged.
`table-height-algorithm-014` was refreshed for the adjusted distribution of a specified table height
between rows when a cell spans them.

`render/table-flex-github.htm` was refreshed again once an inline box's horizontal padding and
borders started contributing to min-content: its `<code>` identifier now stays on one line instead
of wrapping its last character. The new golden is generated from the independent
`render/support/table-flex-github-ref.htm` reference and matches the subject page exactly.

## Tables as flex items

`render/flex/table-as-item-caption-*.htm`, `render/flex/table-as-item-specified-height-column.htm`,
`render/grid/table-caption-grid-item-stretch.htm` and the re-enabled CSSWG
`render/flex/table-as-item-*.htm` tests cover a table used as a flex or grid item. A table generates a
**table wrapper box** that contains the table box and the caption boxes, and the flex/grid item is that
wrapper (CSS 2.1 §17.4):

- the caption heights are part of the item, so a column flex container's grown main size is
  `caption height + table box height` (`table-as-item-caption-column-grow`,
  `-fixed-basis`, `-auto-height`, `-bottom`, `table-as-item-flex-cross-size`,
  `table-as-item-stretch-cross-size`, `-2`); a specified `min-height` is a minimum for the wrapper as
  well (`table-as-item-caption-column-min-height`);
- `height` and `flex-basis` size the table box, not the wrapper, and follow `box-sizing`
  (`table-as-item-caption-column-borders-content-box`, `-borders-border-box`); the table's specified
  height is not an extra min-size for the flex algorithm (`table-as-item-specified-height-column`,
  and the re-enabled `table-as-item-specified-height` and `table-as-item-inflexible-in-*` tests);
- the exact main or cross size that flex/grid hand to a table item applies to the wrapper; the table
  grid takes the remaining height after the captions (`table-as-item-caption-row-stretch`,
  `table-caption-grid-item-stretch`). A stretched grid item is also sized to the area width instead of
  shrinking to fit its content.

These pages use only solid colour boxes and `bestfit: false` configs with a pinned width, so their
goldens are pixel-identical to Chrome (checked with `render.py -w 800 --no-bestfit --repo .`). The
goldens for `render/flex/table-as-item-stretch-cross-size-3.htm` and
`render/css21/overflow-applies-to-001.htm`, `004`, `006` were refreshed for the corrected wrapper
height (a content-box table's specified height no longer loses its padding and borders); their box
geometry was verified against Chrome.

## Float avoidance by tables and replaced elements

`render/css21/floats-wrap-bfc-001/002/003-left|right-table.htm`, the re-enabled
`render/css21/floats-wrap-bfc-003-left-table.htm` and the `003-left|right-overflow.htm` siblings cover
the CSS 2.1 §9.5 rule that the border box of a table, a block-level replaced element, or an element
that establishes a new block formatting context must not overlap the floats in its containing block:

- a table that does not fit next to a float is cleared below it: in `003-left-table` the 250 px table
  in a 300 px cell next to a 100 px float ends up below the float instead of overflowing the cell;
  the same holds for a block-level replaced element;
- a block that starts with floats only has to be as wide as the wider of the float and the cleared
  element (max, not the sum); the sum is only the max-content width, which still puts them side by
  side in a shrink-to-fit container;
- an `overflow: hidden` block may be narrowed next to the float, so it stays beside it
  (`003-left|right-overflow`).

These pages use solid colour boxes only, so their `render2png` goldens are pixel-identical to Chrome;
the box geometry was cross-checked with `render.py --repo . -w 800 --no-bestfit` and with headless
Firefox.

## Flex formatting context and float avoidance

`render/flex/flexbox_flex-formatting-interop.htm` is the CSS Flexbox 1 §3 / CSS 2.1 §9.5
"flex formatting context :: negative margins and border box" test: a 200px left float is followed by
a 200px-wide flex container with `margin-left:-200px`. Because the flex container establishes an
independent formatting context, its border box is shifted beside the float (x=200..399) when the
viewport can fit the 200px float and 200px container (>=400px); below that width it clears below the
float at x=-200, keeping the negative margin. The `flex:none` item is sized to its max-content width
(one line of text), overflows the container with its 2em margins and 2px borders, and the container
is 58px tall. litehtml matches Chrome and Firefox at 800, 400 and 399px, and its 800px render is
pixel-identical to the test's `display:table` reference page. The `.cfg` sets `bestfit: false` to
pin the 800px viewport: litehtml's best-fit width for this page is 400px (the float row), while
`render.py`'s Chrome emulation computes 351px from the flex item's border box alone, and
re-rendering at 351px would clear the flex container below the float and change the compared
layout. The golden was generated with `build/render2png`; `litehtml/tests/inline_layout_test.cpp`
covers the 800/400/399px placements and the 400px best-fit width deterministically.

## Inline SVG images

`render/svg/` covers inline `<svg>` elements rendered as replaced images by the Cairo
container:

- `svg-basic.htm` — an SVG with `width`/`height` attributes uses its intrinsic size
  (red 100×100 box);
- `svg-intrinsic.htm` — an SVG without `width`/`height` gets its intrinsic size from the
  `0 0 50 40` viewBox (orange 50×40 box);
- `svg-viewbox-meet.htm` — the default `preserveAspectRatio` is `xMidYMid meet`, so a
  `0 0 100 50` viewBox in a 100×100 viewport is centred vertically (blue band from
  y=25 to y=74);
- `svg-viewbox-align.htm` — `xMinYMin meet` aligns the same band at the top
  (y=0 to y=49);
- `svg-viewbox-slice.htm` — `xMidYMid slice` covers the viewport and crops the left/right
  edges (green then blue halves);
- `svg-viewbox-none.htm` — `preserveAspectRatio="none"` stretches a 20×20 user-space
  square into 20×40 pixels;
- `svg-css-size.htm` — CSS `width: 200px; height: 100px` sizes the viewport while the
  `0 0 10 10` viewBox keeps the square content at 100×100, centred horizontally;
- `svg-no-viewbox.htm` — without a `viewBox`, user units stay 1:1, so a CSS-resized
  200×200 viewport still shows the 100×100 content in its top-left corner;
- `svg-gradient.htm` — a `<linearGradient>` plus a stroked `<circle>` exercise nanosvg's
  gradient and stroke support;
- `svg-hidpi.htm` — rendered with `scale: 1.75`, the icon is rasterized at the physical
  device resolution and snapped to the device pixel grid, so the circle edge stays crisp
  (60×42 golden);
- `svg-current-color.htm` — `fill="currentColor"` resolves to black by default and to
  `#3366cc` when the element sets `color: #3366cc`;
- `svg-current-color-hover.htm` — with `:hover` changing `color` from red to blue and the
  mouse positioned over the icon, the golden is blue, proving the container re-parses the
  SVG for the new computed color;
- `svg-fill.htm` — the computed CSS `fill` of the `<svg>` element is applied as the root fill of
  the image: a stylesheet rule beats `fill="currentColor"` on the element (the `html/test.html` case),
  an attribute-only `currentColor` follows `color`, `fill` is inherited from an ancestor, an inline
  style beats the stylesheet, `fill: none` is not painted, inner shapes keep their own fill, an
  invalid value falls back to the presentation attribute, `fill: url(#grad)` paints a gradient, and
  an alpha color is applied through `fill-opacity`;
- `svg-fill-hover.htm` — with `:hover` changing `fill` from red to blue and the mouse positioned
  over the icon, the golden is blue, proving the container re-parses the SVG for the new fill.

The pages use solid colours and no text, so the goldens do not depend on fonts. The
viewBox/preserveAspectRatio geometry and the `svg-fill` colours were cross-checked against
headless Chrome.

## Logical properties and flex min-height

- `render/logical-properties.htm` covers the logical property aliases for the horizontal-tb/LTR
  writing mode: `padding-inline`/`padding-block`, `margin-inline`/`margin-block`,
  `inset-inline`/`inset-block` (including the two-value form of `inset-inline`),
  `border-inline`/`border-block`, and `inline-size`/`block-size`. The `.override` box also checks
  that a later `padding-block: 0` cancels earlier `padding-top`/`padding-bottom`.
- `render/flex-min-height-align.htm` covers an auto-height flex container whose `min-height`
  determines the cross size: `align-items: center`/`flex-end`/`flex-start` offset fixed-size
  children inside the min-height box, a stretched child fills it, a `height:60px` container is
  unaffected, and `align-content: center` distributes two wrapped lines in a `min-height:100px`
  container.
- `render/flex/flexbox-single-line-clamp-3.htm` verifies that a single-line row with
  `min-height` and `align-content: flex-start` clamps its line height before alignment, so its
  auto-height child stretches to the full 80px minimum.
- `render/github-header-inline.htm` reproduces the GitHub marketing header at 800 px (no media
  queries): the bar uses `padding-inline: 16px` and `min-height: 68px`, and the auth buttons are
  inline-flex boxes with `min-height: 32px`, `padding-inline: 12px` and a centred Ahem label.
- `render/flex/flex-minimum-height-flex-items-022.htm` covers a `width:100px;height:0` column flex
  container stretching a 1×1 image with `border-bottom:99px solid green` to a 100px cross size.
  The image's aspect-ratio-derived 100px content height plus the 99px border gives a 199px
  automatic minimum, keeping the following 100px red sibling outside the 100px overflow clip and
  exposing a 100×100 green square. The golden was generated with `build/render2png`; its box
  geometry was cross-checked against headless Chrome, and `litehtml/tests/css_math_test.cpp`
  covers the 100×199 image border box and sibling position.

The first three pages use only solid colour boxes, so their goldens are font-independent; the button
geometry of the header page was cross-checked against Chrome. The flex minimum-height page includes
its assertion paragraph, so its golden was generated with `build/render2png` and its box geometry
was cross-checked against headless Chrome.

## Flex item percentage margins and paddings

`render/flex/flexbox-mbp-horiz-004.htm` covers percent-valued margins and paddings on flex items
(padding-only, margin-only, combined, auto-height and `height:50px` containers with
`align-items:flex-end`): all four sides resolve against the flex container's content-box inline
size (CSS Flexbox 1 §3.2), matching Chrome. The golden was generated with `build/render2png`;
its solid-box geometry matches headless Chrome, and `litehtml/tests/css_math_test.cpp` covers
row/column percentages, alignment, re-render cache keys and descendant containment deterministically.

## Text shadow

`render/text-shadow/` covers CSS `text-shadow`:

- `basic.htm` — positive and negative offsets, blur, an explicit color, a color before the
  lengths, an omitted color (`currentColor`), `em` lengths, zero offset with blur, an inline run
  and a wrapped line.
- `multiple.htm` — several shadows per declaration in both list orders, so the first entry is
  painted last (on top), plus blurred and tinted layers.
- `none-invalid.htm` — `none`, `initial` and `unset` clear the shadow; a declaration with one
  length, a negative blur, four lengths, an unknown token or `inset` is ignored and the previous
  value is kept; an inherited shadow is cleared on a child and inherited when it is not.
- `clip.htm` — an `overflow:hidden` frame clips a large-offset shadow while an otherwise identical
  frame paints it, and a wrapped inline keeps its shadow on every line.
- `redraw.htm` with `redraw.htm.cfg` — repaints only the band containing the shadow (the white
  text lies outside it), exercising redraw invalidation and paint culling for shadows that extend
  beyond the text box. Its golden is identical to the same page rendered without the redraw config.

The goldens are generated with `build/render2png`.

## HiDPI text metrics

`render/hidpi/inline-code-table.htm` and `inline-code-table-scale1.htm` reproduce the GitHub
"Optional libraries" table with padded inline `<code>` boxes in the first column and underlined
code links in the second column. The table uses bundled Noto Sans/Noto Sans Mono at 16px and 14px
so both directions of device-pixel hinting drift are covered. The scale-1.75 golden keeps the
measured and drawn advances aligned: code boxes have the same inner padding and link underlines end
at the same place as the glyphs. The scale-1 golden is the reference for the same markup. Both
goldens are generated with `build/render2png`.

## Unicode text transform, form-control state, and interaction media

- `render/text-transform-unicode.htm` covers `uppercase`, `lowercase` and `capitalize` with
  Latin-1, Greek and Cyrillic letters, a word continuing across an inline element boundary
  (`hel<span>lo</span>`), the apostrophe rule in `capitalize`, inheritance, nested
  `text-transform` overrides, and `text-transform` applied to `::before` content. The render2png
  container maps case with the `C.UTF-8` wide-character tables; the golden was cross-checked in
  Chrome. One-to-many mappings such as `ß` → `SS` are container-specific and are not exercised in
  the uppercase direction.
- `render/pseudo-enabled-controls.htm` observes `:enabled`/`:disabled` through `:has()` probes:
  `button`, `input`, `select`, `textarea`, `fieldset`, `option`, `optgroup`, a hidden input, an
  input inside an enabled or disabled `fieldset`, and an option inside a disabled `optgroup`.
  Probes stay red for elements that can never be enabled (`div`, `label`, `a`). The golden uses
  solid colours only, so it is font-independent.
- `render/media-any-hover.htm` covers `(any-hover: hover)` and `(any-hover: none)` plus a
  combination with `(pointer: fine)`. The test container reports a hovering fine pointer, so the
  `hover` and `pointer` boxes are green/blue while the `none` box stays red.

## Text wrapping

`render/text-wrap/` covers `overflow-wrap` (and the legacy `word-wrap` alias) and `word-break`:

- `overflow-wrap-break-word.htm` — `normal` overflow control, an overlong word moved to the next
  line and then split, a word that exactly fills the line, a one-character overflow, a long URL
  with punctuation, and per-fragment `text-shadow` painting.
- `overflow-wrap-anywhere.htm` — `anywhere` produces the same line breaks as `break-word`.
- `word-wrap-alias.htm` — the legacy `word-wrap` alias, declaration order between the alias and
  `overflow-wrap`, the `inherit` keyword, and a `normal` override that makes a child span overflow.
- `word-break-break-all.htm` — `normal`, `break-all` (fills the current line first), `break-word`
  (moves the word first), and `keep-all`; a span resets `break-all` to `normal`.
- `white-space-interaction.htm` — `nowrap` and `pre` suppress both properties, while `pre-wrap`
  and `normal` allow breaking.
- `utf8-codepoints.htm` — accented Latin-1, Cyrillic, and mixed Latin/Greek/Cyrillic words split
  on UTF-8 codepoint boundaries.
- `inheritance-inline.htm` — inheritance into a nested block, span overrides, and split fragments
  under `text-align: center`/`right`.
- `min-content-sizing.htm` — `normal` and `break-word` keep the whole word as min-content (80px
  tables expand), while `anywhere`, `break-all` and `word-break: break-word` shrink to the
  character width (tables stay 80px); flex items show the same min-content difference.
- `min-content-inline-padding.htm` — horizontal padding and borders on an inline box contribute
  to min-content. Padded and bordered inline text sizes `width: min-content` boxes by the text
  plus its edges, and a constrained `width: max-content; max-width: 100%` table keeps an
  identifier in an inline `<code>` on one line despite inherited `overflow-wrap: break-word`.
  Max-content, `overflow-wrap: normal`, and `box-decoration-break: clone` controls pin the
  unchanged behavior.

All pages use Ahem so line geometry is font-independent, except `utf8-codepoints.htm`, which uses
Noto Sans and was cross-checked in Chrome. The `.cfg` files pin the canvas to 400px and make
render2png lay the page out at 800px and then re-render at 400px, exercising the wrapped-fragment
cleanup; `min-content-inline-padding.htm` instead pins the canvas to 800x600 so the constrained
table stays comparable with the GitHub page. `keep-all` is currently parse-only in litehtml: it
does not suppress CJK line breaks, and the suite bundles no CJK font, so the test covers keyword
acceptance with Latin text. The goldens are generated with `build/render2png`.

## Aspect ratio

`render/aspect-ratio/` covers CSS `aspect-ratio` on replaced and non-replaced boxes:

- `cnet-cards.htm` — three CNET-style cards with images of different natural ratios and
  `width:100%; height:auto; object-fit:cover; aspect-ratio:16/9`, verifying that all cards receive
  the same 16:9 image height.
- `aspect-ratio-values.htm` — explicit ratios overriding natural ratios, definite height with auto
  width, `auto <ratio>` and `<ratio> auto` natural-ratio fallback, `box-sizing` content-box versus
  border-box, min/max constraints, and `initial`, `unset`, invalid, and degenerate values.
- `non-replaced.htm` — non-replaced block boxes with width-to-auto-height and height-to-auto-width
  transfer, content-box versus border-box, min/max constraints, inline-block and float boxes,
  stretched auto widths, unresolved percentage heights, overflow visible/hidden content, a
  percentage-height child, and auto/invalid/degenerate controls.
- `../cbs-more-top-stories.htm` — reproduces the CBS News More Top Stories card grid where the
  `.item__thumb` block has `width:100%`, auto or unresolved height, `aspect-ratio:16/9`,
  `overflow:hidden`, and an absolutely positioned `img` at `width:100%;height:100%`; the large and
  medium cards receive their 16:9 heights while the explicit 84x84 side thumbnails keep their size.
- `../flex/flex-aspect-ratio-01{9,20,21,22}.htm` — row and column flex items with
  `flex-basis: content`, a definite cross size (`height` for rows, `width` for columns) and
  `aspect-ratio: 1/1`; the content-based main size transfers through the ratio to a 100x100 green
  square, and 021/022 also check that a specified main size (`width:20px` / `height:20px`) is
  ignored by `flex-basis: content`. The goldens were generated with `build/render2png`, the
  100x100 geometry matches headless Chrome, and `litehtml/tests/css_math_test.cpp` covers the
  transfer, constraints, `box-sizing`, percentage heights, stretch and the automatic minimum.
- `../flex/flexbox-min-width-auto-005.htm` and `../flex/flexbox-min-width-auto-006.htm` — nested
  single-line row flex containers with definite heights stretch their image children; the
  stretched cross height transfers through each image's intrinsic ratio into the inner flex
  container's intrinsic width. 005 produces two 100x50 green boxes and 006 produces two 100x100
  green squares, the first image coming from a `data:image/svg+xml` URI. The goldens were
  generated with `build/render2png`, and the box geometry was cross-checked against headless
  Chrome; `litehtml/tests/css_math_test.cpp` covers the nested transfer and its constraints.

The `aspect-ratio/` and `flex/flex-aspect-ratio-*` pages use solid-color 16:9, square, and
portrait images and no text, so those goldens are font-independent. Their geometry was
cross-checked pixel-for-pixel against headless Chrome, and the goldens are generated with
`build/render2png`. The two `flexbox-min-width-auto` fixtures include a short assertion paragraph;
their goldens were generated with `build/render2png`, and their box geometry was cross-checked
against headless Chrome.

## Object fit

`render/object-fit/` covers CSS `object-fit` and `object-position` for replaced images:

- `linuxiac-cards.htm` — three fixed-ratio boxes with rounded, overflow-hidden containers and
  `width:100%; height:100%; object-fit:cover`, reproducing the Linuxiac image-card issue.
- `object-fit-values.htm` — all five values (`fill`, `contain`, `cover`, `none`, `scale-down`)
  in wide and tall boxes, a default `fill` control, an invalid value ignored, and a later invalid
  declaration preserving the previous valid value.
- `object-position.htm` — keyword, percentage, `px`, and `em` offsets with `none`, `cover`, and
  `contain`, including negative offsets and overflow clipping.
- `object-fit-content-box.htm` — padding, border, `box-sizing`, border-radius clipping, and
  `input[type=image]` fitting against the content box.

The pages use a deterministic 2:1 pattern and no text, so the goldens are font-independent; the
cropping and placement geometry was cross-checked against headless Chrome. The goldens are
generated with `build/render2png`.

## Relative font-size units

`render/css21/c526-font-sz-002.htm` (re-enabled CSS 1/2.1 `font-size` test) checks that relative
font-size units resolve against the parent element's font metrics: `2em`, `2.5ex` and `200%` of an
Ahem `1em` parent all produce the same 32px block (Ahem's x-height is 0.8em), forming one
uninterrupted 32x96px column. litehtml previously resolved plain `ex` units against the parent
font size (like `em`), making the `2.5ex` block 40px wide. `render/css21/font-size-080.htm` was
refreshed accordingly: `font-size: 1ex` against the 16px Noto Serif body renders the 9px Ahem box
that Chrome produces. The goldens were generated with `build/render2png` and cross-checked in
Chrome.

## Inside list markers

`render/css21/c561-list-displ-000.htm` (re-enabled CSS 1 `display` test) covers
`display: list-item` with `list-style-position: inside`, inline/block `display` overrides and
`display: none`. litehtml previously right-aligned the decimal marker text inside the
glyph-marker box (`font-size / 3`), placing it about 8px left of the content edge over the body
margin (and past the content right edge in RTL), while the first line reserves a full
`font-size` for the marker. The marker text now starts at the content edge in LTR and ends at
the content edge in RTL, matching Chrome. `render/css21/list-style-019.htm.png`,
`render/rtl-list-markers-inside.htm.png` and `render/rtl-list-markers-text.htm.png` were
refreshed accordingly. The goldens were generated with `build/render2png` and cross-checked in
Chrome.

## Empty inline boxes and float displacement

`render/css21/floats-149.htm` (re-enabled CSS 2.1 "Empty inlines being displaced by floats" test;
its `.cfg` disables bestfit to keep the intended 800px viewport) checks that an empty inline box
with a horizontal margin still produces a line box and that a float moves below the current line
when it does not fit the remaining width. In the test, `.inline` has `margin-left: 40px` and
contains only floats; after the first 50% float, the margin leaves 352px on the 784px line, so
the second 50% float (392px) moves to line 2 (y=30) while the inline box's border box starts at
x=440. litehtml previously discarded the line box because `line_box::is_empty()` ignored
horizontal margins (so `.block` kept height 0 and did not paint its green background), and
`render_item_inline_context::place_inline()` placed the second float beside the first. Floats
that do not fit the current line are now deferred until the line is finished and flushed at its
bottom, ignoring trailing collapsible whitespace when checking the remaining width; a lone float
without preceding line content still overflows at the line top. `render/css21/floats-149.htm.png`
was regenerated with `build/render2png`; its box geometry was cross-checked against Chrome with
`render.py --no-bestfit -w 800 --repo .`.

The same float placement fix refreshed the CSS 2.1 float goldens
`render/css21/c414-flt-ln-000.htm.png`, `c414-flt-ln-001.htm.png`, `c414-flt-ln-003.htm.png`,
`floats-105.htm.png`, `floats-106.htm.png`, `page-container-005.htm.png` and
`table-anonymous-block-003.htm.png`; their updated box geometry was cross-checked against Chrome
at the 800px viewport.

## Inline box line-height and empty inlines

`render/css21/inlines-009.htm` and `render/css21/inlines-010.htm` (re-enabled CSS 2.1 "Behaviour near
cells" tests) check that direct text boxes and table cells containing text, an image, or a failed
image have the same border-box size for a specified line-height and for a normal line-height. The
current line-box layout includes the standards-mode block strut in atomic-only lines, producing
equal 66x32 boxes for `009` and 70x30 boxes for `010`. Their goldens were generated with
`build/render2png`; the first three boxes match Chrome exactly with the test suite fonts. Chrome's
fourth box is taller (48px / 46px) because it draws the optional broken-image icon and wraps the alt
text; litehtml keeps the failed image as an empty replaced box, so all four litehtml boxes remain
equal and satisfy the test's same-size assertion.

`render/css21/inlines-020.htm` (re-enabled CSS 2.1 "Empty inlines near the top of the document")
checks that an empty inline box with a left border generates a 20px line box and paints the lime
3x20 bar, with the absolutely positioned `.pass` paragraph covering `.fail` at y=20. It was
previously disabled because `line_box::is_empty()` ignored ordinary horizontal border/padding and
dropped the line. The sibling `inlines-020.htm.cfg` disables bestfit to keep the intended 800px
viewport; the golden was generated with `build/render2png`, and the bar position and pass/fail
overlap geometry were cross-checked against Chrome with `render.py --no-bestfit -w 800 --repo .`.

## Float placement order

`render/css21/floats-141.htm` and `render/css21/floats-146.htm` (re-enabled CSS 2.1
"No higher than earlier floats" tests) check that a float's outer top may not be higher than
the outer top of any earlier float in the same formatting context (CSS 2.1 §9.5.1). In both
tests, A (12em) and B (8em / 14em) do not fit side by side in the 20em container, so B moves
below A; the narrow C (4em) fits beside A but must be placed beside B instead, because B is
earlier in source order. In `floats-146.htm` C is right-floating and likewise sits beside B
rather than beside A. litehtml previously only consulted floats whose own `clear` property
matched the new float's side, so C stayed at the top of the container beside A. The goldens
were generated with `build/render2png`; the box geometry (B and C on the same row below A,
C to the right of B in 141 and at the right edge of the line in 146) was cross-checked
against headless Chrome.

## Adjacent float rows at large coordinates

`render/archlinux-newslist.htm` reproduces the archlinux.org "Older News" `<dl class="newslist">`
layout: each row is a left-floated `<dt>` date followed by a normal-flow `<dd>` title, with
fractional 35.1888px row height, below a 900px spacer so the list starts past y=1024. The golden
(the `.cfg` uses `drawy: -850` to view the scrolled page in an 800x600 viewport) checks that every
date starts at the same x instead of shifting right when neighbouring float edges only touch.
`render/float-right-adjacent-rows.htm` is the mirrored `float: right` fixture covering
`place_to_right`. Both goldens were generated with `build/render2png`; all date boxes share the
expected left/right edge and row geometry was cross-checked against headless Chrome. The same
case is covered deterministically at unit level by litehtml's `tests/inline_layout_test.cpp`,
which places left- and right-floated rows past y=1024.

## Containing blocks

The re-enabled CSS 2.1 `render/css21/containing-block-002.htm`,
`005.htm`, `017.htm` and `031.htm` tests cover table-cell and inline containing blocks:

- In `containing-block-002.htm` and `005.htm`, the `height:100%` child of a `100px`-high table
  cell previously collapsed to zero height because the cell's explicit height was only applied as
  a row minimum, not exposed as a percentage base. The cell's specified height now resolves the
  child's percentage height, filling the red cell with green with no red visible.
- In `containing-block-017.htm` and `031.htm`, absolute children of a positioned inline ancestor
  were hoisted out of the inline by `split_inlines()` or measured against the inline's empty
  `m_pos`, so they used the initial containing block. Out-of-flow block children now stay under a
  positioned inline ancestor, and wrapped inline containing blocks use the first fragment's
  top/left padding edge and the last fragment's bottom/right padding edge. The 017 page shows no
  red and its two green 30x30 boxes cover both controls; the 031 page shows four distinct green
  100x100 squares and no red.

The goldens were generated with `build/render2png`; the required visible geometry was verified
against each page's assertion.

## Elliptical and clamped border-radius

The pages under `render/border-radius/` cover the Cairo container's border drawing for
non-circular and clamped radii:

- `ellipse-percent.htm` reproduces the reported `html/test.html` box (200×100 content box,
  `border-radius: 50%`, 3px solid black border, coral background) next to an explicit
  `border-radius: 100px / 50px` ellipse, a tall `50%` ellipse, a circular `50px` control and a
  rectangular control. Top/bottom borders are drawn under a 90° rotation, so the rotated
  elliptical radii must swap x and y with them.
- `ellipse-colors.htm` checks the corner seam line (from the sharp border-box corner to the
  sharp padding-box corner) with per-side colors: an equal-width `50%` ellipse, unequal border
  widths on an ellipse (`60px / 30px`) and on a circle, and an equal-width circle control.
- `small-radius.htm` covers radii smaller than the border width, where the inner radius clamps
  to zero and the inner corner becomes a sharp padding-box corner: both axes clamped (`2px`
  radius with a 5px border), only the vertical or horizontal inner radius clamped
  (`30px / 8px` and `8px / 30px` with 10px borders), a `4px` radius control, and per-side border
  widths with a `2px` radius.
- `ellipse-styles.htm` covers the styled stroke paths (`solid`, `dashed`, `dotted`, `double`,
  `inset`, `outset`, `groove`, `ridge`) on elliptical `40px / 25px` corners.
- `huge-radius.htm` covers radii far larger than the box: Tailwind v4's `rounded-full` value
  (`2147483647px`) on wide (360×60), tall (60×200) and square (100×100) boxes,
  `calc(infinity * 1px)` (censored to `max_math_pixels`) on a wide box, a single `2147483647px`
  corner with zero radii on the other axes (no division by zero), and an explicit `30px` control.
  Huge radii must clamp against the shorter axis; the golden was generated with `build/render2png`
  and matches the control's pill geometry.

The four ellipse and style goldens were generated with `build/render2png` (800×600 viewport, no
text) and cross-checked against headless Chrome at the same viewport; the solid border geometry
matches Chrome within antialiasing (seam color blending and the styled-border stroke patterns
differ from Chrome by design). `render/appearance/controls.htm.png` was refreshed for the same
fix: its stretched `appearance:none` checkbox and radio (120×36, `border-radius: 50%`, 2px border)
previously recorded the deformed elliptical border and now match Chrome's clean ellipses.
Existing circular equal-width rounded-border goldens are unchanged.

## NixOS search box

`render/nixos-search-box.htm` reproduces the nixos.org hero search box with the Tailwind CSS v4
rules that shape it: `rounded-full` (`border-radius: 2147483647px`), `border-2` (2px solid
`#cecece`), `box-sizing: border-box`, `w-full` / `md:w-[30rem]` (480px at the 800px viewport),
`py-3 pr-4 pl-11` (12/16/44px paddings), `text-xl` (1.4rem) and the transparent 2px outline,
with literal sRGB colors for the `oklch()` theme values. The 480×58 input must draw a pill with
29px corner radii. Previously the clamp compared the two scale ratios (`half-width / x-radius`
and `half-height / y-radius`) with `pixel_t`'s 0.0001 comparison tolerance, so for huge radii the
width ratio was used for both axes (radii 240×240) and the border drew giant crossing arcs. The
golden was generated with `build/render2png` at 800×600; litehtml's `tests/inner_test.cpp` checks
`border_radiuses::fix_values()` directly for the wide, tall, square and single-corner cases and
for the censored `calc(infinity * 1px)` value.

## CSS nesting

`render/css-nesting.htm` and `render/archwiki-related-articles.htm` cover explicit CSS Nesting
(`&`) expansion into `:is()` selectors: child and descendant combinators, nested chains,
pseudo-classes and pseudo-elements, selector lists, and nested rules inside `@media screen`. The
Arch Wiki page reproduces the `archwiki-template-meta-related-articles` and template box
components with literal colors so it isolates the nesting behavior.

`render/archlinux-navbar.htm` reproduces the archlinux.org top navbar whose bare `#logo` nested
rule precedes the `& ul` / `& li` menu rules; the golden checks that the logo box, right-aligned
menu, and horizontal `inline-block` items all apply. `render/css-nesting-implicit.htm` covers
implicit descendants (id/class/type/attribute), leading combinators, selector lists, type
selectors with pseudo-classes, `&` in non-leading positions, and recovery after an invalid nested
rule. All four goldens were generated with `build/render2png`; the box geometry was cross-checked
against headless Chrome. `tests/style_match_test.cpp` and `tests/css_math_test.cpp` cover the same
parsing and selector-matching paths at unit level.

`render/css21/blocks-005.htm` checks that an empty nested-rule prelude is ignored. The CSS2.1
parse-error fixtures `css21/-core-syntax-002.htm`, `-core-syntax-003.htm`, and `-core-syntax-004.htm`
are disabled because modern CSS Nesting makes their nested blocks valid (matching Chrome).

## Auto-fit collapsed gutters

`render/grid/grid-auto-fit-collapsed-gutters.htm` reduces the PCWorld author-bio cards grid: a
400px `repeat(auto-fit, minmax(0, 1fr))` grid with `column-gap: 48px` and a single `<ul>` grid
item. Auto-fit used to collapse empty tracks without collapsing their gutters, so the retained
gaps exhausted the grid and left the only `1fr` track with zero width; the golden checks that the
card list fills the column and its titles wrap normally instead of one character per line. The
page also compares `auto-fit` with `auto-fill` using `minmax(80px, 1fr)` and a 20px gap: the
auto-fit items fill three 120px columns to the right edge, while auto-fill keeps its fourth empty
85px track and gutters. The golden was generated with `build/render2png`; the solid-box geometry
was cross-checked against headless Chrome.

## Pointer-events overlays

`render/pointer-events/` reproduces the ubuntu.com always-present search overlay: a fixed
full-viewport `pointer-events: none` box inside a sticky header with `z-index: 59` and
`opacity: 0`. `none-overlay-hover.htm` verifies hover reaches the content below,
`none-overlay-focus.htm` verifies a click focuses a link below, and
`none-overlay-selection.htm` verifies a drag selects text below and that the selection highlight spans the
spaces between words. `auto-overlay-hover.htm` is the control that keeps the overlay an opaque hit target.
Goldens were generated with `build/render2png`;
`litehtml/tests/pointer_events_test.cpp` covers the property, inheritance, auto overrides and
wheel hit testing.

## Grid container baselines

`render/css-grid/alignment/grid-baseline-002.html`, `003.html` and `004.html` cover nested
grid baseline propagation, synthesized item baselines, margins and borders, baseline-aligned
items, grid order, spans and empty rows. The goldens were generated with `render2png` after
checking box and baseline geometry against Chrome with the suite fonts. Scrollbars may differ:
litehtml uses overlay scrollbars. `litehtml/tests/reflow_test.cpp` covers the baseline geometry
and intrinsic row sizing deterministically.
`grid-baseline-align-001.html` covers first-baseline block-axis alignment of auto-height grid
items and the reference grid's absolutely positioned `align-self: baseline` child, which
shrink-wraps to content and aligns within opposing insets; `litehtml/tests/css_grid_test.cpp`
covers abspos grid children aligned within opposing insets.
The `grid-align-baseline-005`, `grid-align-baseline-flex-001`,
`grid-alignment-style-changes-002` and `grid-self-alignment-baseline-gfc-001` goldens were
refreshed for the corrected baseline positions. All 24 flex-item baseline offsets were checked
against Chrome; other pre-existing flex layout differences are outside those baseline checks.

## Flex/grid item blockification

`render/flex/flexbox-with-pseudo-elements-003.htm` checks generated `::before`/`::after` children
of a flex container with `display: table-row` and `table-cell`. Both must blockify to `block`,
remain direct flex items, and honor `order` and `align-self` (CSS Display 3 §2.7). The golden was
generated with `build/render2png` and its colored-box geometry matches headless Chrome (the
existing 2px bottom-margin/crop difference in the sibling 001 golden is unrelated).
`litehtml/tests/style_match_test.cpp`, `css_math_test.cpp`, and `css_grid_test.cpp` cover
blockification of all layout-internal table display values on flex and grid items, including
pseudo-elements, deterministically.

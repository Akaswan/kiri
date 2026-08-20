# Niri-Plenum Technical Specification

A fork of niri that replaces free-scrolling column placement with a hybrid
master/scrolling layout in which the viewport is never partially covered.

---

## 1. Core Principle: Zero Visible Wallpaper

Whenever a workspace holds at least one window, no part of the viewport shows
the desktop background.

This is deliberately phrased as *zero visible wallpaper* rather than *100%
viewport coverage*. The two differ for windows that refuse to resize (§6), and
only the former is a promise the compositor can actually keep. Coverage is
guaranteed at the render layer, not assumed at the layout layer.

Coverage is enforced by three rules, not by continuous width renormalization:

| Columns | Behavior |
| :--- | :--- |
| **1** | Column is maximized to edges — 100% of the working area, width and height. |
| **2** | Locked 50% / 50% split. Widths are not user-adjustable at this count. |
| **3+** | Columns keep their preset width (1/2 or 1/3). The ribbon scrolls. |

At three or more columns the widths sum to at least the viewport width by
construction (3 x 1/3 = 1.0), so coverage holds without any rebalancing. What
enforces it is **view-offset clamping**: the view can never scroll past the
first or last column into dead space.

Rebalancing therefore happens only at the N<=2 threshold — closing from 3 to 2
snaps to the locked split, and 2 to 1 snaps to maximized. This is a discrete
transition, not a continuous system.

**Explicitly not fullscreen.** The single-column case uses maximize-to-edges
semantics. Real xdg fullscreen changes client behavior (video players, games,
browsers) and is reserved for an explicit user request.

### Compression

`toggle-workspace-compressed` gives a workspace a second layout of the same
windows, one that always fits on screen, and switches between the two.

While compressed, every column takes an equal 1/N share, so the ribbon is
exactly as wide as the working area at any column count. The share is recomputed
from the count rather than fixed once, so opening, closing and ejecting windows
all keep the whole workspace on screen instead of pushing part of it off. Nothing
but the toggle leaves the mode. Because 1/N covers the working area exactly, the
width toggle is inert while compressed, for the same reason it is inert at one or
two columns.

**The shape.** Entering compression for the first time arranges the windows into
a grid. The leftmost column is the master slot and holds exactly one window
whatever the count: two split the screen, three put one beside a stack of two,
four put one beside a stack of three. Everything else shares what is left as
evenly as it can, with the remainder going to the columns on the right.

The column count is the ceiling of the square root of the window count, which
stops the stack beside the master from growing without bound — past four windows
a second stack column opens rather than the first one getting taller, so six
windows are 1/2/3 and nine are 1/4/4. The shape therefore stays roughly square
while the promise that matters holds: the left-hand window is on its own.
Promoting a window into that slot and pushing the current occupant back is
`swap-window-left`.

**The memory.** The two layouts are maintained separately. Turning compression on
stores the ordinary arrangement and restores the compressed one; turning it off
does the reverse. Rearranging inside either view sticks, because it is that view's
arrangement that gets stored on the way out of it — the grid is derived once, not
on every press.

The stored grid is only reused when it is a grid of exactly the windows that are
there now. Restoring one against a changed set would put the windows it does not
know about in columns of their own on the end, and a remembered four-window grid
plus two newcomers is six columns at a sixth each — a row, not a grid. So any window
opening or closing in between means the next compression derives a fresh shape.
The ordinary arrangement has no such fallback and is restored as far as it goes,
with new windows appended and closed ones dropped.

---

## 2. Layout Engine: Multi-Stack Ribbon

Every horizontal slot on the workspace strip is a vertical stack container
holding one or more windows.

Niri's existing model already provides this: `Column` holds `tiles: Vec<Tile>`
with an `active_tile_idx`, and `ScrollingSpace` holds `columns: Vec<Column>`.
Plenum changes *placement and sizing policy*, not the data model.

### Window Placement

* **First window:** opens as a single column, maximized to edges.
* **Second window:** opens as a second column; both lock to 50%.
* **Third and later windows:** stack vertically into the active column, up to a
  configurable `stack-limit`. Once the active column is full, the next window
  opens as a new column and the ribbon begins to scroll.

### Vertical Sizing

Windows in a stack always divide the column height evenly. There is no manual
height control, so the vertical dimension satisfies coverage by construction.

### Manual Operations

* **Horizontal ejection (`shove-left` / `shove-right`):** extracts the focused
  window from its stack into a new independent column on that side. The source
  column redistributes its remaining windows. Focus follows the window.
* **Horizontal move (`move-window-left` / `move-window-right`):** moves the
  focused *window* one slot over. A window that shares its column ejects,
  exactly as above; a window that is already its whole column moves the
  column. The forgiving version of the shove, in other words, and the one worth
  binding if you want a single key that does the obvious thing either way.
  Moving a whole column stays on `move-column-left` / `move-column-right`.
* **Stacking (`stack-left` / `stack-right`):** the inverse of the shove. Moves
  the focused window into the column already beside it rather than ejecting it
  into one of its own, so one window on the left and three stacked on the right
  becomes a two-by-two. Ribbon order becomes stack order — a window moving left
  joins the bottom of that column, a window moving right joins the top — so
  reading a column top to bottom gives the order its windows had left to right.
  Focus follows the window, and there is deliberately nothing to merge into at
  the ends of the ribbon. The inherited `consume-window-into-column` is the
  mirror image: it brings a window *to* the focused column and leaves focus
  where it is.
* **Width toggle:** cycles the active column between 1/2 and 1/3. Active only at
  three or more columns; inert at one or two, where widths are locked.

Windows enter stacks automatically via the placement rule above; `stack-left` /
`stack-right` are how you do it by hand, alongside niri's inherited
`consume-window-into-column` and `consume-or-expel-window-left`/`-right`.

### One Movement Per Operation

Every one of those operations is a removal followed by an insertion, and under
Plenum's rules each half is a structural change in its own right. A window
leaving a column of its own takes the column with it, so the count dips and
recovers: the width policy relays out at the intermediate count and back, the
view is clamped to a ribbon that exists only between the two halves, and each
half sets its own columns sliding towards it. Swapping a middle window rightwards
in a three-column ribbon therefore swept the whole screenful of windows sideways
and back — the arrangement in between is not one anyone asked to see.

So these operations are *batched*. The width policy and the column slides are
held off while the operation runs, and afterwards every window is animated once,
from wherever it was on the ribbon before to wherever it ended up. Ribbon
coordinates, not screen ones, so a view that scrolls as well composes with the
movement instead of being counted into it twice.

The same rule covers the compression toggle, which rebuilds the ribbon outright:
every window animates from its old place to its new one, and the resize that
comes with the new shape is animated too, rather than snapping while the movement
glides.

---

## 3. Removed: Interactive Resize

Pointer drag-to-resize is removed entirely, along with keyboard height controls.
Column widths are set only by the preset toggle; window heights are always
automatic.

This removes `src/input/resize_grab.rs`, the xdg-shell resize request path, and
`InteractiveResize` state from the scrolling, floating, and workspace layers. It
also collapses `WindowHeight` to its `Auto` variant, retiring the auto-height
weight-redistribution algorithm — the single largest source of edge cases in the
layout code.

Preset window heights inside a stack are omitted for now. They are cheap to
restore later if even division proves too rigid; doing so reinstates the weight
algorithm and nothing else.

---

## 4. Cross-Monitor & Floating Behavior

* **Centered popups:** floating dialogs, authentication prompts, and file
  pickers bypass layout constraints and center on the active display. Largely
  covered by existing floating-window behavior plus `open-floating` rules, with
  two additions. A window that is fixed-size along *either* axis floats, not just
  a fixed-height one: Plenum sizes every tiled window in both dimensions, so such
  a window has no size the ribbon can give it. And a toplevel that gains a parent
  *after* mapping floats at that point — GTK sets transient-for late, and portal
  dialogs get their parent from another process entirely through xdg-foreign, so
  the check at open time cannot catch either. Left tiled, those stack into the
  focused column and split it in half.
* **Cross-monitor moves:** a window or column sent to another monitor slides in
  over the edge it crossed — gone from the display it left, arriving on the other
  from the side that display is on. Both are bound: `move-column-to-monitor-*`
  takes the whole column, `move-window-to-monitor-*` takes just the focused
  window. Directionless variants (`-previous`, `-next`, and moving to a monitor
  by name) have no edge to come in over and simply appear.

* **Cursor edge snapping:** monitors of different heights, or ones mounted at an
  offset, leave gaps between the outputs. Running the pointer sideways along a
  part of a tall monitor that its shorter neighbour does not reach asks for a
  position that is on no output at all, and upstream clips that against the
  monitor being left — so the pointer sticks to the edge until you find the rows
  the neighbour occupies. Plenum snaps it across instead, onto the nearest point
  inside the monitor the movement was heading for: the same row where the rows
  line up, the closest one where they do not. It applies only when the pointer
  actually went off the *side* of the monitor it was on — running along the
  bottom edge also asks for a position that is on nothing, but that is the
  pointer pressing against the floor rather than crossing towards a neighbour,
  and is clipped as before. Single monitors and aligned ones are untouched, there
  being no gap to cross, and `input { disable-cursor-edge-snapping; }` restores
  the upstream behavior.

An earlier draft had a bidirectional `swap-monitor-workspaces` action here. It is
gone: exchanging what two displays show is a sequence of
`move-workspace-to-monitor` and `focus-*` calls that a shell script can drive
itself, and having both meant two implementations of the same gesture.

---

## 5. Touchpad Gestures

* **3-finger vertical:** switch workspaces.
* **3-finger horizontal:**
  * Ribbon fits the viewport: cycle focus between columns.
  * Ribbon overflows: 1:1 pixel-perfect horizontal scrolling.

The axis-detection and routing already exist. Only the horizontal conditional is
new. Note that with coverage enforced, the fits-in-viewport case is common, so
the focus-cycling branch will be the one users hit most.

---

## 6. Windows That Will Not Fit

Clients are not obliged to honor a configure. Each direction gets its own
handling.

**Refuses to shrink** (minimum size exceeds its share): the window takes its
minimum and its neighbor absorbs the difference. If the minimums together exceed
the viewport, the ribbon simply overflows and scrolls — already the behavior at
three or more columns, so this costs nothing and coverage survives.

**Refuses to grow** (maximum size, or the client ignores the configure): the
compositor cannot force a client surface to be larger. The surface is centered
in its slot and the slot is painted with the workspace background color, so no
wallpaper is exposed. This is why §1 promises zero visible wallpaper rather than
exact geometric coverage.

---

## 7. Keyboard Shortcuts

`mod-key` is **Alt**. Super is unavailable on the target hardware, and Ctrl is
unusable as Mod because Ctrl+H/J/K/L collide with backspace, newline, kill-line,
and clear-screen in every terminal.

Because Mod is Alt, `Mod+Alt+*` is not expressible, so the shove operations use
`Mod+Ctrl+*`.

| Action | Binding | Purpose |
| :--- | :--- | :--- |
| **Focus column / window** | `Mod + H/J/K/L` | Navigate across windows and columns. |
| **Move column / window in stack** | `Mod + Shift + H/J/K/L` | H/L move the whole column; J/K reorder the focused window within its stack. |
| **Move window across** | `Mod + Ctrl + H` / `Mod + Ctrl + L` | Move the focused window one slot over: out of its stack, or the whole column if it is alone in one. |
| **Consume / expel** | `Mod + BracketLeft` / `Mod + BracketRight` | Merge a neighbouring window into this stack, or push one out. |
| **Stack into neighbour** | `Mod + Shift + BracketLeft` / `Mod + Shift + BracketRight` | Move the focused window into the column on that side. |
| **Toggle column width** | `Mod + R` / `Mod + Shift + R` | Cycle active column between 1/2 and 1/3. |
| **Compress workspace** | `Mod + Z` | Switch between the workspace's grid layout and its ordinary one. |
| **Send to monitor** | `Mod + Shift + Ctrl + H/J/K/L` | Move the whole column to the next display that way. |
| **Send window to monitor** | `Mod + Shift + Ctrl + arrows` | Move just the focused window instead. |
| **Workspace navigation** | `Mod + O` / `Mod + P` | Cycle focused workspace. |
| **Overview** | `Mod + Grave` | Relocated; `Mod+O` is now workspace navigation. |
| **Lock screen** | `Mod + Escape` | |
| **Screenshot** | `Print` / `Mod + Shift + S` | |

`Mod+R` is niri's own default for the preset width toggle, so it carries over
from stock. The original draft's `Mod+Space` was the conventional `switch-layout`
slot and would have broken multi-layout users.

`shove-left` / `shove-right` are unbound by default. They are the strict form of
the horizontal move — eject from a stack, do nothing at all to a window that is
already alone — and are there for anyone who never wants a whole column moved by
accident.

The send-to-monitor row is the one place in the table where the arrows and the
letters differ rather than being synonyms. With Mod being Alt there are only four
modifier combinations to spend, and both "send the column" and "send the window"
are worth a key.

Optional: remapping Caps Lock to Super via xkb (`caps:super`) would free the
whole Alt namespace and allow the more conventional Super-based table. Worth
considering, but the layout above assumes no such remap.

---

## 8. Implementation Plan

Ordered so that each stage is independently testable.

### Stage 1 — Remove interactive resize
Delete `resize_grab.rs`, the xdg-shell resize path, and `InteractiveResize`
state. Collapse `WindowHeight` to `Auto`. Purely subtractive, and it shrinks the
surface every later stage has to work against.

*Touches:* `src/input/resize_grab.rs`, `src/input/mod.rs`,
`src/handlers/xdg_shell.rs`, `src/layout/{scrolling,floating,workspace,mod}.rs`,
`src/window/mapped.rs`

### Stage 2 — Coverage invariant and view clamping
Generalize the existing gesture-only view-offset clamp
(`scrolling.rs`, the `leftmost`/`rightmost` computation) to every view-offset
path, so no code path can scroll into dead space. Add the coverage assertion to
`ScrollingSpace::verify_invariants`.

*Touches:* `src/layout/scrolling.rs`

### Stage 3 — Threshold sizing
Auto-maximize at one column; locked 50/50 at two; preset widths at three or
more. Animate the 3->2 and 2->1 transitions through the existing resize
animation machinery. Gate the width toggle on column count.

*Touches:* `src/layout/scrolling.rs`

### Stage 4 — Placement policy and stack limit
Route new windows into the active column once two columns exist, up to
`stack-limit`. Add the config knob.

*Touches:* `src/layout/scrolling.rs`, `niri-config/src/layout.rs`

### Stage 5 — Shove actions
Two new directional eject actions, distinct from the existing
context-dependent consume-or-expel pair, which operates on the last tile in a
column rather than the focused one.

*Touches:* `niri-ipc/src/lib.rs`, `src/layout/mod.rs`, `src/layout/scrolling.rs`

### Stage 6 — Cross-monitor workspace swap
New bidirectional action, plus suppressing the pointer warp across it.

*Touches:* `niri-ipc/src/lib.rs`, `src/layout/mod.rs`, `src/niri.rs`

### Stage 7 — Gesture conditional
Branch horizontal 3-finger swipes on whether the ribbon overflows.

*Touches:* `src/input/mod.rs`

### Stage 8 — Config, defaults, docs
Ship the binding table as the default config; update the wiki pages that
describe resize and column widths.

*Touches:* `resources/default-config.kdl`, `docs/wiki/`

### Divergence from upstream

`docs/wiki/Development:-Design-Principles.md` opens with "opening a new window
should not affect the sizes of any existing windows" and "the focused window
should not move around on its own." Plenum inverts both. This is a fork, not an
upstream contribution, and some code written around those assumptions will
resist.

---

## 9. Testing

### The invariant carries most of the weight

`src/layout/tests.rs` is a proptest harness that generates random sequences from
a large `Op` enum and calls `verify_invariants()` after every step. Adding two
assertions to `ScrollingSpace::verify_invariants` mechanically checks this
document's central claim:

1. On a non-empty workspace, no viewport pixel is uncovered.
2. The view offset stays within its clamped bounds.

Random operation sequences will then find the minimum-size cases, the N=2/N=3
threshold, and close-during-animation races without anyone writing those tests
by hand. Adding `Op` variants for the shove and swap actions folds them into the
same fuzzing.

Stage 1 should *shrink* this suite — removing interactive resize removes a chunk
of the existing `Op` surface.

### Targeted unit tests

Following the `src/layout/tests/fullscreen.rs` pattern, cover the transitions
the fuzzer is unlikely to hit in the right order: 1->2, 2->3, 3->2 collapse,
eject from a full stack, stack-limit overflow, and swap between differently
sized monitors.

### Nested manual testing

Per `docs/wiki/Development:-Developing-niri.md`, the main development loop is
running niri as a nested window. `cargo run` gives a nested compositor without
logging out. This is where the rebalance animations get judged — no test will
tell you whether the 3->2 snap feels good or nauseating.

### IPC-scripted acceptance

`niri msg -j windows` returns window geometry as JSON. A shell script can spawn
N terminals, run actions, and assert the resulting rectangles tile the viewport
— acceptance tests phrased in the same terms as §1.

### Real hardware

A second TTY is required for touchpad gestures (which do not pass through the
nested backend reliably), multi-monitor swap, and pointer locking. Budget for
it; none of §4 or §5 can be validated nested.

### Regression canary

This changes default layout behavior, so upstream's existing test suite is the
signal for what has been disturbed. Keep it green or knowingly amend it.

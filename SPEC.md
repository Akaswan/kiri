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
* **Width toggle:** cycles the active column between 1/2 and 1/3. Active only at
  three or more columns; inert at one or two, where widths are locked.

There is no manual "shove into a stack" counterpart. Windows enter stacks
automatically via the placement rule above, and niri's inherited
`consume-window-into-column` and `consume-or-expel-window-left`/`-right` remain
available for merging by hand.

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
  covered by existing floating-window behavior plus `open-floating` rules.
* **Workspace swap:** exchanges the active workspaces of two displays, moving
  all column and stack structure in both directions. Proportional widths carry
  over unchanged; any fixed widths convert against the new working area. The
  pointer stays on its original physical monitor.

Note that this is a genuine swap, distinct from niri's existing one-directional
`move-workspace-to-monitor`.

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
| **Move window locally** | `Mod + Shift + H/J/K/L` | Reorder within a stack, or swap adjacent columns. |
| **Shove horizontal (eject)** | `Mod + Ctrl + H` / `Mod + Ctrl + L` | Eject the focused window into a new column. |
| **Consume / expel** | `Mod + BracketLeft` / `Mod + BracketRight` | Merge a neighbouring window into this stack, or push one out. |
| **Toggle column width** | `Mod + R` / `Mod + Shift + R` | Cycle active column between 1/2 and 1/3. |
| **Swap monitor workspaces** | `Mod + S` | Exchange active workspaces across displays. |
| **Workspace navigation** | `Mod + O` / `Mod + P` | Cycle focused workspace. |
| **Overview** | `Mod + Grave` | Relocated; `Mod+O` is now workspace navigation. |
| **Lock screen** | `Mod + Escape` | |
| **Screenshot** | `Print` / `Mod + Shift + S` | |

`Mod+R` is niri's own default for the preset width toggle, so it carries over
from stock. The original draft's `Mod+Space` was the conventional `switch-layout`
slot and would have broken multi-layout users.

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

# DaoMaiUI

Build native interfaces using Tigr widgets, layout and rendering.

## Capabilities

Install with `daomai install tigr-daomaiui`. Imports: `daomaiui` and its subpackages. No external Tigr packages. See the [consumer example](#import).

| Task | Public API | Source owner |
| --- | --- | --- |
| Lay out widgets and collect per-frame input and draw commands | `Ui`, `UiInput`, `dct_row_begin`, `dct_row_end` | `daomaiui/core/context.tg`, `daomaiui/core/types.tg`, `daomaiui/containers/row.tg` |
| Build buttons, line editors, message dialogs and tables | `dcl_push_button`, `din_line_edit`, `ddl_message`, `dvw_table_begin` | `daomaiui/widgets/push_button.tg`, `daomaiui/inputs/line_edit.tg`, `daomaiui/dialogs/message.tg`, `daomaiui/views/table.tg` |
| Rasterize drawing commands into a framebuffer or present them in a Win32 window | `UiFramebuffer`, `dui_render`, `dui_render_region`, `UiWindow` | `daomaiui/render/raster.tg`, `daomaiui/platform/win32.tg` |

The core sample and fixture are headless on Windows x64 and Linux x64. The Win32 window backend uses Windows system APIs.

## Install

Run from the consumer project's directory.

```sh
daomai install tigr-daomaiui
```

You can also pass the ZIP URL from the [latest release](https://github.com/conkiubebong/tigr-DaoMaiUI/releases/latest) to `daomai install`.

## Import

```tigr
from daomaiui import Ui, UiInput, dcl_push_button

ui = Ui()
frame = UiInput()
frame.screen_w = 320
frame.screen_h = 240
ui.begin_frame(frame)
print(dcl_push_button(ui, "Save", 0, False))
ui.end_frame()
```

Save this as `app.tg` and run `daomai run app.tg` after installation. The button returns `0` because the input frame contains no activation. `Ui` manages layout, interaction state and drawing commands. `UiInput` carries the input events and viewport dimensions. `dcl_push_button` lays out and draws a button and returns interaction flags. A platform backend presents the draw list in a window.

| Subpackage | Responsibility |
| --- | --- |
| `daomaiui.containers`, `daomaiui.layout` | Arrange widgets and allocate space. |
| `daomaiui.widgets`, `daomaiui.inputs` | Implement controls and edit user input. |
| `daomaiui.dialogs`, `daomaiui.views` | Provide dialogs and compound views. |
| `daomaiui.core`, `daomaiui.theme` | Manage UI frames, events and styling. |
| `daomaiui.render`, `daomaiui.text`, `daomaiui.kit` | Draw shapes, text and icons. |
| `daomaiui.platform` | Host the UI in native windows. |

Gallery, preview and font fixtures live in `tests/demo/` in the source checkout.

## Fonts, icons and images

DaoMaiUI owns a first-class **multi-font** system: fonts are organized into named
**families** (`Proportional`, `Monospace`, `Icon`, plus custom names), each an
ordered fallback chain. When text is measured, laid out or drawn through a family
handle, every code point is resolved to the first face in the chain that has a
glyph for it, so one run can mix Latin, Vietnamese, CJK, Thai, emoji and icon
glyphs. Existing per-face handles keep working unchanged.

```tigr
from daomaiui.text.font_registry import dui_font_family, dui_font_family_add_file, dui_font_family_handle
from daomaiui.kit.icon_font import dui_icon_font_load, dui_icon_name

prop = dui_font_family("Proportional")
dui_font_family_add_file(prop, "modules/tigr-daomaiui/daomaiui/resources/fonts/be-vietnam-pro-regular.ttf")  # Latin+vi+pt
dui_font_family_add_file(prop, "modules/tigr-daomaiui/daomaiui/resources/fonts/noto-sans-thai-regular.ttf")  # Thai
dui_icon_font_load("modules/tigr-daomaiui/daomaiui/resources/lucide.ttf")                                    # ~120 Lucide icons
# icons: dui_icon_name(ui, "crown", cx, cy, 20, color), or pass DUI_LIC_* / a DK_ICON_* to dk_icon
```

Bundled: the Lucide icon font (`daomaiui/resources/lucide.ttf`, ISC). The small
script fonts (Latin/Vietnamese, Thai, emoji, mono) are **drop-in slots** under
`daomaiui/resources/fonts/` — see that folder's README for the exact OFL files
and where each plugs into the chain. **CJK** fonts are large and ship as a
separate installable font module (e.g. `tigr-fonts-noto-cjk`) that registers its
face into a family at runtime with `dui_font_family_add_bytes`; the fallback
chain works identically whether a face is bundled or added from an add-on.

PNG images decode through the `tigr-image` dependency and register into the kit
image store:

```tigr
from daomaiui.render.images import UiImages
from daomaiui.render.images_png import dui_image_load_png

images = UiImages()
logo = dui_image_load_png(images, "logo.png")   # id >= 1, or 0 on failure
ui.paint_image(logo, x * 256, y * 256, w * 256, h * 256, 0, 0xFFFFFFFF, 1)
```

`tigr-image` is only needed to build code that imports `daomaiui.render.images_png`.

## Test

From this repository, check out any dependency repos beside it and run the release-profile test.

```sh
daomai build tests/test_dui_core.tg --path . --release -o module-test
./module-test
```

On Windows use `module-test.exe` for the output and executable. Verified native hosts: windows-x64, linux-x64.
This command verifies the headless core on Windows x64 and Linux x64. The Windows gallery is available in `tests/demo/`.

The icon-font and multi-font family tests need only this repo:

```sh
daomai run --path . tests/test_icon_font.tg
daomai run --path . tests/test_font_family.tg
```

The PNG test needs the `tigr-image` dependency repos checked out beside this one:

```sh
daomai run --path . --path ../tigr-image --path ../tigr-checksums \
  --path ../tigr-deflate --path ../tigr-bytesutil \
  --path ../tigr-bytesutil/bytes_utils/exports tests/test_png_image.tg
```

(Installed modules resolve automatically; the `--path` list is for building from
local checkouts.)

## Metadata and license

[update.json](update.json) records the release ZIP, SHA-256, public imports and dependencies.

[LICENSE](LICENSE)
## API reference

Each heading is a dotted import path. Import a top-level function with `from <path> import <function>`. Entries written as `Class.method` use an instance of that class.

### `daomaiui.containers.align`

- `dct_align_begin(ui: Ui, label: str, align: int, w_pt: int, h_pt: int, cls: str)` — Place a block (laid out vertically) inside a box `w_pt` x `h_pt` (width `DCT_FILL` / 0: the width left; height 0: the block's own height, `DCT_FILL`: the room below) by `align` (`DCT_ALIGN_*`). The box is what the layout reserves. Sizing: the box is exact; the block's position uses its size measured last frame (first frame: top-left).
- `dct_align_end(ui: Ui)` — Close the active align scope.

### `daomaiui.containers.carousel`

- `dct_carousel_begin(ui: Ui, label: str, count: int, current: int, w_pt: int, h_pt: int, cls: str) -> int` — Pages side by side, one in view: drag (or swipe) sideways to go to the next / previous one (it snaps to a page when released: past a quarter of the width it moves on), click the arrows at the sides or a dot at the bottom, or Left / Right with the focus on it. Then for each index: `if dct_carousel_page(ui, i): ... dct_carousel_page_end(ui)`, and `dct_carousel_end(ui)`. Returns the current page (pass it back next frame). Only the pages in view are submitted. Sizing: exact.
- `dct_carousel_page(ui: Ui, index: int) -> bool` — Render the indexed carousel page when it intersects the viewport and open its layout scope if it is visible.
- `dct_carousel_page_end(ui: Ui)` — Close the active carousel page scope.
- `dct_carousel_end(ui: Ui)` — Close the active carousel scope.

### `daomaiui.containers.column`

- `dct_column_begin(ui: Ui, label: str, h_pt: int, cls: str)` — A column `h_pt` high (`DCT_FILL` / 0: the room below) whose `dct_spring` calls share the height left (bottom alignment, centring). It is a region: `DCT_FILL` heights inside end at its bottom.
- `dct_column_end(ui: Ui)` — Close the active column scope.

### `daomaiui.containers.dock`

- `dct_dock_area_begin(ui: Ui, label: str, cls: str, w_pt: int = 0, h_pt: int = 0)` — An area with docked panels round a centre, from the layout cursor to the bottom of the region, as wide as the layout; or `w_pt` x `h_pt` points ([ONO-0479]; each 0 / `DCT_FILL`: the width left, the room below). Inside: any number of `dct_dock_begin` (each takes a slice of what is left, on its side, in call order), then `dct_dock_center_begin` / `_end` for the rest, then `dct_dock_area_end`. Sizing: exact (every slice is known from the arguments and the stored sizes).
- `dct_dock_area_end(ui: Ui)` — Close the active dock area scope.
- `dct_dock_begin(ui: Ui, label: str, title: str, side: int, size_pt: int, cls: str) -> bool` — A docked panel on `side` (DCT_SIDE_LEFT / _RIGHT / _TOP / _BOTTOM) of the dock area, `size_pt` wide (or high) at first, with a title bar, a resize handle on its inner edge (drag; or focus it and use the arrow keys) and a button that collapses it to a strip along the edge (the title, written downwards on a side strip; a click or Enter on the strip opens it again). True when the panel is open: submit its content (a clipped region; `DCT_FILL` heights reach its bottom) and call `dct_dock_end`. Floating / re-docking is not offered.
- `dct_dock_end(ui: Ui)` — Close the active dock scope.
- `dct_dock_center_begin(ui: Ui)` — The room the docks left: a clipped region; close with `dct_dock_center_end`.
- `dct_dock_center_end(ui: Ui)` — Close the active dock center scope.
- `dct_dock_collapsed(ui: Ui, label: str) -> bool` — Return whether the dock is collapsed.
- `dct_dock_set_collapsed(ui: Ui, label: str, collapsed: bool)` — Set the stored collapsed state for the named dock.
- `dct_dock_size(ui: Ui, label: str, default_pt: int) -> int` — The panel's width (height) in pixels, as last set.

### `daomaiui.containers.drawer`

- `dct_drawer_open(ui: Ui, label: str)` — Open drawer `label` (submitted with `dct_drawer_begin`).
- `dct_drawer_close(ui: Ui, label: str)` — Close the named drawer and request a repaint when its state changes.
- `dct_drawer_is_open(ui: Ui, label: str) -> bool` — Return whether the named drawer is open.
- `dct_drawer_begin(ui: Ui, label: str, side: int, size_pt: int, cls: str) -> bool` — A drawer: a panel `size_pt` wide (high for top / bottom) that slides in over the content from `side` while open, above a scrim that takes the pointer. Escape (when nothing above it takes it), or a press on the scrim, closes it; so does `dct_drawer_close`. True while it is shown (open or sliding out): submit its content and call `dct_drawer_end`. Submit it at the top level (it lies on its own layer, above windows and below modals and popups). Sizing: exact.
- `dct_drawer_end(ui: Ui)` — Close the active drawer scope.

### `daomaiui.containers.flow`

- `dct_flow_begin(ui: Ui, label: str, cls: str)` — A flow: widgets go left to right and wrap to a new line when the next one does not fit (`ui.begin_row_wrapped`). Plain widgets wrap exactly in the first frame; an item made of several widgets goes between `dct_flow_item_begin` / `_end` and wraps by its width measured last frame.
- `dct_flow_end(ui: Ui)` — Close the active flow scope.
- `dct_flow_item_begin(ui: Ui, key: str)` — A composite item of a flow (a column of widgets); `key` identifies it for its remembered width.
- `dct_flow_item_end(ui: Ui)` — Close the active flow item scope.

### `daomaiui.containers.form`

- `dct_form_begin(ui: Ui, label: str, wrap_below_pt: int, cls: str)` — A two-column form: labels on the left, aligned to the widest label, fields on the right taking the rest of the width. When the width left is under `wrap_below_pt`, each label goes above its field instead. dct_form_begin(ui, "acct", 360, "") dct_form_row(ui, "Name", True) # True: required mark name = ui.text_edit("##name", name) dct_form_row_end(ui, "As on your ID card", err) # help, error ("" = none) dct_form_end(ui) Sizing: the label column is as wide as the widest label measured last frame (in the first frame each row uses the widest label so far); the field column is exact. A changed label width asks for one more frame.
- `dct_form_row(ui: Ui, text: str, required: bool)` — Start a row: paint its label (with a red " *" when `required`) and open the field column, laid out vertically. Close with `dct_form_row_end`.
- `dct_form_row_end(ui: Ui, help: str, error: str)` — Close a row; `help` (muted) and `error` (in the danger colour) are wrapped under the field when not empty.
- `dct_form_end(ui: Ui)` — Close the active form scope.
- `dct_form_label_width(ui: Ui, label: str) -> int` — The label column width of form `label` (last frame's measurement).

### `daomaiui.containers.frame`

- `dct_frame_begin(ui: Ui, label: str, shape: int, look: int, cls: str, w_pt: int = 0)` — A frame around content laid out inside it with 8 pt of padding, as wide as the layout or `w_pt` points ([ONO-0479]; 0 / `DCT_FILL`: the width left): `DCT_FRAME_BOX` (an outline), `DCT_FRAME_PANEL` (panel fill and outline) or `DCT_FRAME_STYLED` (rounded panel fill); `look` `DCT_LOOK_PLAIN`, `_RAISED` (a soft shadow and a lighter top edge) or `_SUNKEN` (the field colour and an inner shade at the top), in the flat style of the library. Sizing: a box is exact in the first frame (drawn after the content); a filled frame paints its fill first, so it uses the content height of last frame (one more frame on a change).
- `dct_frame_end(ui: Ui)` — Close the active frame scope.

### `daomaiui.containers.grid`

- `dct_grid_begin(ui: Ui, label: str, cols: list[int], rows: list[int], gap_pt: int, w_pt: int, h_pt: int, cls: str)` — A grid of `len(cols)` columns and `len(rows)` rows. A track is fixed (> 0, points), sized to its content (`DCT_TRACK_CONTENT`), or a stretch track (`dct_track_stretch(weight)`) sharing what is left. `gap_pt` between tracks. Width `w_pt` (`DCT_FILL` / 0: the width left); height `h_pt` (0: the sum of the rows; `DCT_FILL`: the room below, which the stretch rows share). Put content in cells: dct_grid_begin(ui, "g", cols, rows, 6, DCT_FILL, 0, "") dct_grid_cell(ui, 0, 0, 1, 2, DCT_ALIGN_FILL) # row, col, row span, col span ui.label("Spans two columns") dct_grid_cell_end(ui) dct_grid_end(ui) Sizing: fixed and stretch tracks are exact in the first frame. A content track is as large as the largest content of a one-track cell in it, measured last frame; a cell spanning several tracks that needs more gives the excess to the last content track of its span. Alignment of a cell's content also uses last frame's content size. A change asks for one more frame.
- `dct_grid_cell(ui: Ui, row: int, col: int, row_span: int, col_span: int, align: int)` — Open the cell at (row, col) spanning `row_span` x `col_span` tracks; its content is laid out vertically, clipped to the cell and placed by `align` (`DCT_ALIGN_*`, horizontal + vertical). Ids inside are scoped by the cell. Close with `dct_grid_cell_end`.
- `dct_grid_cell_end(ui: Ui)` — Close the active grid cell scope.
- `dct_grid_end(ui: Ui)` — Close the grid: it occupies its whole size in the layout. `ui.last` is the grid's rectangle.
- `dct_grid_track(ui: Ui, label: str, is_row: bool, i: int) -> int` — Size in pixels of column (or row) `i` of grid `label` as laid out last frame's measurement (content tracks) - for tests and for painting lines between tracks.

### `daomaiui.containers.group_box`

- `dct_group_box_begin(ui: Ui, label: str, title: str, checkable: bool, checked: bool, flat: bool, cls: str, w_pt: int = 0) -> bool` — A titled group as wide as the layout, or `w_pt` points wide ([ONO-0479]; 0 / `DCT_FILL`: the width left). `checkable`: a check box before the title turns the content on and off (it is disabled while unchecked); returns the new check state (True when not checkable). `flat`: only the title and a line under it, no box. Content is laid out vertically inside; close with `dct_group_box_end`. Sizing: exact in the first frame (the outline is painted after the content).
- `dct_group_box_end(ui: Ui)` — Close the active group box scope.

### `daomaiui.containers.lines`

- `dct_hline(ui: Ui, cls: str)` — A horizontal line across the width left (QFrame::HLine).
- `dct_vline(ui: Ui, h_pt: int, cls: str)` — A vertical line `h_pt` high (0: one row) in a row (QFrame::VLine).

### `daomaiui.containers.menu_bar`

- `dct_menu_bar_begin(ui: Ui, label: str, cls: str)` — A menu bar as wide as the layout: call `dct_menu_begin` for each menu, then `dct_menu_bar_end`. dct_menu_bar_begin(ui, "main", "") if dct_menu_begin(ui, "&File"): if dct_menu_item(ui, "&Open...", "Ctrl+O", DK_ICON_NONE, True): ... dct_menu_separator(ui) if dct_submenu_begin(ui, "&Recent", DK_ICON_NONE, True): if dct_menu_item(ui, "a.tg", "", DK_ICON_NONE, True): ... dct_submenu_end(ui) dct_menu_end(ui) dct_menu_bar_end(ui) A click on a title opens its menu; while one is open, hovering another title opens that one. Alt + the underlined letter ("&File") opens a menu from anywhere. In an open menu: Up / Down / Home / End move, Right opens a sub-menu (or the next menu), Left closes one (or goes to the previous menu), Enter / Space choose, Escape closes one level, a letter chooses the item it underlines or else jumps to the item whose text starts with the letters typed (type-ahead). Pointing at an item with a sub-menu opens it after 250 ms (a click opens it at once). A press outside the bar and its menus closes them all; so does choosing an item. While a menu is open it takes the keyboard (the focus is given back on close). Sizing: the bar is exact; a menu panel is as wide as its widest item last frame (its background is painted after the items, at the exact size of this frame).
- `dct_menu_bar_end(ui: Ui)` — Close the active menu bar scope.
- `dct_menu_bar_is_open(ui: Ui, label: str) -> bool` — Whether a menu of bar `label` is open.

### `daomaiui.containers.menu`

- `dct_menu_begin(ui: Ui, title: str) -> bool` — A menu title in the bar; True while its menu is open: then submit its items and call `dct_menu_end` (only then).
- `dct_menu_end(ui: Ui)` — Close the active menu scope.
- `dct_menu_item(ui: Ui, label: str, shortcut: str, icon: int, enabled: bool) -> bool` — A command: True on the frame it is chosen (the menus then close). `label` may mark its mnemonic with '&'; `shortcut` is only shown, right aligned ("Ctrl+S"; the application handles the key itself); `icon` a `DK_ICON_*` (DK_ICON_NONE: none).
- `dct_menu_check(ui: Ui, label: str, shortcut: str, checked: bool, enabled: bool) -> bool` — A check item: returns the new state (flipped on the frame it is chosen): `wrap = dct_menu_check(ui, "&Word wrap", "", wrap, True)`.
- `dct_menu_radio(ui: Ui, label: str, selected: bool, enabled: bool) -> bool` — A radio item (one of a group the caller keeps): True on the frame it is chosen.
- `dct_menu_separator(ui: Ui)` — Insert a separator in the active menu.
- `dct_submenu_begin(ui: Ui, label: str, icon: int, enabled: bool) -> bool` — An item that opens a sub-menu beside the panel; True while it is open: then submit its items and call `dct_submenu_end` (only then).
- `dct_submenu_end(ui: Ui)` — Close the active submenu scope.

### `daomaiui.containers.nav_rail`

- `dct_nav_rail(ui: Ui, label: str, icons: list[int], labels: list[str], current: int, cls: str, h_pt: int = 0) -> int` — A navigation rail: a column of icon destinations, the current one marked by a pill behind its icon and a bar on the edge (both slide to a new choice), as high as the room below the cursor, or `h_pt` points ([ONO-0479]; 0 / `DCT_FILL`: the room below). A menu button at the top widens the rail to show the labels (animated) and narrows it again (`dct_nav_rail_expanded`). Click, or Up / Down / Enter with the focus on it (Tab), choose. Returns the current index. Sizing: exact.
- `dct_nav_rail_expanded(ui: Ui, label: str) -> bool` — Return whether the named navigation rail is expanded.

### `daomaiui.containers.reserve_bottom`

- `dct_reserve_bottom(ui: Ui, h: int)` — Take `h` pixels off the bottom of the current region for what is painted there (a status bar): `DCT_FILL` heights after this stop above it.

### `daomaiui.containers.row`

- `dct_row_begin(ui: Ui, label: str, cls: str)` — A row whose `dct_spring` / `dct_stretch` calls share the width left: the row is as wide as the layout allows. Sizing: the room left is the row's width minus what its other widgets took last frame (first frame: springs are 0); a change asks for one more frame.
- `dct_row_end(ui: Ui)` — Close the active row scope.

### `daomaiui.containers.sheet`

- `dct_sheet(dark: bool = False) -> str` — The style sheet of the containers, light or `dark` (load with `dss_load`).
- `dct_sheet_dark() -> str` — The dark variant: the same rules over dark `:root` colours (`dct_sheet(True)`, kept for older callers).

### `daomaiui.containers.space_below`

- `dct_space_below(ui: Ui) -> int` — Pixels from the layout cursor down to the bottom of the enclosing region (surface less its margin, pane, page, cell, dock, column).

### `daomaiui.containers.splitter`

- `dct_splitter_begin(ui: Ui, label: str, horizontal: bool, shares: list[int], mins_pt: list[int], w_pt: int, h_pt: int, cls: str) -> bool` — A splitter of `len(shares)` panes side by side (`horizontal`) or one above the other, `w_pt` x `h_pt` (`DCT_FILL` / 0: the room there is). `shares` are the initial proportions (any scale: [1, 3]); `mins_pt` the least size of each pane (an empty list: none). The first pane is open after this call; `dct_splitter_next` moves to the next one, and `dct_splitter_end` closes. Each returns True when its pane is visible (not collapsed); its content is clipped to it, laid out vertically, and `DCT_FILL` heights inside end at its bottom (nested splitters). The handles between panes drag (resize cursor), take the keyboard focus (Tab; arrows move by 10 pt, Home / End to a pane's least size, Enter collapses or restores) and collapse / restore the smaller neighbour on a double click. Sizes are kept by id as proportions, so the splitter keeps them when the window is resized; least sizes are honoured then too. Sizing: exact in the first frame (everything comes from the arguments and the kept proportions).
- `dct_splitter_next(ui: Ui) -> bool` — Close the current pane and open the next one; True when it is visible.
- `dct_splitter_end(ui: Ui)` — Close the last pane and the splitter; it occupies its whole size in the layout. `ui.last` is the splitter's rectangle.
- `dct_splitter_size(ui: Ui, label: str, i: int, avail: int) -> int` — Pixel size pane `i` of splitter `label` has for `avail` pixels of panes (proportion kept by id; 0 when collapsed).
- `dct_splitter_collapsed(ui: Ui, label: str, i: int) -> bool` — Return whether pane `i` is collapsed in the named splitter.

### `daomaiui.containers.spring`

- `dct_spring(ui: Ui, weight: int)` — Empty space taking a `weight` share of the room left in the enclosing `dct_row_begin` / `dct_column_begin` (one spring before the last widgets right-aligns them; one on each side centres).

### `daomaiui.containers.stack`

- `dct_stack_begin(ui: Ui, label: str, current: int, cls: str)` — One page of several shown (QStackedWidget): call `dct_stack_page(ui, i)` for each page; it returns True for the current one only, whose content goes until `dct_stack_page_end`. Sizing: as large as the shown page (exact). Transition hook: `dct_stack_transition` gives how far a page change has gone and `dct_stack_previous` the page it came from, for a cross-fade or slide painted by the caller (or by the effects module later); nothing moves and nothing is asked for unless they are called.
- `dct_stack_page(ui: Ui, index: int) -> bool` — Open a column scope for the selected page and return `true`. Other pages return `false`.
- `dct_stack_page_end(ui: Ui)` — Close the active stack page scope.
- `dct_stack_end(ui: Ui)` — Close the active stack scope.
- `dct_stack_transition(ui: Ui, label: str, duration_ms: int) -> int` — Progress, permille, of the last page change of stack `label` over `duration_ms` (1000 when none is under way); while it is below 1000 a frame is asked for.
- `dct_stack_previous(ui: Ui, label: str) -> int` — The page shown before the last change (-1: none).

### `daomaiui.containers.status_bar`

- `dct_status_show(ui: Ui, label: str, message: str, ms: int)` — Show `message` in status bar `label` for `ms` milliseconds (0: until replaced or cleared) in place of its normal text (QStatusBar's showMessage). May be called anywhere in the frame.
- `dct_status_clear(ui: Ui, label: str)` — Clear the current status message and request a repaint if a message was present.
- `dct_status_message(ui: Ui, label: str) -> str` — The temporary message shown now ("" when none).
- `dct_status_bar_begin(ui: Ui, label: str, text: str, cls: str)` — A status bar along the bottom of the current region (the surface, a window...), whatever the layout cursor: call it before the content that fills the room down to the bottom, which then stops above the bar. `text` is the normal message at the left; a message given to `dct_status_show` replaces it until it times out (a frame is asked for at that time, none before). `dct_status_section` adds permanent sections from the right end leftwards. Close with `dct_status_bar_end`. Sizing: exact.
- `dct_status_section(ui: Ui, text: str, min_w_pt: int)` — A permanent section at the right (the first call is the right-most), at least `min_w_pt` wide.
- `dct_status_bar_end(ui: Ui, grip: bool)` — Close the bar; with `grip`, a size grip at the right end: `ui.last` is then the grip, whose `dragged`, `drag_dx` / `drag_dy` tell the application how to resize its window.

### `daomaiui.containers.stretch`

- `dct_stretch(ui: Ui, weight: int)` — The next sizable widget (one that honours `ui.set_next_width`: text field, slider, progress, combo, label_wrap / label_fit, dk_button) gets a `weight` share of the room left in the enclosing row on top of nothing: it is as wide as that share.

### `daomaiui.containers.tabs`

- `dct_tab_closed(ui: Ui) -> int` — After a tab bar call: the index whose close button (or middle click) asked to close it this frame, else -1. The application removes it.
- `dct_tab_moved_from(ui: Ui) -> int` — After a tab bar call: the index of the tab dragged past a neighbour this frame, else -1; `dct_tab_moved_to` is where it goes. The application swaps the two (the returned current index already follows).
- `dct_tab_moved_to(ui: Ui) -> int` — Return the destination index of the most recent tab move in the active tab context, or `-1`.
- `dct_tab_added(ui: Ui) -> bool` — After a tab bar call: True when its "+" button was clicked.
- `dct_tab_bar(ui: Ui, label: str, titles: list[str], icons: list[int], marks: list[int], current: int, flags: int, cls: str) -> int` — A tab bar across the width left: pass the titles, per-tab icons (`DK_ICON_*`; an empty list: none) and marks (`DCT_TAB_MODIFIED`, `DCT_TAB_NO_CLOSE`; empty: none), the current index and `DCT_TABS_*` flags; returns the new current index. A press selects a tab; the focused tab takes Left / Right / Home / End; with `DCT_TABS_CTRL_TAB` Ctrl+Tab / Ctrl+Shift+Tab cycle. `DCT_TABS_CLOSABLE`: a close button per tab and a middle click close (`dct_tab_closed`); `DCT_TABS_MOVABLE`: drag a tab along the bar (`dct_tab_moved_from` / `_to`); `DCT_TABS_ADD`: a "+" button (`dct_tab_added`); `DCT_TABS_MENU`: a list of every tab. When the tabs do not fit, scroll buttons and the list appear and the wheel scrolls; the current tab is kept in view. The application owns the lists and applies closes and moves. Sizing: exact in the first frame (tab sizes come from the titles).
- `dct_tab_page_begin(ui: Ui, label: str, h_pt: int, cls: str)` — The page under a `dct_tab_bar`: a panel as wide as the layout and `h_pt` high (`DCT_FILL` / 0: the room below); content is laid out vertically inside its padding, clipped to it, and `DCT_FILL` heights inside end at its bottom. Close with `dct_tab_page_end`. Exact in the first frame.
- `dct_tab_page_end(ui: Ui)` — Close the active tab page scope.
- `dct_tab_widget_begin(ui: Ui, label: str, titles: list[str], icons: list[int], marks: list[int], current: int, flags: int, position: int, w_pt: int, h_pt: int, cls: str) -> int` — A tab bar and its page in one rectangle `w_pt` x `h_pt` (`DCT_FILL` / 0: the room there is), the bar on side `position` (`DCT_TAB_TOP / BOTTOM / LEFT / RIGHT`; a side bar is as wide as its widest tab). Returns the current index (as `dct_tab_bar`); then submit the current page's content and call `dct_tab_widget_end`. Ids inside are scoped by the widget. Exact in the first frame.
- `dct_tab_widget_end(ui: Ui)` — Close the active tab widget scope.

### `daomaiui.containers.tool_bar`

- `dct_tool_bar_begin(ui: Ui, label: str, cls: str)` — A tool bar as wide as the layout: `dct_tool_button`, `dct_tool_separator` and `dct_tool_stretch` (what follows goes to the right end), then `dct_tool_bar_end`. When the items do not fit, those that do not are left out of the bar and listed in a menu opened by a button at its right end (QToolBar's extension button). Sizing: the bar is exact; which items fit and the room a stretch takes use the total width the items needed last frame.
- `dct_tool_button(ui: Ui, text: str, icon: int, show_text: bool, enabled: bool) -> bool` — A flat tool button with a `DK_ICON_*` icon and, when `show_text`, its text beside it (otherwise the text is its tooltip). True when clicked, in the bar or in the overflow menu.
- `dct_tool_separator(ui: Ui)` — Lay out and paint a separator in the active toolbar.
- `dct_tool_stretch(ui: Ui)` — Push the items after it to the right end of the bar (no effect while the bar overflows).
- `dct_tool_bar_end(ui: Ui)` — Close the active tool bar scope.
- `dct_tool_bar_overflows(ui: Ui, label: str) -> bool` — Whether tool bar `label` did not fit last frame.

### `daomaiui.containers.tool_box`

- `dct_tool_box_begin(ui: Ui, label: str, multi: bool, cls: str)` — An accordion: pages with a header each, one open at a time (`multi` False, like QToolBox; the first page starts open) or any number open. Pages open and close with an animation of their height (`ui.animate_bool`, `style.anim_ms`), and nothing is asked for once it has ended. dct_tool_box_begin(ui, "tb", False, "") if dct_tool_box_page(ui, "Network", DK_ICON_GEAR): ...content... dct_tool_box_page_end(ui) dct_tool_box_end(ui) Sizing: headers are exact; an open page is as high as its content was last frame (scaled by the animation while it moves).
- `dct_tool_box_page(ui: Ui, title: str, icon: int) -> bool` — A page header; True when the page's content is to be submitted now (open, or closing still), then call `dct_tool_box_page_end`.
- `dct_tool_box_page_end(ui: Ui)` — Close the active tool box page scope.
- `dct_tool_box_end(ui: Ui)` — Close the active tool box scope.
- `dct_tool_box_open(ui: Ui, label: str, page: int, multi: bool) -> bool` — Whether page `page` of tool box `label` is open (kept by id).

### `daomaiui.containers.track_stretch`

- `dct_track_stretch(weight: int) -> int` — A grid track that shares the room left with the other stretch tracks in proportion to `weight`.

### `daomaiui.core.context`

- `Ui` — Owns frame state, widget IDs, layout scopes, input routing, and the draw list.

- `dui_rects_overlap(ax: int, ay: int, aw: int, ah: int, bx: int, by: int, bw: int, bh: int) -> bool` — True when the two rectangles share at least one pixel (an empty rectangle overlaps nothing). For testing items against the rectangle of `Ui.drag_select`.
- `Ui.px(pt: int) -> int` — Points -> physical pixels at the current scale (rounded).
- `Ui.begin_frame(inp: UiInput)` — Consume the input snapshot and start a new UI frame.
- `Ui.end_frame()` — Finish the frame and finalize UI output. Close all layout and ID scopes first.
- `Ui.key_count(key: int) -> int` — How many key-down events for `key` (a `DUI_KEY_*` value or an upper-case ASCII letter/digit) arrived this frame, auto-repeats included. Widgets call this while they have focus.
- `Ui.take_cancel() -> bool` — True once per Escape press that nothing has used yet: not a popup or a modal (they close first, top-most first), and no earlier caller of this method. Application layers call it top-most first, so one Escape closes one thing: if large_view_open and ui.take_cancel(): large_view_open = False An Escape nobody takes removes the keyboard focus at `end_frame`.
- `Ui.xform_push(a: int, b: int, c: int, d: int, e: int, f: int, ia: int, ib: int, ic: int, jd: int, ie: int, jf: int)` — Everything painted and every rectangle registered until the matching `xform_pop` is seen through the affine map x' = (a x + c y) / 65536 + e, y' = (b x + d y) / 65536 + f (a..d 16.16; e, f 24.8 pixels), composed with the transforms already open; (ia .. jf) is its inverse in the same layout. Widget code does not call this: use `dfx_transform_begin` (dui_fx.tg), which builds both matrices. Inside, `pointer_x` / `pointer_y` and the clip rectangle are in the transformed space, so widgets hit-test, hover and drag unchanged. A layer begun inside (popup, window) is not transformed.
- `Ui.xform_pop()` — End the transform begun by the matching `xform_push`.
- `Ui.make_id(label: str) -> int` — Widget id = hash(id part of the label) chained on the id stack.
- `Ui.push_id_str(s: str)` — Push a widget ID scope derived from a string.
- `Ui.push_id_int(n: int)` — Push a widget ID scope derived from an integer.
- `Ui.pop_id()` — Restore the preceding widget ID scope.
- `Ui.mem_get(wid: int, key: int, default: int) -> int` — Read a stored widget integer or return the provided default.
- `Ui.mem_set(wid: int, key: int, value: int)` — Store an integer for a widget and key.
- `Ui.allocate(w: int, h: int)` — Reserve a w x h pixel rectangle at the layout cursor and advance it. The rectangle is left in `ax, ay, aw, ah`.
- `Ui.begin_row()` — Following widgets are placed left to right until `end_row`.
- `Ui.end_row()` — Close the active row layout.
- `Ui.begin_column()` — Following widgets are placed top to bottom until `end_column`.
- `Ui.end_column()` — Close the active column layout.
- `Ui.begin_row_wrapped()` — A row that starts a new line whenever the next widget does not fit in the width left (under the lowest widget of the line so far). A widget wider than the whole row gets a line of its own. Close with `end_row`. (dui_containers.tg: `dct_flow_begin`.)
- `Ui.wrap_fit(w: int)` — In a wrapped row: start the next line now unless `w` more pixels fit on this one. For an item made of several widgets (a column), whose width is known only from last frame.
- `Ui.push_layout_at(direction: int, x: int, y: int, bound_r: int)` — Open a layout (`DUI_DIR_*`) at the pixel position (x, y) whose widgets may reach `bound_r`, without reserving anything in the current layout: for containers that place their regions themselves (grid cells, splitter panes, tab pages). Close with `pop_layout_measure`.
- `Ui.pop_layout_measure()` — Close the layout of `push_layout_at`; the one under it does not move. Leaves its origin in `ax, ay` and the extent of what was laid out in it in `aw, ah` (pixels).
- `Ui.begin_layer(key: int, owner: int)` — Emit into layer `key` (`DUI_LAYER_*` plus an offset) on behalf of `owner` (an id; presses on it count as presses on that owner, so a sub-menu with the open popup's id as owner does not close it). The clip is the whole surface until `end_layer`.
- `Ui.end_layer()` — Close the active drawing layer.
- `Ui.mem_str_get(wid: int, key: int, default: str) -> str` — Retained text per (id, key), next to the int store (`mem_get`).
- `Ui.mem_str_set(wid: int, key: int, value: str)` — Store a string for a widget and key.
- `Ui.add_space(pt: int)` — Extra gap along the current layout direction.
- `Ui.available_width() -> int` — Return the remaining width in the active layout.
- `Ui.spacing()` — One more standard gap (`style.spacing_pt`) along the layout.
- `Ui.indent_by(pt: int)` — Shift the left edge of the current vertical layout by `pt` points (negative: back). Applies to the widgets that follow, until the layout ends or the opposite call.
- `Ui.indent()` — Indent the following widgets by one step (`style.indent_pt`).
- `Ui.unindent()` — Undo one `indent()`.
- `Ui.set_next_width(pt: int)` — Width, in points, of the next sizable widget (`text_edit` field, `slider` track, `progress` bar) instead of the style default.
- `Ui.set_next_width_fill()` — The next sizable widget takes all the width left in the layout.
- `Ui.push_clip(x: int, y: int, w: int, h: int)` — Restrict painting and hit-testing to the intersection of the current clip rectangle and (x, y, w, h).
- `Ui.pop_clip()` — Restore the previous clipping rectangle.
- `Ui.interact(wid: int, x: int, y: int, w: int, h: int, sense: int)` — Register widget `wid` at the given rectangle (pixels) and compute its response for this frame into `self.last`. Paints nothing. Every interactive widget, built-in or custom, calls this exactly once per frame; a custom-painted widget then draws with `self.draw` according to `self.last` (see also `area`, which allocates the rectangle too). `sense` is a set of `DUI_SENSE_*` bits; the usual sets are `DUI_SENSE_ONLY_HOVER`, `DUI_SENSE_ONLY_CLICK`, `DUI_SENSE_ONLY_DRAG` and `DUI_SENSE_CLICK_DRAG`, plus `DUI_SENSE_FOCUS` for a Tab stop. Who gets a press: the top-most rectangle under the pointer (the one submitted last on the nearest layer), if it senses CLICK or DRAG; a hover-only rectangle on top swallows the press. So a clickable child submitted after the draggable area it lies on wins the press, and the area gets presses on its bare parts. If the area also has `DUI_SENSE_DRAG_THROUGH`, a press on a click-only child that turns into a drag passes to the area (the child is then not clicked). Inside a disabled scope the rectangle still blocks what is under it but reports nothing except `last.contains_pointer`.
- `Ui.focus_ring()` — Draw the standard keyboard-focus outline around `self.last` if it has focus (for custom widgets; the built-in ones do this already).
- `Ui.area(label: str, w: int, h: int, sense: int) -> bool` — A custom widget in one call: reserve `w` x `h` PIXELS at the layout cursor (like `allocate`; use `px()` for points), register the rectangle under the id of `label` with `sense`, paint nothing. Returns True on the frame it is clicked; everything else is in `self.last` (the rectangle too): if ui.area("tile##7", tw, th, DUI_SENSE_CLICK_DRAG): open(7) fill = ui.style.col_widget if ui.last.hovered: fill = ui.style.col_widget_hover ui.draw.rect(ui.last.x, ui.last.y, ui.last.w, ui.last.h, fill, 0)
- `Ui.set_cursor(cursor: int)` — Ask for a pointer shape (`DUI_CURSOR_*`) for this frame; the last request of the frame wins. Typical use, right after a widget: if ui.last.hovered: ui.set_cursor(DUI_CURSOR_GRAB) if ui.last.dragged: ui.set_cursor(DUI_CURSOR_GRABBING) Widgets that sense a click (and not a drag) ask for the hand while hovered, a text field for the I-beam; everything else is the arrow.
- `Ui.mod_ctrl() -> bool` — Ctrl was held at the end of this frame's event batch (so: during the click being reported). Same for `mod_shift`, `mod_alt`.
- `Ui.mod_shift() -> bool` — Return whether Shift is active in the input frame.
- `Ui.mod_alt() -> bool` — Return whether Alt is active in the input frame.
- `Ui.request_focus(wid: int)` — Give the keyboard focus to widget `wid` (it must be submitted with `DUI_SENSE_FOCUS` this frame, or the focus is dropped again at `end_frame`). Call before the widget to have it focused this frame.
- `Ui.clear_focus()` — Take the keyboard focus away from whatever has it.
- `Ui.keep_tab(wid: int)` — While widget `wid` has the keyboard focus, deliver Tab and Shift+Tab to it as key events (`key_count(DUI_KEY_TAB)`) instead of moving the focus; Ctrl+Tab / Ctrl+Shift+Tab still move it. Call it every frame the widget wants this (a text area that indents); the claim lapses at the end of a frame in which nobody renewed it.
- `Ui.take_wheel_y() -> int` — The vertical wheel travel of this frame that no scroll area has used yet, in pixels (positive scrolls content up); it is then used up. A widget inside a scroll area that calls this while hovered gets the wheel before the area does (the area takes what is left in `end_scroll`); an area that cannot scroll further leaves the wheel for the area around it, and what nobody took is still in `ui.wheel_y` at the end of the frame.
- `Ui.take_wheel_x() -> int` — Return and consume the horizontal wheel delta.
- `Ui.raw_key_downs(key: int) -> int` — Key-down events for `key` in this frame's batch, auto-repeats included, whatever has the keyboard focus (unlike `key_count`, which is for the focused widget). See also `ui.events`.
- `Ui.raw_key_ups(key: int) -> int` — Key-up events for `key` in this frame's batch.
- `Ui.begin_disabled(disabled: bool)` — Start a scope whose widgets do not react while `disabled` is True (or while an enclosing scope is disabled: a scope cannot re-enable): ui.begin_disabled(not logged_in) if ui.button("Send"): ... ui.end_disabled() Inside, `interact` reports nothing but `last.contains_pointer`, the widgets are not Tab stops, and a widget that held the focus or a press loses it. Everything painted in the scope, by built-in and custom widgets alike, is faded to `style.disabled_alpha`. Always close with `end_disabled`.
- `Ui.end_disabled()` — Restore the preceding disabled scope and appearance.
- `Ui.fade_exempt(start: int, end: int)` — Inside a disabled scope: the draw commands `start` .. `end` (draw list indices) are not faded by `end_disabled`. The style sheet calls this for a widget whose `:disabled` rule matched, so that the rule alone decides how the disabled widget looks.
- `Ui.is_enabled() -> bool` — False inside a disabled scope.
- `Ui.anim_id(wid: int, slot: int) -> int` — An id for the `slot`-th animation of widget `wid`, for a widget that animates more than one thing.
- `Ui.animate_bool_eased(aid: int, target: bool, duration_ms: int, easing: int) -> int` — How far the two-state thing `aid` is towards "on": 0 .. 1000 permille, moving towards `target` over `duration_ms` of the injected time (`UiInput.time_ms`) and shaped by `easing` (`DUI_EASE_*`). Call it every frame the thing is shown: t = ui.animate_bool(ui.last.id, on, 150) knob_x = dui_lerp(x0, x1, t) fill = dui_lerp_color(col_off, col_on, t) The first call for an id returns the target at once (nothing moves when a widget appears). Turning back half-way takes half the time. While the value is moving a repaint is requested within `style.anim_frame_ms`; at rest nothing is requested, so an idle interface stays idle. The state of an id that is not asked about for a frame is dropped. `duration_ms` = `DUI_ANIM_DEFAULT_MS` uses `style.anim_ms`; 0 switches at once.
- `Ui.animate_bool(aid: int, target: bool, duration_ms: int) -> int` — `animate_bool_eased` with the style's easing (`style.anim_easing`).
- `Ui.animate_value_eased(aid: int, target: int, duration_ms: int, easing: int) -> int` — An int that follows `target`: when the target changes, the returned value moves from where it is to the new target over `duration_ms`, shaped by `easing`. For a progress bar that fills smoothly, a tile that slides to its new place, a panel that opens: shown = ui.animate_value(ui.make_id("bar"), percent * 10, 400) Integers only: animate in the unit you paint in (pixels, permille). First call, repaint requests and clean-up as for `animate_bool`.
- `Ui.animate_value(aid: int, target: int, duration_ms: int) -> int` — `animate_value_eased` with the style's easing.
- `Ui.anim_count() -> int` — Animation entries held right now (one per id animated during the last frame).
- `Ui.anim_moving(aid: int) -> bool` — True while the animation `aid` has not reached its target.
- `Ui.begin_overlay()` — Start painting above everything except the tooltip: windows, modals and popups included. For what follows the pointer or floats over the interface: a drag ghost, a count pill, touch dots, a magnifier. ui.begin_overlay() ui.draw.rect(ui.pointer_x + 12, ui.pointer_y + 12, 40, 20, col, 4) ui.end_overlay() The clip is the whole surface until `end_overlay`. Paint with `ui.draw`; widgets submitted here are on the overlay layer too.
- `Ui.end_overlay()` — Close the active overlay drawing layer.
- `Ui.drag_select(label: str, x: int, y: int, w: int, h: int) -> bool` — A rubber-band selection area over the rectangle (x, y, w, h) (pixels; pass the rectangle of the grid's CONTENT, which moves when it is scrolled, so the band stays anchored to the content). Submit it BEFORE the items, so that the items lie on it and win their own presses: if ui.drag_select("band", gx, gy, gw, gh): for each item: inside = dui_rects_overlap(ui.sel_x, ui.sel_y, ui.sel_w, ui.sel_h, ix, iy, iw, ih) cleared = ui.last.clicked # a plain click on the bare area ...items... A press on a bare part of the area that becomes a drag pulls out a rectangle from the press point to the pointer. A press on an item that senses only clicks does the same once it becomes a drag (that item is then not clicked); an item that senses drags keeps its own. Returns True on every frame the rectangle exists, the frame of the release included; the rectangle, limited to the area and at least one pixel in each direction, is in `ui.sel_x, sel_y, sel_w, sel_h`. `self.last` is the area's response: `drag_started`, `dragged`, `drag_released` (commit the selection), `clicked`, `secondary_clicked`. The band is painted by the toolkit above the items of its layer.
- `Ui.paint_rrect(x: int, y: int, w: int, h: int, r: int, color: int)` — Filled rounded rectangle (r = 0: square corners; r >= h/2: pill).
- `Ui.paint_rrect4(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, color: int)` — Filled rounded rectangle with a radius per corner.
- `Ui.paint_gradient(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, deg: int, c0: int, c1: int)` — Rounded rectangle filled with a CSS linear gradient c0 -> c1 at angle `deg` over the shape's own box.
- `Ui.paint_gradient_in(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, gx: int, gy: int, gw: int, gh: int, deg: int, c0: int, c1: int, opacity: int)` — As `paint_gradient`, with the gradient laid over the box (gx, gy, gw, gh) (a header that continues a larger gradient) and an opacity 0..255.
- `Ui.paint_stroke(x: int, y: int, w: int, h: int, r: int, width: int, align: int, color: int)` — Outline of a rounded rectangle, `width` wide, `align` = DUI_STROKE_INSIDE (a CSS border), _CENTER or _OUTSIDE (a ring).
- `Ui.paint_stroke4(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, width: int, align: int, color: int)` — Draw a rounded rectangle outline with independent corner radii.
- `Ui.paint_shadow1(x: int, y: int, w: int, h: int, r: int, dx: int, dy: int, blur: int, spread: int, color: int, occluded: bool)` — One CSS box-shadow layer of the box (x, y, w, h, r). `occluded`: an opaque box of the same geometry is painted right after (the pixels under it are skipped).
- `Ui.paint_shadow(x: int, y: int, w: int, h: int, r: int, layers: list[int], occluded: bool)` — A multi-layer shadow: `layers` holds five ints per layer (dx, dy, blur, spread, colour), painted in order (the style's form).
- `Ui.shadow_layers(which: int) -> list[int]` — A copy of the style's shadow preset `which` (DUI_SHADOW_*).
- `Ui.paint_shadow_preset(x: int, y: int, w: int, h: int, r: int, which: int, occluded: bool)` — The style's shadow preset `which` (DUI_SHADOW_SMALL, _MODAL, _POPUP, _TILE_HOVER, _TOAST, _KNOB) under the box.
- `Ui.paint_circle(cx: int, cy: int, r: int, color: int)` — Draw a filled circle in the visible area.
- `Ui.paint_circle_stroke(cx: int, cy: int, r: int, width: int, color: int)` — Circle outline centred on radius `r`.
- `Ui.paint_ellipse(cx: int, cy: int, rx: int, ry: int, color: int)` — Draw a filled ellipse in the visible area.
- `Ui.paint_arc(cx: int, cy: int, r: int, width: int, a0: int, a1: int, cap: int, color: int)` — Ring segment from angle a0 to a1 (24.8 degrees, clockwise from +x; 270 = up); cap DUI_CAP_BUTT or DUI_CAP_ROUND.
- `Ui.paint_sweep(x: int, y: int, w: int, h: int, r: int, width: int, t0: int, t1: int, cap: int, color: int)` — Part of a rounded rectangle's outline (centred on it), from t0 to t1 in 1/65536 of the perimeter, clockwise from the left end of the top edge: a moving highlight on a ring.
- `Ui.paint_line(x0: int, y0: int, x1: int, y1: int, width: int, cap: int, color: int)` — Anti-aliased line segment.
- `Ui.paint_polyline(xs: list[int], ys: list[int], width: int, closed: bool, color: int)` — Polyline with round joins and caps; a translucent one has no darker joints.
- `Ui.paint_polygon(xs: list[int], ys: list[int], color: int)` — Filled polygon (convex or not, either orientation).
- `Ui.paint_text(x: int, y: int, s: str, font: int, color: int) -> int` — One line of text with the top of its box at (x, y) PIXELS (text positions are whole pixels); returns its width in pixels.
- `Ui.paint_image(image: int, x: int, y: int, w: int, h: int, r: int, tint: int, sampling: int)` — [ONO-0407] The whole of image `image` (an id of the application's `UiImages`) into the box (x, y, w, h), 24.8, corner radius `r` (anti-aliased through the painter's coverage), `tint` 0xAARRGGBB (0xFFFFFFFF = as is; the alpha is the opacity) and `sampling` DUI_SAMPLE_NEAREST (0) or DUI_SAMPLE_BILINEAR (1).
- `Ui.paint_image_ex(image: int, x: int, y: int, w: int, h: int, sx: int, sy: int, sw: int, sh: int, tl: int, tr: int, br: int, bl: int, tint: int, sampling: int)` — `paint_image` of the source rectangle (sx, sy, sw, sh) of the image (24.8 image pixels; sw = 0: all of it), with a radius per corner: crops (cover fit), atlases, a zoomed part of a video frame.
- `Ui.image(image: int, w_pt: int, h_pt: int)` — [ONO-0407] The image widget: reserve `w_pt` x `h_pt` points at the layout cursor and show the whole image there, bilinear. It senses nothing (`ui.last` is its rectangle with id 0); put an `interact` on the same rectangle for a clickable picture.
- `Ui.font_of(size_pt: int, bold: bool) -> int` — Font handle for kit text of `size_pt` (points-as-pixels: 14 is 14 px at 100 %) in the body face or, with `bold`, the semibold one. With the built-in bitmap font: the body font (`self.font`).
- `Ui.take_width(default_px: int) -> int` — The width given by `set_next_width` / `set_next_width_fill` for this widget (and forget it), else `default_px`. For custom widgets.
- `Ui.add_space_px(d: int)` — `add_space` in pixels (may be negative).
- `Ui.request_repaint(after_ms: int)` — Ask for another frame within `after_ms` (0 = at once); the smallest request of the frame wins. For custom animations.
- `Ui.begin_group(label: str, w: int, pad: int) -> int` — [ONO-0403] Start a container `w` pixels wide (0: the width left in the layout) at the layout cursor, whose content is laid out vertically `pad` pixels inside it. Its rectangle, with the height measured last frame, is in `cont_x / cont_y / cont_w / cont_h` right after this call: paint the background then (it lies under the content). Close with `end_group`, which advances the parent layout by the real size and asks for one more frame when it changed. Returns the group's id. (dui_kit's card is one.)
- `Ui.end_group()` — Close `begin_group`. `self.last` becomes the group's rectangle.
- `Ui.paint_check(x: int, y: int, size: int, state: int, hover: bool)` — Kit look check box at (x, y), `size` pixels: state 0 = empty (a 1.5 px border, accent on hover), 1 = some (accent fill, minus), 2 = all (accent fill, check mark).
- `Ui.paint_radio(x: int, y: int, size: int, selected: bool, hover: bool)` — Kit look radio circle at (x, y), `size` pixels.
- `Ui.label(text: str)` — Static text. A "\\n" in `text` starts a new line; the lines are left-aligned and never wrapped (see `label_wrap`).
- `Ui.label_wrap(text: str, align: int)` — A paragraph: `text` broken into lines that fit the width left in the layout (or `set_next_width`), each line placed by `align` (`DUI_ALIGN_LEFT / CENTER / RIGHT`). Breaks at spaces and at "\\n"; a word wider than the whole width is broken between code points. `self.last` is the block's rectangle.
- `Ui.label_fit(text: str, align: int)` — One line that never exceeds the width left in the layout (or `set_next_width`): text that is too long is cut and ends in "...". `align` places it in that width.
- `Ui.selectable(label: str, selected: bool) -> bool` — A row of text that can be clicked, as wide as the layout allows: the item of a list, a combo or a menu. Drawn highlighted while `selected`. Returns True on the frame it is clicked. Consecutive selectables in a vertical layout touch (no spacing between rows).
- `Ui.button(label: str) -> bool` — A push button. Returns True on the frame it is clicked; details are in `self.last`.
- `Ui.small_button(label: str) -> bool` — A button with tight padding, for toolbars and table rows.
- `Ui.text_button(label: str) -> bool` — A button with no frame: accent-coloured text, underlined while hovered (a link). Returns True on the frame it is clicked.
- `Ui.checkbox(label: str, checked: bool) -> bool` — A check box with a text label. Pass the current value, store the returned one: `opt = ui.checkbox("Option", opt)`. `self.last.changed` is True on the frame the value flipped.
- `Ui.separator()` — A thin rule across the current layout (vertical layout: a horizontal line over the available width; row: a vertical line).
- `Ui.collapsing(label: str) -> bool` — A header that opens and closes. Returns True while open; the open/closed state is retained by the toolkit under the widget id: if ui.collapsing("Advanced"): ui.label("...")
- `Ui.radio(label: str, current: int, value: int) -> int` — A radio button standing for `value` in a group that shares one int: mode = ui.radio("Small", mode, 0) mode = ui.radio("Large", mode, 1) Drawn selected when `current == value`. Returns `value` on the frame it is clicked, else `current`; `self.last.changed` says which.
- `Ui.slider(label: str, value: int, lo: int, hi: int) -> int` — An int slider over `lo..hi` (inclusive). Pass the current value, store the returned one: `vol = ui.slider("Volume", vol, 0, 100)`. Drag the knob or press anywhere on the track. With keyboard focus: Left/Down and Right/Up step by 1, PageDown/PageUp by a tenth of the range, Home/End jump to the ends. `self.last.changed` is True on a frame the value changed. The track is `style.slider_w_pt` wide unless `set_next_width` was called; the label is drawn to its right. `self.last` is the track's rectangle.
- `Ui.progress(value: int, total: int)` — A progress bar showing `value` out of `total` (clamped), with the percentage as text. Not interactive. `style.slider_w_pt` wide unless `set_next_width` / `set_next_width_fill` was called.
- `Ui.text_edit(label: str, text: str) -> str` — A single-line text field. Pass the current text, store the returned one: `name = ui.text_edit("Name", name)`. Click or Tab to focus. While focused it consumes the frame's text and key events: typing, Backspace/Delete, Left/Right/Home/End (Ctrl: by word), Shift to select, Ctrl+A, Ctrl+C/X (sets `out.copy_*`), Ctrl+V (sets `out.paste_requested`; the back end answers with `UiInput.text`), Ctrl+Z/Y, Escape to leave. Click places the caret, dragging selects. `self.last.changed` is True when the text changed this frame, `self.last.submitted` when Enter was pressed. The field is `style.edit_w_pt` wide unless `set_next_width` was called; the label is drawn to its right (use "##id" for a field with no label). `self.last` is the field's rectangle. The caret rectangle is reported in `out.ime_*` with `out.ime_wanted`.
- `Ui.text_edit_ex(label: str, text: str, hint: str, lead_pt: int) -> str` — [ONO-0403] `text_edit` with a `hint` shown while the text is empty and `lead_pt` points of room before the text (for an icon the caller paints, e.g. a search field's magnifier).
- `Ui.begin_scroll(label: str, w_pt: int, h_pt: int)` — Open a scroll area `w_pt` x `h_pt` points (0 = the width left in the layout / the height left on the surface). Widgets up to `end_scroll` are laid out in a vertical layout inside it, clipped to it and shifted by the retained scroll offset. `label` is only an id (it is not drawn) and scopes the ids of the content. Scrolls with the wheel while the pointer is over it, by dragging its background, and with its scrollbars (drag the thumb or press on the track). Bars appear when last frame's content was larger than the view. Offset and measured content size are in the retained store: `DUI_MEM_SCROLL_X/Y`, `DUI_MEM_CONTENT_W/H` under `make_id(label)`.
- `Ui.end_scroll()` — Close the scroll area opened by `begin_scroll`: measure the content, apply the wheel, draw and run the scrollbars, store the new offset. `self.last` becomes the area's rectangle.
- `Ui.scrollbar_paint(horizontal: bool, tx: int, ty: int, tw: int, th: int, pos: int, thumb: int, state: int)` — [ONO-0477] The stock look of a scroll bar: the track (tx, ty, tw, th) and the thumb at `pos` along it, `thumb` long; `state` 1 hovered, 2 pressed.
- `Ui.scroll_offset_y(label: str) -> int` — Vertical offset, in pixels, of the scroll area `label` (call at the id-stack level where its `begin_scroll` is called).
- `Ui.set_scroll_y(label: str, offset_px: int)` — Set the vertical offset of the scroll area `label`; it is clamped to the content when the area is next submitted.
- `Ui.grid_begin(label: str, item_w: int, item_h: int, gap: int, count: int)` — Start a grid of `count` items, each `item_w` x `item_h` PIXELS with `gap` pixels between them, as many columns as fit the width left in the layout. The grid reserves its whole content size at once (so a scroll area around it has the right scrollbar range), but only the rows that intersect the current clip, plus `grid_overscan` rows on each side, are submitted: ui.begin_scroll("wall", 0, 0) ui.grid_begin("devices", tw, th, gap, len(devices)) i = ui.grid_first while i < ui.grid_last: ui.grid_item(i) # layout cursor at item i, id scope i dk_tile(ui, "tile", tw, th, ...) i += 1 ui.grid_end() ui.end_scroll() So 1,000 items cost only the visible ones. Ids inside an item are scoped by its index (stable while scrolling). While the pointer is over the grid's area and no widget has the keyboard focus, Page Up / Page Down / Home / End / Up / Down scroll the enclosing scroll area (applied at `end_scroll`, like the wheel). The content rectangle is in `grid_x, grid_y, grid_w, grid_h` right after this call: submit a `drag_select` over it before the items for rubber-band selection (`grid_select_range` then names the rows the band covers, visible or not). One grid open at a time.
- `Ui.list_begin(label: str, item_h: int, gap: int, count: int)` — `grid_begin` with one column as wide as the layout: a virtualized list of `count` rows `item_h` pixels high. Items are submitted with `grid_item` and the list is closed with `grid_end`.
- `Ui.grid_item_box(i: int)` — The rectangle of item `i` of the open grid, in screen pixels, into `ax, ay, aw, ah` (pure arithmetic: for items that are not laid out, e.g. to test them against a selection band).
- `Ui.grid_item(i: int)` — Lay out item `i` next: the layout cursor goes to its top-left (a vertical layout as wide as the item), the id stack is scoped by `i` until the next `grid_item` or `grid_end`, and its rectangle is in `ax, ay, aw, ah` for painting directly.
- `Ui.grid_select_range(x: int, y: int, w: int, h: int)` — The index range of the rows of the open grid that the rectangle (x, y, w, h) (screen pixels, e.g. `sel_x .. sel_h` of `drag_select`) touches, into `grid_sel_first` .. `grid_sel_last` (empty when it misses). Test the items in it with `grid_item_box` + `dui_rects_overlap`: rows scrolled out of view are included.
- `Ui.grid_end()` — Close the grid opened by `grid_begin`. `self.last` becomes the grid's content rectangle (id of its label).
- `Ui.begin_at(x: int, y: int, w: int)` — Lay out the following widgets in a vertical layout whose top-left corner is (x, y) PIXELS and whose width is `w`, without taking any room in the current layout. Close with `end_at`.
- `Ui.end_at()` — Close `begin_at` (the parent layout does not move).
- `Ui.scrollbar(bid: int, horizontal: bool, tx: int, ty: int, tw: int, th: int, content: int, view: int, offset: int) -> int` — The stock scrollbar (the one `end_scroll` draws) on the track (tx, ty, tw, th) pixels, for `content` pixels seen through `view` pixels at `offset`; registers widget `bid` and returns the offset after the user's dragging or track press.
- `Ui.begin_window(title: str, x_pt: int, y_pt: int, w_pt: int, h_pt: int) -> bool` — Open a floating panel with a title bar at (`x_pt`, `y_pt`), `w_pt` wide. `h_pt` is the height of the body; 0 fits the body to its content (measured last frame). Widgets up to `end_window` are laid out vertically inside the body and clipped to it; the title scopes their ids. The user can drag the window by its title bar; the position is then retained (`DUI_MEM_WIN_X/Y`, pixels). A window takes no space in the surrounding layout and is not clipped by it. It lies on its own layer above the ordinary content, whatever the submission order; among windows, the one pressed most recently is in front (`DUI_MEM_WIN_Z`), and a new window starts in front. Returns True (the content should be submitted); always close with `end_window`.
- `Ui.begin_window_closable(title: str, is_open: bool, x_pt: int, y_pt: int, w_pt: int, h_pt: int) -> bool` — A window with a close button in its title bar. Pass whether it is open and store the result: show = ui.begin_window_closable("Tools", show, 40, 40, 200, 0) if show: ...content... ui.end_window() While `is_open` is False nothing is shown and False is returned. Returns False on the frame the close button is clicked. Always close with `end_window`, whatever was returned.
- `Ui.end_window()` — Close the window opened by `begin_window`. `self.last` becomes the window's rectangle (title bar included).
- `Ui.open_popup_at(name: str, x: int, y: int)` — Open the popup `name` with its top-left corner at the point (x, y), pixels; it is moved as needed to stay on the surface. Submit it with `begin_popup(name)` / `end_popup()` as usual.
- `Ui.begin_context_menu(name: str) -> bool` — A context menu for the widget submitted just before this call: a secondary (right) click on that widget opens the popup `name` at the pointer. Returns True while it is open; then submit the items and call `end_context_menu` (only then): ui.button("File 1") if ui.begin_context_menu("file_menu"): if ui.menu_item("Open"): ... ui.menu_separator() if ui.menu_item_enabled("Delete", can_delete): ... ui.end_context_menu() It is an ordinary popup: it closes on a press outside it (either button; a right click elsewhere opens it there instead), on Escape, or when an item is chosen. In a loop over many widgets either scope each call with `push_id_*` (one menu per widget) or open one shared popup yourself: `if ui.last.secondary_clicked: ui.open_popup_at("menu", ui.sec_x, ui.sec_y)`.
- `Ui.end_context_menu()` — Close a context menu whose `begin_context_menu` returned True.
- `Ui.menu_separator()` — A thin rule between groups of menu items.
- `Ui.menu_item_enabled(label: str, enabled: bool) -> bool` — `menu_item` that is shown faded and does nothing while `enabled` is False.
- `Ui.open_modal(name: str)` — Open the modal `name` on top of whatever is open (see `begin_modal`). Opening one that is open already does nothing.
- `Ui.close_modal()` — Close the top-most open modal, if any.
- `Ui.modal_is_open(name: str) -> bool` — Return whether the named modal is active.
- `Ui.begin_modal(name: str, w_pt: int) -> bool` — Submit the modal `name` if it is open. Returns True while it is; then submit its content and call `end_modal` (only then): if ui.button("Delete"): ui.open_modal("confirm") if ui.begin_modal("confirm", 280): ui.label("Delete 3 devices?") if ui.button("OK"): delete() ui.close_modal() ui.end_modal() A modal is a panel `w_pt` points wide, as high as its content (measured last frame), centred on the surface, on a layer above the windows. Under it a scrim (`style.col_scrim`) covers the whole surface and takes the pointer, so nothing below reacts: no hover, no click, no wheel, no tooltip; Tab moves only among the modal's widgets and a widget below that had the focus loses it. Popups (combo lists, menus) opened from the modal lie above it. Modals stack: one opened while another is open goes on top. Escape closes the top-most one (after an open popup); so does `close_modal`, or not submitting it for a frame. Its name scopes the ids inside it, and is itself global (not scoped by `push_id_*`, a window or another modal), so `open_modal` may be called from anywhere.
- `Ui.end_modal()` — Close the modal opened by a `begin_modal` that returned True. `self.last` becomes the panel's rectangle.
- `Ui.open_popup(name: str)` — Open the popup `name`, anchored under the widget submitted just before this call (`self.last`): if ui.button("Options"): ui.open_popup("opts") if ui.begin_popup("opts"): if ui.menu_item("Reset"): ... ui.end_popup() One popup is open at a time; opening another replaces it.
- `Ui.close_popup()` — Close the open popup, if any.
- `Ui.popup_is_open(name: str) -> bool` — Return whether the named popup is active.
- `Ui.begin_popup(name: str) -> bool` — Submit the popup `name` if it is open. Returns True while it is; then submit its content and call `end_popup` (only then). A popup is a panel on the popup layer, above windows and content, placed under its anchor (above it when there is no room below) and sized to its content as measured last frame. It closes on a press outside it, on Escape, by `close_popup`, by a `menu_item`, or when it is not submitted for a frame. Its name scopes the ids inside it.
- `Ui.end_popup()` — Close the popup opened by a `begin_popup` that returned True. `self.last` becomes the popup's rectangle.
- `Ui.menu_item(label: str) -> bool` — A `selectable` row that also closes the open popup when clicked. Returns True on the frame it is clicked.
- `Ui.begin_menu(label: str) -> bool` — A menu: a button that opens a popup under itself. Returns True while the popup is open; then submit `menu_item`s (or any widgets) and call `end_menu` (only then). Put several in a `begin_row` for a menu bar: while one menu is open, hovering another switches to it. ui.begin_row() if ui.begin_menu("File"): if ui.menu_item("Open"): ... ui.end_menu() ui.end_row() `self.last` is the button when False is returned.
- `Ui.end_menu()` — Close a menu whose `begin_menu` returned True.
- `Ui.combo(label: str, current: int, items: list[str]) -> int` — A drop-down list: a box showing `items[current]` that opens a popup with every item. Pass the selected index, store the returned one: `mode = ui.combo("Mode", mode, names)`. Click (or Enter/Space when focused) opens and closes the list; a click on an item selects it and closes; a press elsewhere or Escape closes without selecting. With focus and the list closed, Up/Down step through the items. `self.last.changed` is True on the frame the index changed. The box is `style.slider_w_pt` wide unless `set_next_width` was called; the label is drawn to its right. `self.last` is the box. An index outside the list shows an empty box.
- `Ui.tooltip(text: str) -> bool` — Attach a tooltip to the widget submitted just before this call: ui.button("Save") ui.tooltip("Write the file to disk") It appears after the pointer has rested on that widget for `style.tooltip_delay_ms` (measured with `UiInput.time_ms`) and is painted on top of the frame, near the pointer. Returns True on the frames it is shown. `self.last` is left unchanged. It works for any response: a built-in widget, a custom one made with `interact` / `area`, a widget with no id (label, progress), and a disabled widget (to say why it is disabled).
- `Ui.tooltip_after(text: str, delay_ms: int) -> bool` — `tooltip` with its own delay in milliseconds (0: at once).

### `daomaiui.core.types`

- `UiInput.push_event(kind: int, a: int, b: int, c: int)` — Append one raw input event with three integer fields.
- `UiInput.pointer_move(x: int, y: int)` — Update the pointer position and enqueue a move event.
- `UiInput.pointer_button(button: int, down: bool)` — Update the button state and enqueue a transition at the current pointer position.
- `UiInput.pointer_leave()` — Clear pointer presence and enqueue a leave event.
- `UiInput.wheel(dx: int, dy: int)` — Enqueue horizontal and vertical wheel deltas.
- `UiInput.key(key: int, down: bool)` — Enqueue a key transition with the current modifier state.
- `UiInput.text(s: str)` — Enqueue committed text input.
- `UiInput.ime_preedit(s: str, sel_start: int, sel_end: int)` — Enqueue IME composition text with its selection range.
- `UiInput.ime_commit(s: str)` — Enqueue the final text from IME composition.
- `UiInput.touch_down(touch_id: int, x: int, y: int)` — Raw touch event plus pointer emulation for the first finger.
- `UiInput.touch_move(touch_id: int, x: int, y: int)` — Enqueue a touch move. Touch ID zero also updates the pointer.
- `UiInput.touch_up(touch_id: int, x: int, y: int)` — Enqueue a touch release. Touch ID zero also releases the primary pointer button.
- `UiInput.frame_done()` — Drop the consumed event batch; the scalar state persists.
- `UiDrawList.clear()` — Clear command, string and auxiliary payload storage.
- `UiDrawList.ext_at() -> int` — Offset the next parameter block will get (never 0).
- `UiDrawList.ext_push(v: int)` — Append an integer to auxiliary drawing data.
- `UiDrawList.gradient(bx: int, by: int, bw: int, bh: int, deg: int, c0: int, c1: int) -> int` — Store a two-stop gradient block; returns its offset for the `grad` argument of `rrect` / `rrect_stroke` / `ellipse`. All 24.8.
- `UiDrawList.gradient_stops(bx: int, by: int, bw: int, bh: int, deg: int, pos: list[int], cols: list[int]) -> int` — Store a gradient block with any number of stops.
- `UiDrawList.rrect(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, color: int, grad: int)` — Anti-aliased rounded rectangle, per-corner radii, 24.8.
- `UiDrawList.rrect_stroke(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, width: int, align: int, color: int, grad: int)` — Outline of a rounded rectangle; `align` = DUI_STROKE_INSIDE (0), CENTER (1) or OUTSIDE (2) (dui_paint).
- `UiDrawList.shadow(x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, dx: int, dy: int, blur: int, spread: int, color: int, flags: int)` — One CSS box-shadow layer of the box (x, y, w, h, radii).
- `UiDrawList.ellipse(x: int, y: int, w: int, h: int, width: int, color: int, grad: int)` — Ellipse in the box; `width` 0 = filled, else a centred stroke.
- `UiDrawList.arc(cx: int, cy: int, r: int, width: int, a0: int, a1: int, cap: int, color: int)` — Append a stroked circular arc command.
- `UiDrawList.sweep(x: int, y: int, w: int, h: int, r: int, width: int, t0: int, t1: int, cap: int, color: int)` — Append a stroked sweep along a rounded rectangle.
- `UiDrawList.path(xs: list[int], ys: list[int], width: int, flags: int, color: int)` — Polyline (round joins and caps) or filled polygon, points 24.8.
- `UiDrawList.same_as(cmds: list[int], strs: list[str], ext: list[int]) -> bool` — True when this list equals the given one (cmds, strs and ext): a back end that keeps the last rendered list skips a frame with an identical one.
- `UiDrawList.push(kind: int, x: int, y: int, w: int, h: int, color: int, p1: int, p2: int)` — Append a raw drawing command and its operands.
- `UiDrawList.clip(x: int, y: int, w: int, h: int)` — Append a clipping rectangle command.
- `UiDrawList.rect(x: int, y: int, w: int, h: int, color: int, radius: int)` — Append a filled rectangle with the supplied corner radius.
- `UiDrawList.rect_stroke(x: int, y: int, w: int, h: int, color: int, radius: int, width: int)` — Append a rectangle outline with the supplied corner radius and width.
- `UiDrawList.line(x0: int, y0: int, x1: int, y1: int, color: int, thickness: int)` — Append a line segment with the requested thickness.
- `UiDrawList.text(x: int, y: int, w: int, h: int, color: int, s: str, font: int)` — Append text with its bounds, color and font.
- `UiDrawList.image(x: int, y: int, w: int, h: int, tint: int, image: int)` — The whole of image `image` stretched over the PIXEL rectangle (x, y, w, h), square corners, bilinear.
- `UiDrawList.image_ex(x: int, y: int, w: int, h: int, image: int, sx: int, sy: int, sw: int, sh: int, tl: int, tr: int, br: int, bl: int, tint: int, sampling: int)` — [ONO-0407] IMAGE command: the source rectangle (sx, sy, sw, sh) of image `image` (24.8 image pixels; sw = 0: all of it) into the box (x, y, w, h) (24.8) with corner radii, tint and sampling (0 nearest, 1 bilinear). The version slot is filled by `UiImages.stamp`.
- `UiDrawList.size() -> int` — Length of `cmds` in ints (count() * DUI_CMD_STRIDE).
- `UiDrawList.sort_segments(segs: list[int])` — Reorder the commands by layer (DESIGN.md 5.3). `segs` holds records of 2 ints, (layer key >= 0, offset into `cmds` where the segment starts), in emission order: the first starts at 0, each segment ends where the next begins and the last at the end of the list. Segments are stably sorted by key, so segments of one layer keep their order. `strs` and `ext` are untouched (commands index them). Every segment must begin with a CLIP command, because after sorting it follows a different segment.
- `UiDrawList.fade_range(start: int, end: int, alpha_permille: int)` — Multiply the alpha of every command's color in the offsets `start` .. `end` of `cmds` (as returned by `size()`) by `alpha_permille` / 1000. CLIP commands are left alone. Used for disabled scopes: whatever was painted inside, by a built-in or a custom widget, comes out faded.
- `UiDrawList.count() -> int` — Return the number of commands in the draw list.
- `UiDrawList.kind(i: int) -> int` — Read the command kind at index `i`.
- `UiDrawList.x(i: int) -> int` — Read the first x coordinate at index `i`.
- `UiDrawList.y(i: int) -> int` — Read the first y coordinate at index `i`.
- `UiDrawList.w(i: int) -> int` — Read the width operand or second x coordinate, depending on the command kind.
- `UiDrawList.h(i: int) -> int` — Read the height operand or second y coordinate, depending on the command kind.
- `UiDrawList.color(i: int) -> int` — Read the color operand of the command.
- `UiDrawList.p1(i: int) -> int` — Read the first kind-specific operand.
- `UiDrawList.p2(i: int) -> int` — Read the second kind-specific operand.
- `UiDrawList.text_of(i: int) -> str` — The string of TEXT command `i`.
- `UiOutput.reset()` — Reset cursor, repaint, clipboard and IME output to frame defaults.
- `UiOutput.set_cursor(cursor: int)` — Pointer shape wanted this frame (`DUI_CURSOR_*`). The last call of the frame wins; `reset` (every `begin_frame`) goes back to the arrow.
- `UiOutput.set_wants(pointer: bool, keyboard: bool)` — Set whether the UI wants pointer and keyboard input.
- `UiOutput.set_ime(x: int, y: int, w: int, h: int)` — A text field has focus: ask for the IME / soft keyboard, with the caret rectangle (physical pixels) for placing the candidate window.
- `UiOutput.request_copy(text: str)` — Ask the back end to put `text` on the clipboard.
- `UiOutput.request_paste()` — Ask the back end to deliver the clipboard as `UiInput.text(s)` in the next frame.
- `UiOutput.request_repaint(after_ms: int)` — Keep the smallest requested delay.
- `UiResponse.reset(wid: int, x: int, y: int, w: int, h: int)` — Initialize the response for a widget and reset interaction flags.
- `UiResponse.set_gesture(double_clicked: bool, dragged: bool)` — Set the double-click and drag flags.
- `UiResponse.set_enabled(enabled: bool)` — Set whether the responding widget is enabled.
- `UiResponse.set_pointer(contains_pointer: bool, rel_x: int, rel_y: int)` — Record pointer containment and widget-relative position.
- `UiResponse.set_buttons(secondary_clicked: bool, middle_clicked: bool, press_began: bool, released: bool)` — Record secondary and middle clicks, press start and release.
- `UiResponse.set_drag(started: bool, released: bool, dx: int, dy: int, total_x: int, total_y: int)` — Record drag transitions and per-frame and cumulative movement.
- `UiResponse.set_focus_change(gained: bool, lost: bool)` — Record whether the widget gained or lost focus.
- `UiResponse.set_state(hovered: bool, pressed: bool, clicked: bool, focused: bool)` — Set hover, press, click and focus state.
- `UiResponse.set_changed(changed: bool)` — Set the value-changed flag.
- `UiResponse.set_submitted(submitted: bool)` — Set the submission flag.

### `daomaiui.dialogs.about`

- `ddl_about_open(ui: Ui, id: str)` — Open the About dialog with the given ID.
- `ddl_about(ui: Ui, id: str, name: str, version: str, text: str, links: list[str], icon_image: int, cls: str = "") -> int` — An about box: an icon area (image `icon_image` of the application's `UiImages`, or when 0 a painted tile with the first letter of `name`), the application `name`, its `version`, a wrapped `text`, and a link button per entry of `links` (the labels; the application opens the addresses). Returns DDL_RES_LINK + i on the frame link i is clicked (the box stays open), Close when it is closed, else 0.

### `daomaiui.dialogs.color`

- `ddl_hsv_pack(h: int, s: int, v: int) -> int` — H (0..359 degrees), S and V (0..255) in one int.
- `ddl_hsv_h(p: int) -> int` — Read the hue component from packed HSV.
- `ddl_hsv_s(p: int) -> int` — Read the saturation component from packed HSV.
- `ddl_hsv_v(p: int) -> int` — Read the value component from packed HSV.
- `ddl_rgb_to_hsv(argb: int) -> int` — The HSV of the colour's RGB (alpha ignored), packed with `ddl_hsv_pack`: hue 0..359 degrees (0 for greys), saturation and value 0..255. Pure integer arithmetic, rounded to nearest.
- `ddl_hsv_to_rgb(h: int, s: int, v: int) -> int` — The opaque colour 0xFFRRGGBB of H (degrees, any int: taken modulo 360), S and V (0..255, clamped).
- `ddl_color_hex(argb: int, with_alpha: bool) -> str` — "#RRGGBB", or "#AARRGGBB" with `with_alpha`.
- `ddl_color_parse_hex(s: str) -> int` — The colour of "#RGB", "#RRGGBB" or "#AARRGGBB" (the # is optional, case does not matter) as 0xAARRGGBB (opaque unless 8 digits), or -1.
- `ddl_color_set(st: DdlColor, argb: int)` — Make `argb` the colour; the HSV follows (the hue and the saturation stay when the colour is grey or black).
- `ddl_color_set_hsv(st: DdlColor, h: int, s: int, v: int)` — Make the colour of H, S, V (keeping the alpha); RGB follows.
- `ddl_color_set_alpha(st: DdlColor, a: int)` — Replace the alpha channel, clamped to 0–255.
- `ddl_color_remember(st: DdlColor, argb: int)` — Put `argb` first in the recent colours (at most 10, no duplicates).
- `ddl_color_open(ui: Ui, id: str, st: DdlColor, initial: int)` — Open the colour dialog `id` on `initial` (0xAARRGGBB).
- `ddl_color_basic(i: int) -> int` — The i-th colour of the basic row.
- `ddl_color_picker_width(ui: Ui) -> int` — Pixels `ddl_color_picker` takes in its natural layout (`w_pt` 0) at the current scale and spacing, alpha bar or not.
- `ddl_color_picker(ui: Ui, label: str, st: DdlColor, show_alpha: bool, cls: str = "", w_pt: int = 0) -> bool` — The embeddable colour picker (no dialog chrome): a saturation / value square with a hue bar, optionally an alpha bar over a checker pattern, old / new preview, fields for R, G, B, H, S, V (A) and hex, a row of basic colours and a row of recent colours. All of them edit `st` and keep each other consistent. Mouse (drag in the square and the bars), keyboard (Tab to a square or bar and the arrow keys, Shift for bigger steps). `label` scopes the ids. Returns True on the frames the colour changed. [ONO-0479] Width: `w_pt` 0 is the natural layout (about 450 pt at the stock spacing; `ddl_color_picker_width(ui)` gives it in pixels). A `w_pt` > 0 is the most the picker may take: when the natural layout is wider, the square shrinks first (down to 120 pt, the fields staying at its right); below that the preview and the fields go under the square, which takes the width less its hue bar (176 pt at most), and the fields narrow. The swatch rows wrap to as many swatches as fit. Down to `DDL_COLOR_PICKER_MIN_PT` (180 pt) everything fits in `w_pt`; a smaller value lays out as that minimum. A `w_pt` at least the natural width gives the natural layout, pixel for pixel.
- `ddl_color(ui: Ui, id: str, st: DdlColor, title: str, show_alpha: bool, cls: str = "") -> int` — The colour dialog (QColorDialog): `ddl_color_picker` with OK and Cancel. OK keeps `st.argb` (and puts it first in `st.recent`); Cancel, Escape and the header button restore the colour the dialog was opened with. Returns OK, Cancel or 0.

### `daomaiui.dialogs.error_log`

- `ddl_error_log_hidden(st: DdlErrorLog, message: str) -> bool` — True when `message` was dismissed with "show this message again" switched off.
- `ddl_error_log_post(ui: Ui, id: str, st: DdlErrorLog, message: str) -> bool` — Report `message` (QErrorMessage::showMessage): shown at once, or queued behind the one on screen; ignored (False) when the user switched it off before. Returns True when it will be shown.
- `ddl_error_log(ui: Ui, id: str, st: DdlErrorLog, title: str, cls: str = "") -> int` — The error message dialog: shows `st.current` (an error icon, a Close button and the check box "Show this message again", ticked at first). Closing with the box cleared remembers the message in `st.hidden`; then the next queued message follows. Returns Close on the frame a message is closed, else 0. Call every frame.

### `daomaiui.dialogs.files`

- `ddl_files_join(path: str, sep: str, name: str) -> str` — `name` inside the folder `path`.
- `ddl_files_is_root(path: str, sep: str) -> bool` — Return whether the path represents a filesystem root for the supplied separator.
- `ddl_files_parent(path: str, sep: str) -> str` — The folder that contains `path` (a root is its own parent).
- `ddl_files_parts(path: str, sep: str) -> list[str]` — The non-empty names between the separators of `path`.
- `ddl_files_segments(path: str, sep: str) -> list[str]` — The labels of the clickable segments of the path bar: "/" for a root of a posix path, "C:" for a drive, then one per folder.
- `ddl_files_segment_path(path: str, sep: str, i: int) -> str` — The folder that segment `i` of `ddl_files_segments` stands for.
- `ddl_files_size_text(n: int) -> str` — A file size for the details view: "812 B", "1.5 KB", "3.2 MB".
- `ddl_files_ext_match(name: str, exts: str) -> bool` — Whether the file `name` is in the extension list `exts` ("png;jpg"; "" or "*" is every file; the match ignores case).
- `ddl_files_first_ext(exts: str) -> str` — The first extension of `exts` ("png;jpg" gives "png"); "" for all.
- `ddl_files_add_place(st: DdlFiles, label: str, path: str)` — A shortcut of the places column (Home, Documents, a drive...).
- `ddl_files_add_filter(st: DdlFiles, label: str, exts: str)` — A file type of the filter box: `label` ("Images") and the extension list `exts` ("png;jpg;gif"; "" for every file).
- `ddl_files_begin_entries(st: DdlFiles, path: str)` — The application starts giving the entries of the folder `path` (the answer to a request, or an update of the current folder: the selection is kept when the folder is the same).
- `ddl_files_add(st: DdlFiles, name: str, is_dir: bool, size: int, modified: str)` — One entry of the folder (between begin and end).
- `ddl_files_end_entries(st: DdlFiles)` — All the entries were given.
- `ddl_files_take_request(st: DdlFiles) -> int` — The request the dialog made this frame (DDL_FREQ_*; 0 for none); it is cleared. Read `st.req_path` / `st.req_name` for its details.
- `ddl_files_open(ui: Ui, id: str, st: DdlFiles, mode: int, folder: str, name: str, multi: bool)` — Open the file dialog `id` (the same id as the `ddl_file_open` / `ddl_file_save` / `ddl_folder` call): `mode` is DDL_FMODE_*, `folder` the folder to start in, `name` the initial file name (save), `multi` allows several files (open). The dialog asks for the entries of `folder` with a GO request.
- `ddl_files_count(st: DdlFiles) -> int` — Return the number of accepted file-dialog results.
- `ddl_files_update_order(st: DdlFiles)` — Make `st.order` the entry numbers shown, in the order shown: the folders first, then the files that match the type filter, sorted by the chosen column (cached until the entries, the sorting or the filter change).
- `ddl_files_selected_names(st: DdlFiles) -> list[str]` — Return names for the currently selected rows that are still valid.
- `ddl_file_open(ui: Ui, id: str, st: DdlFiles, title: str, cls: str = "") -> int` — The Open File dialog (QFileDialog::getOpenFileName / getOpenFileNames): places, a path bar, the entries as a list or with details (click a header to sort), a name field, a type filter. Folders open on a double click or Enter; `st.multi` allows Ctrl / Shift selection. Returns OK (the full paths are `st.results`), Cancel or 0.
- `ddl_file_save(ui: Ui, id: str, st: DdlFiles, title: str, cls: str = "") -> int` — The Save File dialog: as `ddl_file_open`, with a name to type, New folder, the first extension of the chosen type added to a name that has none, and a confirmation when the file exists. Returns OK, Cancel or 0.
- `ddl_folder(ui: Ui, id: str, st: DdlFiles, title: str, cls: str = "") -> int` — The Choose Folder dialog: only folders are listed; OK chooses the selected folder (or the current one when none is selected), a double click enters a folder. Returns OK, Cancel or 0.
- `ddl_fakefs_add(fs: DdlFakeFs, parent: str, name: str, is_dir: bool, size: int, modified: str)` — Add a file or directory record to the in-memory filesystem fixture.
- `ddl_fakefs_has_folder(fs: DdlFakeFs, path: str) -> bool` — Return whether a directory exists in the in-memory filesystem fixture.
- `ddl_fakefs_populate(fs: DdlFakeFs, st: DdlFiles, path: str)` — Give the dialog the entries of `path`.
- `ddl_fakefs_serve(fs: DdlFakeFs, st: DdlFiles) -> int` — Take the dialog's request and carry it out; returns the request.
- `ddl_fakefs_demo() -> DdlFakeFs` — A small tree: /home/user with Documents, Pictures (40 images, to scroll) and Music, a few files, and a mix of upper and lower case.
- `ddl_files_demo_setup(st: DdlFiles)` — Places and filters that go with `ddl_fakefs_demo`.

### `daomaiui.dialogs.font`

- `ddl_font_clear(st: DdlFont)` — Forget the families.
- `ddl_font_add_family(st: DdlFont, name: str, regular_id: int, bold_id: int, italic_id: int)` — Offer a family: `regular_id`, `bold_id`, `italic_id` are font registry ids (0: the built-in font), -1 where there is no such face.
- `ddl_font_from_registry(st: DdlFont, names: list[str])` — Offer the built-in bitmap font and every face of the font registry (`dui_fonts`) as a family with a regular style only; `names[i]` names registry id i + 1 ("Font N" where `names` is shorter).
- `ddl_font_face(st: DdlFont) -> int` — The registry id of the chosen face (0: built-in; -1: none).
- `ddl_font_handle(st: DdlFont, scale_permille: int) -> int` — Font handle for the chosen face and size at the DPI scale.
- `ddl_font_open(ui: Ui, id: str, st: DdlFont, family: int, style: int, size: int)` — Open the font dialog `id` with the given family index, style and size chosen.
- `ddl_font(ui: Ui, id: str, st: DdlFont, title: str, sample: str, cls: str = "") -> int` — The font dialog (QFontDialog): a list of families, the styles the family has, a size field with a list of sizes, and a preview line `sample` in the chosen font. OK is disabled while the size is not a number from 1 to 400. The choice is `st.family`, `st.style`, `st.size` (use `ddl_font_handle`). Returns OK, Cancel or 0.

### `daomaiui.dialogs.input`

- `ddl_text_valid(text: str, required: bool, max_len: int) -> bool` — The simple rule of the text dialog: not empty when `required`, at most `max_len` characters when `max_len` > 0.
- `ddl_number_valid(s: str, decimals: int) -> bool` — `s` is a number: optional sign, digits, and when `decimals` > 0 an optional point with at most `decimals` digits after it.
- `ddl_number_value(s: str, decimals: int) -> int` — The value of a valid number text, scaled by 10^decimals ("2.5", 2 gives 250). 0 for an invalid text.
- `ddl_number_text(v: int, decimals: int) -> str` — `v` (scaled by 10^decimals) as text with `decimals` digits after the point.
- `ddl_input_text_open(ui: Ui, id: str, st: DdlInput, initial: str)` — Open the text dialog `id` editing `st.text`, starting from `initial`.
- `ddl_input_text(ui: Ui, id: str, st: DdlInput, title: str, prompt: str, hint: str, password: bool, required: bool, max_len: int, cls: str = "") -> int` — A text input dialog (QInputDialog::getText): `prompt`, a field with a `hint` while empty, optionally in password mode (bullets). The rule: `required` (not empty) and `max_len` (0: unlimited; typing stops there). OK is disabled while the text breaks the rule. The text is `st.text` after OK. Returns OK, Cancel (also Escape and the header close button) or 0.
- `ddl_input_number_open(ui: Ui, id: str, st: DdlInput, initial: int, decimals: int)` — Open the number dialog `id` (`ddl_input_int` / `ddl_input_float`) starting from `initial` (scaled by 10^decimals).
- `ddl_input_int_open(ui: Ui, id: str, st: DdlInput, initial: int)` — Open a numeric input dialog with zero decimal places.
- `ddl_input_float_open(ui: Ui, id: str, st: DdlInput, initial: int, decimals: int)` — Open a numeric input dialog with a fixed-point initial value and the supplied decimal precision.
- `ddl_input_int(ui: Ui, id: str, st: DdlInput, title: str, prompt: str, lo: int, hi: int, step: int, cls: str = "") -> int` — A whole-number input dialog: a field plus minus / plus buttons (Up / Down in the field too), range `lo`..`hi`, `step`. OK is disabled while the text is not a number in range. The value is `st.ival` after OK.
- `ddl_input_float(ui: Ui, id: str, st: DdlInput, title: str, prompt: str, lo: int, hi: int, step: int, decimals: int, cls: str = "") -> int` — A decimal-number input dialog; `lo`, `hi`, `step` and the value (`st.ival`) are fixed point scaled by 10^`decimals` (2 decimals: 150 is 1.50). The text takes at most `decimals` digits after the point.
- `ddl_input_item_open(ui: Ui, id: str, st: DdlInput, index: int)` — Open the item dialog `id` with item `index` chosen (-1: none).
- `ddl_input_item(ui: Ui, id: str, st: DdlInput, title: str, prompt: str, items: list[str], cls: str = "") -> int` — A choose-from-a-list dialog: `prompt` over a scrolling list; click, Up / Down / Home / End choose (`st.index`), a double click or Enter is OK. OK is disabled while nothing is chosen.

### `daomaiui.dialogs.message`

- `ddl_message_open(ui: Ui, id: str)` — Open the message box `id`.
- `ddl_message_set_details(ui: Ui, id: str, shown: bool)` — Expand or collapse the details area of the message `id`.
- `ddl_message_set_checked(ui: Ui, id: str, ticked: bool)` — Set the check box of the message `id` (before it is shown).
- `ddl_message_checked(ui: Ui, id: str) -> bool` — The "do not show again" box of the message `id` as it was when the dialog closed (valid until it is opened again).
- `ddl_message(ui: Ui, id: str, kind: int, title: str, text: str, details: str, buttons: int, default_btn: int, check_label: str, cls: str = "") -> int` — A message box: icon of `kind`, `title` in the header, `text` wrapped, an optional `details` area ("" for none) that expands under a "Show details" button, an optional check box `check_label` ("" for none; read it with `ddl_message_checked`) and the standard `buttons` (a DDL_BTN_* set) with `default_btn` the one Enter activates. Escape is the cancel button. Returns the code of the button that closed it (0 while open).
- `ddl_info(ui: Ui, id: str, title: str, text: str) -> int` — An information message with an OK button.
- `ddl_warning(ui: Ui, id: str, title: str, text: str) -> int` — A warning with an OK button.
- `ddl_error(ui: Ui, id: str, title: str, text: str) -> int` — An error with a Close button.
- `ddl_question(ui: Ui, id: str, title: str, text: str) -> int` — A question with Yes and No buttons (No is the default).

### `daomaiui.dialogs.modal`

- `ddl_is_open(ui: Ui, id: str) -> bool` — True while the dialog `id` is open.
- `ddl_open(ui: Ui, id: str)` — Open the dialog `id` (all dialogs: the `<dialog>_open` functions call this and set up their own values first).
- `ddl_close(ui: Ui, id: str)` — Close the dialog `id` from the application (nothing is reported).
- `ddl_icon(ui: Ui, kind: int, x: int, y: int, size: int)` — The painted icon of a message of `kind` (DDL_KIND_*) in the pixel square (x, y, size, size).

### `daomaiui.dialogs.notifications`

- `ddl_notify(st: DdlNotes, kind: int, text: str, action: str, duration_ms: int) -> int` — Post a notification of `kind` (DDL_KIND_*, DDL_KIND_SUCCESS) with an optional `action` button label ("" for none) that stays `duration_ms` (0: 4 s, 8 s for an error). Returns its id (1, 2, ...).
- `ddl_notify_count(st: DdlNotes) -> int` — Return the number of active notifications.
- `ddl_notify_dismiss(st: DdlNotes, id: int)` — Remove the notification `id` (nothing when it is gone already).
- `ddl_notify_clear(st: DdlNotes)` — Clear active notifications.
- `ddl_notifications(ui: Ui, st: DdlNotes, cls: str = "") -> int` — The notification centre; call it every frame (it draws above everything, bottom right, the newest at the bottom). A notification leaves when its time is up, when its X is clicked, or after its action button; while the pointer is over one its time stands still. Returns the id of the notification whose action button was clicked this frame (0 otherwise; `st.dismiss_id` is the one the X removed). It asks for a frame only for the next expiry: nothing while none is posted, nothing while the pointer holds them.

### `daomaiui.dialogs.palette`

- `ddl_palette_clear(st: DdlPalette)` — Clear commands and shortcut labels and update the palette revision.
- `ddl_palette_add(st: DdlPalette, code: int, name: str, shortcut: str)` — A command: `code` (1 to 65535) is returned when it is run.
- `ddl_fuzzy_score(query: str, text: str) -> int` — How well `query` matches `text` as a fuzzy (subsequence) search; -1 for no match; an empty query matches everything with 0.
- `ddl_palette_update(st: DdlPalette)` — Recompute `st.shown` (indexes of the matching commands, best first; equal scores keep the order they were added in) when the query or the commands changed.
- `ddl_palette_open(ui: Ui, id: str, st: DdlPalette)` — Open the palette `id` with an empty search.
- `ddl_command_palette(ui: Ui, id: str, st: DdlPalette, placeholder: str, cls: str = "") -> int` — A command palette (Ctrl+Shift+P style): a search field over the commands, fuzzy matching with the matched letters highlighted, the shortcut of each command on the right, Up / Down / Page Up / Page Down move, Enter or a click runs the chosen command, Escape or a click outside closes it. Returns the code of the command run, or DDL_RES_DISMISSED when it was closed without one, or 0.

### `daomaiui.dialogs.progress`

- `ddl_progress_open(ui: Ui, id: str, min_ms: int)` — Start the progress dialog `id`. It appears only when `min_ms` milliseconds have passed without `ddl_progress_finish` (a short job never shows it); 0 shows it at once. Keep calling `ddl_progress` every frame.
- `ddl_progress_active(ui: Ui, id: str) -> bool` — True from `ddl_progress_open` until the job is finished or cancelled (also while the dialog is still waiting for its minimum duration).
- `ddl_progress_shown(ui: Ui, id: str) -> bool` — True while the dialog is on screen.
- `ddl_progress_finish(ui: Ui, id: str)` — The job is done: the dialog goes away (nothing is reported).
- `ddl_progress(ui: Ui, id: str, title: str, label: str, permille: int, cancelable: bool, indeterminate: bool, cls: str = "") -> int` — A progress dialog (QProgressDialog): `label`, a bar at `permille` (0..1000) with the percentage, or a moving bar when `indeterminate`, and a Cancel button when `cancelable` (Escape and the header button too; a dialog that is not cancelable ignores them). Returns Cancel on the frame the user cancels, else 0. Call `ddl_progress_finish` when the job is done. It asks for frames only while it is shown and moving.

### `daomaiui.dialogs.sheet`

- `ddl_sheet(dark: bool = False) -> str` — The style sheet of the dialogs and notifications, light or `dark` (load with `dss_load`).
- `ddl_sheet_dark() -> str` — The dark variant: the same rules over dark `:root` colours (`ddl_sheet(True)`, kept for older callers).

### `daomaiui.dialogs.wizard`

- `ddl_wizard_clear(st: DdlWizard)` — Clear all wizard steps and return to page zero.
- `ddl_wizard_add_page(st: DdlWizard, step: str, title: str, subtitle: str)` — A page: `step` is its short name in the step indicator, `title` and `subtitle` head the page.
- `ddl_wizard_open(ui: Ui, id: str, st: DdlWizard)` — Open the wizard `id` on its first page.
- `ddl_wizard_go(st: DdlWizard, page: int)` — Go to page `page` (the application may skip pages).
- `ddl_wizard_begin(ui: Ui, id: str, st: DdlWizard, title: str, body_h_pt: int, cls: str = "") -> int` — Start the wizard `id` (`title` in its header). Returns 0 while it is closed, 1 while it is open (then draw the body of page `st.page` and call `ddl_wizard_end`; the body is kept at least `body_h_pt` points high so the dialog does not change size from page to page), 2 on the one frame it was closed with Escape or the header button (treat as Cancel).
- `ddl_wizard_end(ui: Ui, id: str, st: DdlWizard, valid: bool, cls: str = "") -> int` — Finish the body and draw the buttons: Back (disabled on the first page), Next (Finish on the last page; disabled while `valid` is False) and Cancel. Returns OK on Finish, Cancel on Cancel (also Escape and the header button), else 0; Back and Next change `st.page`.

### `daomaiui.inputs.calendar`

- `din_cal_day_enabled(o: DinCalOpts, dt: int) -> bool` — Whether `dt` can be selected under `o`'s limits.
- `din_cal_grid_start(year: int, month: int, week_start: int) -> int` — The first date of the 6 x 7 grid that shows `month`.
- `din_calendar(ui: Ui, label: str, date: int, o: DinCalOpts, cls: str = "") -> int` — A month calendar (QCalendarWidget): `day = din_calendar(ui, "##c", day, o)`. A header with the month and buttons for the previous / next month and year, a weekday row (from `o.week_start`), a 6 x 7 grid of days with `o.today` marked, the selected day filled, days outside `o.lo .. o.hi`, in `o.disabled` or (with `o.disable_weekends`) on a weekend faded and not selectable, optional ISO week numbers. Mouse: click a day (one of a neighbouring month too). Keyboard while focused: arrows move a cursor by a day or a week, PageUp/PageDown by a month (with Ctrl or Shift by a year), Home/End to the month's first / last day, Enter or Space selects. With `o.range_mode` two picks set `o.range_a .. o.range_b` (shown as a band). `o.picked` is True on the frame a day was chosen; the returned date is the last day picked.

### `daomaiui.inputs.combo_edit`

- `din_combo_edit(ui: Ui, label: str, text: str, le: DinLineOpts, co: DinCompleterOpts, cls: str = "") -> str` — An editable combo box (QComboBox, editable): a line edit with a drop-down button. The button (or Down) lists every item; typing filters the list (`co.mode`, usually DIN_FILTER_CONTAINS) and completes inline; Up/Down, Enter, click and Escape as `din_completer`. Any text may be entered, not only an item.

### `daomaiui.inputs.completer`

- `din_filter(items: list[str], text: str, mode: int) -> list[int]` — Indices of the items that match `text` (ASCII letters compared without case): DIN_FILTER_PREFIX, items that start with it; DIN_FILTER_CONTAINS, items that contain it. An empty text matches every item.
- `din_completer(ui: Ui, label: str, text: str, le: DinLineOpts, co: DinCompleterOpts, cls: str = "") -> str` — A `din_line_edit` (options `le`) with completion from `co.items` (QCompleter): typing completes inline (the added part selected, so the next key replaces it and Backspace removes it) and opens a popup of the matches (`co.mode`: prefix or substring, ASCII case ignored, the matched part underlined). Up/Down move through the rows, Enter or a click takes one (`co.accepted`, `co.accepted_index`), Escape closes the popup and leaves the field focused.

### `daomaiui.inputs.date_edit`

- `din_datetime_clamp(v: int, o: DinDateOpts, has_date: bool, has_time: bool) -> int` — Clamp the enabled date and time components to the corresponding ranges in the options.
- `din_date_edit(ui: Ui, label: str, date: int, o: DinDateOpts, cls: str = "") -> int` — A date field (QDateEdit) on a packed date (yyyymmdd): `d = din_date_edit(ui, "Due", d, o)`. Format `o.fmt` (default "dd/MM/yyyy"; "yyyy-MM-dd", "d MMM yyyy", ...). The field is made of sections: click one or move with Left/Right (Home/End; typing a separator moves on); Up/Down step it (PageUp/PageDown by 10; the wheel while hovered and focused), wrapping inside the section; digits type it, moving on when it is full. The value is kept in `o.lo .. o.hi` and the day in its month. The calendar button (or Alt+Down) opens a `din_calendar` popup with `o.cal`'s options; picking a day closes it. A date of 0 shows `o.cal.today` (or 2000-01-01).
- `din_time_edit(ui: Ui, label: str, secs: int, o: DinDateOpts, cls: str = "") -> int` — A time field (QTimeEdit) on seconds since midnight; format `o.fmt` (default "HH:mm"; "HH:mm:ss", "h:mm AP"). Range `o.tlo .. o.thi`. Editing as `din_date_edit`; no popup.
- `din_datetime_edit(ui: Ui, label: str, value: int, o: DinDateOpts, cls: str = "") -> int` — A date-and-time field (QDateTimeEdit) on a packed date-time (din_datetime(date, secs)); format `o.fmt` (default "dd/MM/yyyy HH:mm"). The date is kept in `o.lo .. o.hi`, the time of day in `o.tlo .. o.thi`. Editing and the popup as `din_date_edit`.

### `daomaiui.inputs.date_time`

- `din_is_leap(y: int) -> bool` — Return whether the year is a Gregorian leap year.
- `din_days_in_month(y: int, m: int) -> int` — Return the length of the given month, accounting for leap years.
- `din_date(y: int, m: int, d: int) -> int` — Encode year, month and day as `YYYYMMDD`.
- `din_date_y(dt: int) -> int` — Extract the year from a packed date.
- `din_date_m(dt: int) -> int` — Extract the month from a packed date.
- `din_date_d(dt: int) -> int` — Extract the day of the month from a packed date.
- `din_date_valid(dt: int) -> bool` — Check that the packed date is a valid calendar date in years 1–9999.
- `din_days_from_civil(y: int, m: int, d: int) -> int` — Days from 1970-01-01 to the date (y >= 1).
- `din_date_to_days(dt: int) -> int` — Convert a packed date to the civil day counter.
- `din_days_to_date(n: int) -> int` — The packed date `n` days after 1970-01-01.
- `din_weekday(dt: int) -> int` — 0 = Monday .. 6 = Sunday.
- `din_iso_week(dt: int) -> int` — ISO 8601 week number (1..53): the week of the year that holds its Thursday.
- `din_add_days(dt: int, k: int) -> int` — Return the date offset by the given number of days.
- `din_add_months(dt: int, k: int) -> int` — `k` months later (earlier for k < 0); the day is clamped to the length of the month (31 Jan + 1 month = 28/29 Feb).
- `din_add_years(dt: int, k: int) -> int` — Return the date offset by the given number of years using month arithmetic.
- `din_date_clamp(dt: int, lo: int, hi: int) -> int` — `dt` limited to lo..hi (0 for an open end).
- `din_days_between(a: int, b: int) -> int` — Return the signed number of days from `a` to `b`.
- `din_time(h: int, m: int, s: int) -> int` — Convert hours, minutes and seconds to seconds since midnight.
- `din_datetime(dt: int, secs: int) -> int` — Combine the packed date and seconds since midnight into one integer.
- `din_datetime_date(v: int) -> int` — Extract the packed date from a date-time integer.
- `din_datetime_secs(v: int) -> int` — Extract seconds since midnight from a date-time integer.
- `din_month_name(m: int) -> str` — Return the English month name, or an empty string for an out-of-range month.
- `din_month_short(m: int) -> str` — Return the first three letters of the month name.
- `din_weekday_short(wd: int) -> str` — Return the abbreviated weekday, wrapping the index modulo seven.
- `DinDateFmt.parse(fmt: str)` — Replace the current format with parsed date and time sections.
- `DinDateFmt.count() -> int` — Return how many sections the format contains.
- `DinDateFmt.sections() -> list[int]` — Token indices of the editable sections, in order.
- `din_section_value(kind: int, dt: int, secs: int) -> int` — The number a section shows (AM/PM: 0 or 1).
- `din_section_text(kind: int, pad: int, lit: str, dt: int, secs: int) -> str` — Render one literal, calendar or clock section of a format.
- `din_format_datetime(fmt: str, dt: int, secs: int) -> str` — `dt` (packed date) and `secs` (time of day) written with `fmt`.
- `din_format_date(fmt: str, dt: int) -> str` — Format a packed date using the supplied pattern.
- `din_format_time(fmt: str, secs: int) -> str` — Format seconds since midnight using the supplied pattern.
- `din_section_set(kind: int, v: int, dt: int, secs: int) -> int` — The date-time (packed, din_datetime) with the section `kind` set to `v`; the day is clamped to the month. `v` must be in the section's range (din_section_range).
- `din_section_range(kind: int, dt: int) -> int` — lo * 10000 + hi of a section's values (the day: of dt's month).
- `din_parse_datetime(fmt: str, text: str) -> int` — `text` read with `fmt`: the packed date-time (din_datetime; a format without a date gives 1970-01-01), or -1 when it does not match or is not a real date.
- `din_parse_date(fmt: str, text: str) -> int` — The packed date of `text` read with `fmt`, or -1.

### `daomaiui.inputs.font_combo`

- `din_font_combo(ui: Ui, label: str, current: int, names: list[str], font_ids: list[int], cls: str = "") -> int` — A font chooser (QFontComboBox): a drop-down of `names`, each drawn in its own face when `font_ids[i]` is registered (dui_fonts; 0 or an unknown id: the current font). Returns the selected index. Click (or Enter/Space, Alt+Down) opens the list; Up/Down step through the fonts while closed and move the highlight while open; Enter or a click selects; Escape or a press outside closes.

### `daomaiui.inputs.key_sequence`

- `din_key_name(key: int) -> str` — Name of a DUI_KEY_* / letter / digit key as shortcuts write it.
- `din_key_text(key: int, mods: int) -> str` — "Ctrl+Shift+K": the modifiers (Ctrl, Alt, Shift, Meta) then the key.
- `din_key_parse(s: str) -> int` — A shortcut text back to key * 16 + modifiers (-1 if unknown).
- `din_key_sequence(ui: Ui, label: str, seq: str, cls: str = "") -> str` — A shortcut recorder (QKeySequenceEdit): while focused it shows "Press a shortcut" and the next key pressed, with its modifiers, becomes the value ("Ctrl+Shift+K", see din_key_text); Backspace or Delete without modifiers clears it, Escape leaves without a change, Tab moves on. The clear button empties it.

### `daomaiui.inputs.line_edit`

- `DinPattern.compile(p: str)` — Compile pattern text for subsequent matching.
- `DinPattern.matches(t: int, cp: int) -> bool` — Code point `cp` is in the class of token `t`.
- `DinPattern.state_of(text: str) -> int` — DIN_STATE_* of `text` against the compiled pattern.
- `din_pattern_state(pattern: str, text: str) -> int` — DIN_STATE_* of `text` for `pattern` (see the pattern engine above): `din_pattern_state("[A-Z]{2}\\d{3,4}", "AB12")` is intermediate, "AB123" acceptable, "A1" invalid. A character-class validator is the pattern `[...]*` (or `[...]{0,n}`).
- `din_line_validate(o: DinLineOpts, text: str) -> int` — DIN_STATE_* of `text` under the validator chosen in `o`.
- `DinMask.parse(mask: str, blank: str)` — Parse the mask and select its placeholder character.
- `DinMask.size() -> int` — Return the number of positions in the parsed mask.
- `DinMask.required(i: int) -> bool` — Return whether mask position `i` requires a character.
- `DinMask.fits(i: int, cp: int) -> bool` — Test whether a Unicode code point fits mask position `i`.
- `DinMask.blank_text() -> str` — Generate the initial mask text with literals and placeholders.
- `DinMask.is_shaped(text: str) -> bool` — `text` already has the mask's shape (one code point per position, literals in place, each input position blank or fitting).
- `DinMask.type_char(text: str, pos: int, cp: int) -> bool` — Type `cp` with the caret at `pos`: it fills the next input position if it fits there; a separator character jumps past the next literal equal to it (typing "." in an address moves on to the next group); anything else is refused (returns False, nothing changes). Result in `r_text`, `r_pos`.
- `DinMask.type_text(text: str, pos: int, s: str) -> int` — `type_char` for every code point of `s` (a paste); characters that fit nowhere are dropped. Returns how many were taken.
- `DinMask.erase(text: str, a: int, b: int) -> str` — Blank every input position in [a, b).
- `DinMask.back(text: str, pos: int)` — Backspace at `pos`: blank the input position before the caret (literals are stepped over) and put the caret there.
- `DinMask.forward(text: str, pos: int)` — Delete at `pos`: blank the next input position; the caret stays.
- `DinMask.complete(text: str) -> bool` — Every required position is filled.
- `DinMask.stripped(text: str) -> str` — The text without blanks (Qt's `text()`), literals kept.
- `DinMask.normalize(text: str) -> str` — `text` in the mask's shape: as is when it has it already, else typed into an empty mask character by character ("192.168.1.1" becomes "192.168.1__.1__" for "000.000.000.000").
- `din_mask_normalize(mask: str, text: str) -> str` — `text` shaped by `mask` (see DinMask.normalize).
- `din_mask_text(mask: str, value: str) -> str` — The value of a masked field without its blank characters.
- `din_mask_complete(mask: str, value: str) -> bool` — Validate that the value fills all required positions of the supplied mask.
- `din_icon(ui: Ui, kind: int, cx: int, cy: int, size: int, color: int, bg: int)` — Icon `kind` centred on (cx, cy), `size` across, all 24.8: the DK_ICON_* of dui_kit plus DIN_ICON_*; `bg` is the colour under it (the eye is cut out of it).
- `din_line_edit(ui: Ui, label: str, text: str, o: DinLineOpts, cls: str = "") -> str` — Render and process a single-line text field using the supplied options.

### `daomaiui.inputs.numbers`

- `din_strip_sep(s: str, sep: str) -> str` — `s` without the thousands separator `sep` (one code point).
- `din_format_int(v: int, thousands: bool) -> str` — `v` in decimal; with `thousands`, groups of three digits separated by ",".
- `din_format_fixed(scaled: int, decimals: int, thousands: bool) -> str` — A fixed-point number (`scaled` = value * 10^decimals) as text with exactly `decimals` digits after the point.
- `din_float_to_fixed(x: float, decimals: int) -> int` — `x` * 10^decimals rounded half away from zero.
- `din_fixed_to_float(scaled: int, decimals: int) -> float` — Convert a scaled integer to a floating-point value using the specified number of decimal places.
- `din_parse_int(s: str) -> int` — The whole number in `s` (optional sign, digits); 0 when there are no digits. Use the validators to know whether the text is a number.
- `din_parse_fixed(s: str, decimals: int) -> int` — The number in `s` ("-12.5") as value * 10^decimals; extra decimals are cut.
- `din_validate_int(text: str, lo: int, hi: int) -> int` — DIN_STATE_* of `text` as a whole number in [lo, hi]: empty or a lone sign is intermediate; anything but an optional sign and digits is invalid; a number out of range is intermediate when more digits could bring it into range (10..99 and "5"), invalid when they cannot (0..255 and "300").
- `din_validate_real(text: str, lo: float, hi: float, decimals: int) -> int` — DIN_STATE_* of `text` as a number in [lo, hi] with at most `decimals` digits after the point ("." is the decimal point). Same range rules as `din_validate_int`; more decimals than allowed is invalid.

### `daomaiui.inputs.pin_input`

- `din_pin_input(ui: Ui, label: str, code: str, n: int, secret: bool, cls: str = "") -> str` — `n` boxes for a one-time code or PIN: `pin = din_pin_input(ui, "PIN", pin, 6, True)`. Digits fill the boxes left to right (the focus marks the next box); Backspace empties the last filled one; a paste fills from the start with the digits it holds. `secret` shows dots. `ui.last.submitted` is True on the frame the last box was filled.

### `daomaiui.inputs.sheet`

- `din_sheet(dark: bool = False) -> str` — The style sheet of the input widgets of this module (every type and part listed in docs/css_types_inputs.md), light or `dark`. `dss_load(din_sheet())`; the colours are `--din-*` variables, so an application can load its own `:root` after it.
- `din_sheet_dark() -> str` — The same sheet in dark colours: `din_sheet(True)` (kept for older callers).

### `daomaiui.inputs.spin`

- `din_hold_steps(ui: Ui, bid: int, flags: int, accel: bool) -> int` — Press-and-hold auto-repeat of the button `bid` whose `_din_btn_hit` flags are given: 1 step on the press, then after `_DIN_HOLD_DELAY_MS` one step every `_DIN_HOLD_MS` while held. With `accel` the interval shrinks to 20 ms over the first 15 repeats and, after 40 repeats, every repeat is 10 steps. Asks for the frame of the next repeat.
- `din_spin_int(ui: Ui, label: str, value: int, o: DinSpinOpts, cls: str = "") -> int` — A whole-number spin box (QSpinBox): `n = din_spin_int(ui, "Count", n, o)`. Type a number (it is validated as typed: refused when it cannot be in `o.lo .. o.hi`, amber while it is not yet; Enter clamps what was typed), or step it: Up/Down by `o.step`, PageUp/PageDown by `o.page_step`, the wheel while hovered (and focused, unless `o.wheel_needs_focus` is False), and the two arrow buttons, which repeat while held (faster with `o.accel`). `o.wrap` goes from one end to the other. `o.prefix` / `o.suffix` are shown around the number, `o.thousands` groups its digits, `o.special_text` stands for the minimum. The label is drawn to the right.
- `din_spin_float(ui: Ui, label: str, value: float, o: DinSpinOpts, cls: str = "") -> float` — A real-number spin box (QDoubleSpinBox) with `o.decimals` digits after the point, range `o.flo .. o.fhi` and step `o.fstep`; otherwise as `din_spin_int`. Values are handled in fixed point, so stepping 0.1 ten times gives exactly 1.0 and the value returned is unchanged (the same float) until the user changes it.

### `daomaiui.inputs.tag_input`

- `din_tag_input(ui: Ui, label: str, tags: list[str], o: DinTagOpts, cls: str = "") -> list[str]` — Tags as chips followed by a text entry: `tags = din_tag_input(ui, "Labels", tags, o)`. Typing goes to the entry; Enter or a comma makes it a tag (trimmed, not empty, not a duplicate with `o.unique`, at most `o.max_tags`); Backspace on an empty entry removes the last tag; a chip's x removes it; a paste with commas adds several. The field grows to as many rows as the chips need. Returns the tags as a new list (a borrowed list cannot be handed back); `o.changed` tells whether they changed.

### `daomaiui.inputs.text_area`

- `DinTextDoc.set_text(s: str)` — Replace the whole text (caret at the start, no undo history).
- `DinTextDoc.append_line(s: str)` — Add a line at the end (building a large document; no undo).
- `DinTextDoc.text() -> str` — Return the document as newline-separated text.
- `DinTextDoc.line_count() -> int` — Return the number of document lines.
- `DinTextDoc.line(i: int) -> str` — Read the text of line `i`.
- `DinTextDoc.begin_batch()` — Clear change and movement flags before handling a new input batch.
- `DinTextDoc.has_selection() -> bool` — Return whether the selection endpoints differ.
- `DinTextDoc.sel_l0() -> int` — Return the starting line of the ordered selection.
- `DinTextDoc.sel_c0() -> int` — Return the starting column of the ordered selection.
- `DinTextDoc.sel_l1() -> int` — Return the ending line of the ordered selection.
- `DinTextDoc.sel_c1() -> int` — Return the ending column of the ordered selection.
- `DinTextDoc.range_text(l0: int, c0: int, l1: int, c1: int) -> str` — Return text between the supplied line and column endpoints.
- `DinTextDoc.selected_text() -> str` — Return the selected text.
- `DinTextDoc.move_to(l: int, c: int, extend: bool)` — Caret to (l, c), clamped; `extend` keeps the anchor.
- `DinTextDoc.select_all()` — Select the entire document.
- `DinTextDoc.select_word(l: int, c: int)` — Double click: the word at (l, c) (words as for Ctrl+Left/Right).
- `DinTextDoc.select_line(l: int)` — Triple click: the whole line, with its line break.
- `DinTextDoc.insert_text(s: str, typing: bool)` — Insert `s` at the caret, replacing the selection; one undo step (consecutive typing merges into one). Tabs become four spaces, other control characters are dropped.
- `DinTextDoc.delete_selection() -> bool` — Delete the current selection and return whether anything was selected.
- `DinTextDoc.backspace(word: bool)` — Delete the selection or the preceding character or word.
- `DinTextDoc.delete_forward(word: bool)` — Delete the selection or the following character or word.
- `DinTextDoc.indent(back: bool)` — Tab / Shift+Tab: without a selection Tab inserts spaces to the next multiple of four; Shift+Tab, or Tab with a selection, (un)indents every line touched by four spaces. One undo step.
- `DinTextDoc.undo()` — Undo the latest edit group.
- `DinTextDoc.redo()` — Redo the most recent undone edit group.
- `DinTextDoc.can_undo() -> bool` — Return whether the undo history has an entry.
- `DinTextDoc.can_redo() -> bool` — Return whether the redo history has an entry.
- `din_wrap_starts(s: str, font: int, w: int) -> list[int]` — Start index of every row of line `s` wrapped to `w` pixels: after a run of spaces when the row has one (the spaces stay at the end of the row), else between code points. Always starts with 0.
- `din_text_area(ui: Ui, label: str, doc: DinTextDoc, o: DinAreaOpts, cls: str = "") -> bool` — A multi-line text editor over `doc` (see DinTextDoc for the storage and its costs). Returns True on the frames the text changed (also `o.changed`, `ui.last.changed`). Mouse: click places the caret, drag selects (the view scrolls while the pointer is held above or below it), double click selects a word, triple click a line, Shift+click extends. Keys: arrows (Ctrl: by word), Home/End (of the visual row; Ctrl: of the document), PageUp/PageDown, Shift extends; Backspace/Delete (Ctrl: a word), Enter, Ctrl+A/C/X/V, Ctrl+Z, Ctrl+Y / Ctrl+Shift+Z; Tab indents when `o.tab_indent`, else moves the focus; Escape leaves. The wheel scrolls; the bar at the right can be dragged. `o.wrap` wraps at the view width, else the view scrolls horizontally; the caret is kept visible after every key and click. `ui.last` is the whole area.

### `daomaiui.kit.badge`

- `dk_badge(ui: Ui, text: str, color: int, cls: str = "")` — Status badge 22 high: `color` at 0.14 behind semibold text in it. [ONO-0451] Sheet type `badge` (`color` replaces the text colour).

### `daomaiui.kit.button`

- `dk_button_at(ui: Ui, wid: int, x: int, y: int, w: int, h: int, text: str, kind: int, icon: int, cls: str = "") -> bool` — A kit button at a given pixel rectangle (for widgets made of buttons); `dk_button` places one in the layout. Hover and press fade in over `style.anim_fast_ms`; returns True on the frame it is clicked. [ONO-0451] Style sheet type `button`, class `cls` or the kind's name (`primary`, `danger`, `plain`, `ghost`, `on-accent`).
- `dk_button(ui: Ui, label: str, kind: int, cls: str = "") -> bool` — A push button of `kind` (DK_BTN_*), `style.control_h_pt` high, as wide as its text plus padding (or `ui.set_next_width`).
- `dk_button_icon(ui: Ui, label: str, kind: int, icon: int, cls: str = "") -> bool` — `dk_button` with a leading icon (DK_ICON_*); an empty visible label ("##id") gives an icon-only button of the same kind.
- `dk_icon_button(ui: Ui, label: str, icon: int, cls: str = "") -> bool` — Square icon button (`control_h_pt`): on hover a rounded background fades in and the icon turns accent. [ONO-0451] Sheet type `icon-button` (`color` is the icon's).

### `daomaiui.kit.card`

- `dk_card_begin(ui: Ui, label: str, w_pt: int, cls: str = "")` — A settings card `w_pt` wide (0: the width left): the small two-layer shadow, panel fill, 1 px line, radius 10, 16 px padding. Its content goes between this and `dk_card_end` (laid out vertically); the card is as high as that content measured last frame. [ONO-0451] When the sheet styles type `card` it is `dss_card_begin` (`:hover` while the pointer is over it; `card .title` and `card button` match inside).
- `dk_card_end(ui: Ui)` — Close the active card and its layout or style scope.

### `daomaiui.kit.check`

- `dk_mark(ui: Ui, x: int, y: int, s: int, state: int, color: int)` — The mark of a check box `s` pixels square at (x, y): state 1 a dash, 2 a check, 0 nothing (the kit's `paint_check` geometry).
- `dk_check_sheet(ui: Ui, wid: int, label: str, type_name: str, cls: str, value: int, next_value: int, radio: bool) -> int` — A check box / radio row whose style `type_name` the caller has just made current with `dss_widget` (it is styled): the row box round the indicator and the label, part `<type>::indicator` (`:checked`; a check box's `color` is its mark, a radio's the dot). A click gives `next_value`; returns the value after the click. Shared by `dk_check3` and the stock `checkbox` / `radio` of dui_sheet.
- `dk_check3(ui: Ui, label: str, value: int, cls: str = "") -> int` — Tri-state check box: 0 = none, 1 = some, 2 = all. A click on "none" or "some" gives "all", on "all" gives "none". Returns the new value. [ONO-0451] Sheet type `check3` (the row: label colour, font), part `check3::indicator` (the box; `:checked` for some and all, the mark tells them apart; its `color` is the mark's).

### `daomaiui.kit.chip`

- `dk_chip(ui: Ui, label: str, selected: bool, dot: int, cls: str = "") -> bool` — Tag chip 28 high: surface fill with a line border; accent border, tint and text on hover; solid accent when `selected`. `dot`: colour of a leading dot, or 0. Returns True on the frame it is clicked. [ONO-0451] Sheet type `chip` (`:checked` = selected).

### `daomaiui.kit.footer`

- `dk_footer_begin(ui: Ui, n_buttons: int, button_w_pt: int)` — A right-aligned row for `n_buttons` buttons `button_w_pt` wide (call `ui.set_next_width(button_w_pt)` before each); close with `dk_footer_end`.
- `dk_footer_end(ui: Ui)` — Close the footer row.

### `daomaiui.kit.icon`

- `dk_icon(ui: Ui, kind: int, cx: int, cy: int, size: int, color: int)` — A painted stand-in for an icon-font glyph centred on (cx, cy), `size` across, all 24.8; strokes of the icon font's weight.

### `daomaiui.kit.labels`

- `dk_label(ui: Ui, text: str, size_pt: int, bold: bool, color: int, cls: str = "")` — A line of text in the kit's face at `size_pt` (points-as-pixels). [ONO-0451] Sheet type `label`.
- `dk_caption(ui: Ui, text: str, cls: str = "")` — Section title: 15 px semibold in the label colour after a 3 px accent bar. [ONO-0451] Sheet type `caption` (its box replaces the bar: give it a `border-left`).
- `dk_row_title(ui: Ui, title: str, desc: str, cls: str = "")` — A settings row's text: semibold title over a muted description. [ONO-0451] Sheet type `row-title` (the title's colour and font, a box round both lines), part `row-title::desc` (the description's colour and font).

### `daomaiui.kit.menu`

- `dk_menu_title(ui: Ui, text: str, cls: str = "")` — A small muted caption at the top of a context menu. [ONO-0451] Sheet type `menu-title`.
- `dk_menu_row(ui: Ui, label: str, icon: int, hint: str, danger: bool, cls: str = "") -> bool` — A context-menu row 30 high: icon, label, optional right-hand hint ("Ctrl+C"). Hover: accent at 0.10 with radius 5 and accent text (danger rows stay red on a red tint). A click closes the open popup and returns True. Inside `ui.begin_disabled` it is faded and inert. [ONO-0451] Sheet type `menu-row` (class `danger` for a danger row when `cls` is empty; `color` is the label's and the icon's), part `menu-row::hint`.
- `dk_menu_separator(ui: Ui, cls: str = "")` — Hairline between groups of menu rows. [ONO-0451] Sheet type `menu-separator` (its box: `height`, `background`, `margin`).

### `daomaiui.kit.modal`

- `dk_begin_modal(ui: Ui, name: str, title: str, w_pt: int, cls: str = "") -> bool` — Dialog chrome over `ui.begin_modal`: three-layer shadow, 2 px border, radius 8, a 50 px header with the style's header gradient and rounded top corners, the title in white semibold and a close button (it closes the dialog). Returns True while the modal is open; then submit the body, optionally `dk_footer_begin` .. `dk_footer_end`, and `dk_end_modal`. [ONO-0451] Sheet type `modal` (a box over the dialog's panel), parts `modal::header` and `modal::close`.
- `dk_end_modal(ui: Ui)` — End the active modal scope.

### `daomaiui.kit.progress`

- `dk_bar_sheet(ui: Ui, cls: str, label: str, wid: int, chunk: str, x: int, y: int, w: int, h: int, permille: int, state: int)` — The box of the styled bar (current style) at the pixel rectangle and its chunk, part `chunk` (id `anim_id(wid, 11)`), over `permille` of the content box (the accent when the sheet does not style the chunk).
- `dk_progress(ui: Ui, label: str, permille: int, cls: str = "")` — Progress bar, `style.progress_h_pt` high, radius half its height; the filled part glides to a new value over `style.anim_slow_ms`. Width `style.slider_w_pt` unless `ui.set_next_width` / `_fill`. `label` is only its id. [ONO-0451] Sheet type `progress` (the track), part `progress::chunk` (the filled part).

### `daomaiui.kit.push_right`

- `dk_push_right(ui: Ui, w: int)` — In a row: move the cursor so that a widget `w` pixels wide placed next ends at the right edge of the room left.

### `daomaiui.kit.scroll_bars`

- `dk_scroll_bars(ui: Ui, n0: int, track: str, handle: str, cls: str, state: int)` — Paint the scroll bars the core recorded in `ui.bar_log` from entry `n0` on (while `ui.skin_bars` was set) and forget them: the track is the part `track` (e.g. `table::scroll-bar`, id `anim_id(bar, 1)`), the thumb the part `handle` (`table::scroll-bar::handle`, id `anim_id(bar, 2)`) laid along the track's content box; `:hover` / `:pressed` while the bar is, plus the bits of `state` (`:disabled`). What the sheet does not style is painted as `ui.scrollbar_paint` paints it (the same commands when it styles neither).

### `daomaiui.kit.search_field`

- `dk_search_field(ui: Ui, label: str, text: str, hint: str) -> str` — `dk_text_field` with a leading magnifier.

### `daomaiui.kit.segmented`

- `dk_segmented_width(ui: Ui, items: list[str]) -> int` — Width in pixels `dk_segmented` will take for `items` (for `dk_push_right`).
- `dk_cells_sheet(ui: Ui, wid: int, type_name: str, label: str, part: str, cls: str, current: int, items: list[str], font0: int, pad: int, gap: int, min_h: int) -> int` — The box of a styled widget `type_name` round a row of cells, each a part `part` (`:checked` for the current one) as wide as its text plus the part's padding (at least `pad`), `gap` apart; each cell is a Tab stop and a click selects it. Returns the selected index.
- `dk_segmented(ui: Ui, label: str, current: int, items: list[str], cls: str = "") -> int` — Segmented control: joined cells, only the outer corners rounded; the selected cell is solid accent (it slides to a newly chosen cell), a hovered one gets the ghost tint and accent text. Returns the selected index; `ui.last` is the whole control. [ONO-0451] Sheet type `segmented` (the frame round the cells), part `segmented::segment` (`:checked` = selected).

### `daomaiui.kit.sheet`

- `dk_sheet_vars(dark: bool) -> str` — The `:root` palette shared by the core group's sheets (dk_sheet, dcl_sheet, dui_sheet), light or dark.
- `dk_sheet(dark: bool = False) -> str` — A complete style sheet for the kit's widgets (types in docs/css_types_core.md), light or `dark`. Load it with `dss_load`; set `ui.style.disabled_alpha = 1000` too if the `:disabled` rules of other (unwired) widgets should not be faded twice.

### `daomaiui.kit.slider`

- `dk_slider_parts(ui: Ui, cls: str, label: str, wid: int, groove: str, fill: str, handle: str, x: int, y: int, w: int, h: int, kc: int, kd: int, state: int)` — Groove, fill and handle of a horizontal slider in the pixel box (x, y, w, h) whose knob centre is `kc` (24.8, absolute) and default diameter `kd` pixels: each is the part named (`slider::groove`, `slider::fill`, `slider::handle`, ids `anim_id(wid, 11..13)`) when the sheet styles it, else the kit's look. The groove is the part's `height` high (default `style.slider_track_pt`), centred; the fill runs from its start to the knob; the handle is `width` x `height` (default `kd`).
- `dk_step_slider(ui: Ui, label: str, idx: int, steps: int, cls: str = "") -> int` — Step slider: a 4 px track, accent up to the knob, a dot per step, a white knob with the knob shadow and an accent centre. Drag or click to pick a step (the knob glides to it), Left/Right with focus. Width `style.slider_w_pt` unless `ui.set_next_width`. Returns the step. [ONO-0451] Sheet type `step-slider`, parts `step-slider::groove`, `::fill`, `::handle` (see `dk_slider_parts`); the step dots stay.

### `daomaiui.kit.spinner`

- `dk_spinner(ui: Ui, label: str, size_pt: int, cls: str = "")` — A 270 degree arc turning at `style.spinner_deg_per_s`. It asks for frames only while it is submitted: a spinner that is not shown costs nothing. [ONO-0451] Sheet type `spinner` (`width`, the box; `color` is the arc's).

### `daomaiui.kit.stepper`

- `dk_stepper(ui: Ui, label: str, value: int, lo: int, hi: int, step: int, cls: str = "") -> int` — Numeric input: minus button, the value in a field, plus button. Click the buttons, use Up/Down (or the wheel) while it is hovered or focused. Returns the new value (clamped to lo..hi); `ui.last.changed` says whether it moved; `ui.last` is the whole control. [ONO-0451] Sheet type `stepper` is the value field; the two buttons are kit buttons (`button.plain`, or class `cls`).

### `daomaiui.kit.switch`

- `dk_switch(ui: Ui, label: str, on: bool, cls: str = "") -> bool` — An on/off switch (40 x 22): the knob slides and the track turns from `line2` to the accent over `style.anim_fast_ms`. The visible part of `label` is drawn to the right ("##id" for none). Pass the value, store the result; `ui.last.changed` on the frame it flips. [ONO-0451] Sheet type `switch` (the track, `:checked` while on, `color` / `font-size` of the label), part `switch::knob` (its `width` / `height`, default the track's content height).
- `dk_switch_small(ui: Ui, label: str, on: bool, cls: str = "") -> bool` — `dk_switch` at the small size (30 x 17). [ONO-0477] Under a sheet it is `switch.small` (the class `small` is added to `cls`), so the sheet can give it its own size.

### `daomaiui.kit.tabs`

- `dk_tabs(ui: Ui, label: str, current: int, items: list[str], cls: str = "") -> int` — Underline tabs: the selected one in semibold accent with a 2.5 px underline that slides to a newly chosen tab; hovered ones turn accent. Returns the selected index. [ONO-0451] Sheet type `tabs` (the strip), part `tabs::tab` (`:checked` = selected; give it a `border-bottom` for the underline).

### `daomaiui.kit.text_field`

- `dk_text_field(ui: Ui, label: str, text: str, hint: str) -> str` — Text field with a hint while empty; hover border, focus border and halo, accent caret (the kit look of `ui.text_edit`; all editing keys, selection, IME and clipboard as there). Pass the text, store the result.

### `daomaiui.kit.tile`

- `dk_tile(ui: Ui, label: str, w: int, h: int, state: int, number: str, name: str, selected: bool, cls: str = "") -> bool` — A device tile `w` x `h` pixels: shadow by state, the picture (a placeholder gradient here; a grey tile when offline), the number and name over it, a connection badge, the state ring outside the tile (green live, orange offline, amber while a task runs, purple while hovered, accent when `selected`, with a soft glow) and the moving highlight on the ring while hovered or running (it asks for frames only then). Returns True on the frame it is clicked; everything else (double click, right click, drag) is in `ui.last`.
- `dk_tile_image(ui: Ui, label: str, w: int, h: int, state: int, number: str, name: str, selected: bool, image: int, cls: str = "") -> bool` — [ONO-0407] `dk_tile` whose picture is image `image` of the application's `UiImages` (0: the placeholder gradient), stretched over the whole tile with its rounded corners, bilinear (supply frames at the tile's aspect, or crop with `ui.paint_image_ex`). A new version of the image repaints only the picture (dirty rectangles). [ONO-0451] Sheet type `tile` (`:hover`, `:checked` = selected; class `offline` / `running` from `state` when `cls` is empty): its box (shadow, the ring as a border or outline, a hover lift) replaces the tile's shadow, ring and sweep; the picture, texts and badge stay.

### `daomaiui.kit.toast`

- `dk_toast(ui: Ui, label: str, text: str, color: int, icon: int, cls: str = "") -> bool` — A toast card in the layout (44 high; width `ui.set_next_width` or 290 pt): radius 6, a 4 px bar in `color` on the left, a tinted icon disc, the toast shadow. Returns True on the frame it is clicked (to dismiss it). [ONO-0451] Sheet type `toast`.
- `dk_toast_overlay(ui: Ui, label: str, text: str, color: int, icon: int, shown_at_ms: int, duration_ms: int, cls: str = "") -> bool` — A toast above everything at the bottom centre of the surface, from `shown_at_ms` (the `ui.time_ms` when it was raised) for `duration_ms` (`style.toast_ms`, or `toast_error_ms` for errors). It slides up and fades in over `style.anim_ms` and out at the end, and asks for frames only while it moves plus one at its expiry. A click dismisses it. Returns True while it is shown: keep calling it until it returns False.

### `daomaiui.layout.scroll`

- `dui_scroll_max(content: int, view: int) -> int` — Largest valid offset: 0 when the content fits.
- `dui_scroll_clamp(offset: int, content: int, view: int) -> int` — `offset` limited to 0..dui_scroll_max(content, view).
- `dui_scroll_thumb_len(track: int, content: int, view: int, min_len: int) -> int` — Length of the thumb: the visible fraction of the track, at least `min_len`, at most the track.
- `dui_scroll_thumb_pos(track: int, thumb: int, max_offset: int, offset: int) -> int` — Distance of the thumb from the start of the track for `offset`.
- `dui_scroll_offset_from_thumb(track: int, thumb: int, max_offset: int, pos: int) -> int` — Inverse of `dui_scroll_thumb_pos`: the offset that puts the thumb `pos` pixels from the start of the track (clamped).

### `daomaiui.platform.win32`

- `GetModuleHandleW(name: int) -> int` — Return the handle for a loaded module.
- `lstrcpyW(dst: list[u16], src: list[u16]) -> int` — Copy a null-terminated UTF-16 string to the supplied destination.
- `lstrlenW(s: int) -> i32` — Return the length of a null-terminated UTF-16 string.
- `lstrcpynW(dst: list[u16], src: int, n: i32) -> int` — Copy a UTF-16 string into a destination with the given character limit.
- `RtlMoveMemory(dst: int, src: list[u16], n: int) -> None` — Copy bytes from a UTF-16 buffer into native memory.
- `memcpy(dst: list[i32], src: int, n: int) -> int` — Copy native memory into the supplied integer buffer.
- `QueryPerformanceCounter(out: list[int]) -> i32` — Read the high-resolution performance counter.
- `QueryPerformanceFrequency(out: list[int]) -> i32` — Read the frequency of the high-resolution performance counter.
- `GlobalAlloc(flags: u32, n: int) -> int` — Allocate a Windows global memory block.
- `GlobalFree(h: int) -> int` — Free a Windows global memory block.
- `GlobalLock(h: int) -> int` — Lock a global memory handle and obtain its address.
- `GlobalUnlock(h: int) -> i32` — Unlock a global memory handle.
- `GetCommandLineW() -> int` — Return the native UTF-16 command-line pointer.
- `GetEnvironmentVariableW(name: list[u16], buf: list[u16], size: u32) -> u32` — Read a named environment variable into a UTF-16 buffer.
- `GetFileAttributesW(name: list[u16]) -> u32` — Read the attributes of a file or directory.
- `CreateFileW(name: list[u16], access: u32, share: u32, sec: int, disp: u32, flags: u32, templ: int) -> int` — Open or create a file or device using a UTF-16 path.
- `WriteFile(h: int, buf: list[u8], n: u32, written: list[u32], ov: int) -> i32` — Write bytes to an open Windows handle.
- `CloseHandle(h: int) -> i32` — Close a Windows object handle.
- `GetCurrentProcess() -> int` — Return the current process pseudo-handle.
- `GetProcessTimes(h: int, created: list[int], exited: list[int], kernel: list[int], user: list[int]) -> i32` — Read process creation, exit, kernel and user times.
- `SetProcessDpiAwarenessContext(ctx: int) -> i32` — Set the process DPI awareness mode.
- `GetDpiForSystem() -> u32` — Return the system DPI.
- `GetDpiForWindow(hwnd: int) -> u32` — Return the DPI associated with the specified window.
- `AdjustWindowRectExForDpi(rc: list[i32], style: u32, menu: i32, ex: u32, dpi: u32) -> i32` — Calculate the outer window rectangle for a client rectangle at the given DPI.
- `RegisterClassExW(wndclass: list[int]) -> u16` — Register a native window class.
- `CreateWindowExW(ex: u32, cls: list[u16], title: list[u16], style: u32, x: i32, y: i32, w: i32, h: i32, parent: int, menu: int, inst: int, param: int) -> int` — Create a native window using the supplied styles and parent.
- `DefWindowProcW(hwnd: int, msg: u32, wparam: int, lparam: int) -> int` — Apply default Windows handling to a window message.
- `DestroyWindow(hwnd: int) -> i32` — Destroy a native window.
- `ShowWindow(hwnd: int, cmd: i32) -> i32` — Change the window show state.
- `SetWindowPos(hwnd: int, after: int, x: i32, y: i32, w: i32, h: i32, flags: u32) -> i32` — Reposition or resize a window and optionally change its stacking order.
- `SetWindowTextW(hwnd: int, text: list[u16]) -> i32` — Set a window title from UTF-16 text.
- `GetClientRect(hwnd: int, rc: list[i32]) -> i32` — Read the bounds of the window client area.
- `ScreenToClient(hwnd: int, pt: list[i32]) -> i32` — Convert screen coordinates to client coordinates.
- `ClientToScreen(hwnd: int, pt: list[i32]) -> i32` — Convert client coordinates to screen coordinates.
- `PeekMessageW(msg: list[int], hwnd: int, lo: u32, hi: u32, remove: u32) -> i32` — Inspect or remove a queued window message.
- `TranslateMessage(msg: list[int]) -> i32` — Translate a virtual-key message into a character message when applicable.
- `DispatchMessageW(msg: list[int]) -> int` — Dispatch a queued message to its window procedure.
- `PostMessageW(hwnd: int, msg: u32, wparam: int, lparam: int) -> i32` — Post a message to the window queue.
- `MsgWaitForMultipleObjectsEx(count: u32, handles: int, ms: u32, wake: u32, flags: u32) -> u32` — Wait for handles or queued input according to the supplied wake mask.
- `SetTimer(hwnd: int, id: int, ms: u32, proc: int) -> int` — Start a Windows timer.
- `KillTimer(hwnd: int, id: int) -> i32` — Stop a Windows timer.
- `GetKeyState(vk: i32) -> i16` — Read the state of a virtual key.
- `SetCapture(hwnd: int) -> int` — Capture pointer input for the window.
- `ReleaseCapture() -> i32` — Release pointer capture.
- `TrackMouseEvent(tme: list[int]) -> i32` — Request mouse tracking notifications.
- `LoadCursorW(inst: int, name: int) -> int` — Load a native cursor resource.
- `SetCursor(cursor: int) -> int` — Select a native cursor.
- `GetDC(hwnd: int) -> int` — Acquire a device context.
- `ReleaseDC(hwnd: int, dc: int) -> i32` — Release a device context acquired for the window.
- `BeginPaint(hwnd: int, ps: list[int]) -> int` — Begin a paint operation and obtain its device context.
- `EndPaint(hwnd: int, ps: list[int]) -> i32` — Finish a paint operation begun with `BeginPaint`.
- `OpenClipboard(hwnd: int) -> i32` — Open the Windows clipboard.
- `CloseClipboard() -> i32` — Close the Windows clipboard.
- `EmptyClipboard() -> i32` — Remove data from the open clipboard.
- `IsClipboardFormatAvailable(fmt: u32) -> i32` — Check whether clipboard data exists in the requested format.
- `GetClipboardData(fmt: u32) -> int` — Read the handle for clipboard data in the requested format.
- `SetClipboardData(fmt: u32, h: int) -> int` — Transfer a data handle to the clipboard.
- `SetDIBitsToDevice(dc: int, xd: i32, yd: i32, w: u32, h: u32, xs: i32, ys: i32, start: u32, lines: u32, bits: list[u32], bmi: list[i32], use: u32) -> i32` — Copy bitmap scanlines to a device context.
- `StretchDIBits(dc: int, xd: i32, yd: i32, wd: i32, hd: i32, xs: i32, ys: i32, ws: i32, hs: i32, bits: list[int], bmi: list[i32], use: u32, rop: u32) -> i32` — Scale and copy bitmap pixels between source and destination rectangles.
- `SetStretchBltMode(dc: int, mode: i32) -> i32` — Select the bitmap stretch mode for a device context.
- `CreateCompatibleDC(dc: int) -> int` — Create a compatible memory device context.
- `CreateCompatibleBitmap(dc: int, w: i32, h: i32) -> int` — Create a bitmap compatible with the device context.
- `SelectObject(dc: int, obj: int) -> int` — Select a GDI object into a device context and return the previous object.
- `DeleteObject(obj: int) -> i32` — Release a GDI object.
- `DeleteDC(dc: int) -> i32` — Delete a memory device context.
- `BitBlt(dst: int, x: i32, y: i32, w: i32, h: i32, src: int, sx: i32, sy: i32, rop: u32) -> i32` — Copy a rectangular region between device contexts.
- `GetDIBits(dc: int, bmp: int, start: u32, lines: u32, bits: list[u32], bmi: list[i32], use: u32) -> i32` — Read bitmap scanlines into the supplied buffer.
- `CreateSolidBrush(color: u32) -> int` — Create a solid-color GDI brush.
- `GdiFlush() -> i32` — Flush queued GDI operations on the calling thread.
- `ImmGetContext(hwnd: int) -> int` — Acquire a window input method context.
- `ImmReleaseContext(hwnd: int, himc: int) -> i32` — Release an input method context acquired for the window.
- `ImmSetCompositionWindow(himc: int, form: list[i32]) -> i32` — Set the IME composition window position or bounds.
- `ImmSetCandidateWindow(himc: int, form: list[i32]) -> i32` — Set the IME candidate window position or bounds.
- `dui_win32_lo16(v: int) -> int` — Low word of a message parameter, sign-extended (GET_X_LPARAM).
- `dui_win32_hi16(v: int) -> int` — High word of the low 32 bits, sign-extended (GET_Y_LPARAM, GET_WHEEL_DELTA_WPARAM).
- `dui_win32_pack_xy(x: int, y: int) -> int` — MAKELPARAM(x, y) for client coordinates.
- `dui_win32_key(vk: int) -> int` — Virtual-key code -> `DUI_KEY_*` (letters and digits: their upper-case ASCII code, which is also their virtual-key code). 0 = not a key the contract names.
- `dui_win32_scale(dpi: int) -> int` — DPI -> `UiInput.scale_permille` (96 dpi = 1000).
- `dui_win32_wheel_px(delta: int, scale_permille: int) -> int` — Wheel delta (120 per notch, positive = away from the user) -> pixels in the contract's direction (positive scrolls the content up, that is, moves further down a list).
- `dui_win32_cursor_res(kind: int) -> int` — The stock Windows cursor (an `IDC_*` resource id for `LoadCursorW`) shown for a `DUI_CURSOR_*` kind; 0 = no cursor (the pointer is hidden). Pure. Windows has no stock open / closed hand: GRAB is the pointing hand, GRABBING the four-arrow "move" cursor; COPY has no stock shape and is the arrow. An unknown kind is the arrow.
- `dui_win32_mouse_mods(wp: int, mods: int) -> int` — Modifier bits for a mouse message: `mods` (the keyboard state when the message was received) plus Shift and Ctrl when the message itself reports them (MK_SHIFT / MK_CONTROL in wParam: their state when the mouse event happened). For real input the two agree; a posted message (`UiWindow.post_mouse`) can carry them without touching the keyboard. Pure.
- `dui_win32_translate(inp: UiInput, st: DuiWin32State, msg: int, wp: int, lp: int, mods: int) -> int` — Translate one recorded window message into `inp`. Pure: no system call. `mods` are the `DUI_MOD_*` bits that were held when the message arrived; `st.hi_sur` carries a UTF-16 high surrogate from one `WM_CHAR` to the next. Returns the number of contract events it produced. Mouse positions come from the message itself, so a button message always acts where it happened even if no move preceded it; so do Shift and Ctrl for a mouse message (`dui_win32_mouse_mods`). A wheel message must already carry client coordinates (the window procedure converts them). Characters: control codes are dropped, and so is anything typed with Ctrl held without Alt (`WM_CHAR` control chords; Ctrl+Alt is AltGr and does produce text).
- `dui_win32_wide_buffer(n: int) -> list[u16]` — `n` zeroed UTF-16 units, for out-parameters.
- `dui_win32_ticks() -> int` — `QueryPerformanceCounter` ticks.
- `dui_win32_ticks_per_second() -> int` — Return performance-counter ticks per second, with a minimum of one.
- `dui_win32_command_line() -> str` — The process command line as one string (`sys.argv` is not usable in native builds yet).
- `dui_win32_getenv(name: str) -> str` — An environment variable, or "" when it is not set.
- `dui_win32_file_exists(path: str) -> bool` — True when `path` names an existing file (not a directory).
- `dui_win32_write_file(path: str, data: list[u8]) -> bool` — Create or replace `path` with `data`.
- `dui_win32_save_ppm(path: str, pix: list[int], w: int, h: int) -> bool` — Write `w` x `h` pixels (0xAARRGGBB, row-major) as a binary PPM (P6).
- `dui_win32_load_font(path: str) -> int` — Register the TrueType file at `path` with the font registry and return its font id, or 0 when the file is missing or unusable. (The registry's own `dui_fonts_load_file` needs `fs.exists`, which native builds do not have yet; this checks with `GetFileAttributesW`.)
- `dui_win32_cpu_ms() -> int` — CPU time (kernel + user) this process has used, in milliseconds.
- `dui_win32_wndproc(hwnd: int, msg: u32, wparam: int, lparam: int) -> int` — The window procedure. Runs on the program's thread, inside `DispatchMessageW`, `PeekMessageW` or another user32 call.
- `dui_win32_timerproc(hwnd: int, msg: u32, timer_id: int, time: u32) -> None` — One-shot timer of UiWindow.post_after: posts the stored message.
- `UiWindow.set_no_activate(on: bool)` — Before `open`: show the window without activating it (it does not take the keyboard focus from the window the user is in).
- `UiWindow.open(title: str, width_pt: int, height_pt: int) -> bool` — Create and show the window with a client area of `width_pt` x `height_pt` points at the monitor's scale. Returns False when the window could not be created or one is already open.
- `UiWindow.close()` — Destroy the window. Safe to call twice.
- `UiWindow.hwnd() -> int` — The native window handle (for tests and platform-specific code).
- `UiWindow.set_title(title: str)` — Set the UTF-16 title of the active native window.
- `UiWindow.set_client_size(w_px: int, h_px: int)` — Resize the window so that its client area is `w_px` x `h_px` physical pixels.
- `UiWindow.poll(inp: UiInput, wait_ms: int) -> bool` — Collect input into `inp` and return when a frame should run. `wait_ms` is the core's `UiOutput.repaint_after_ms`: 0 returns at once with whatever is pending; n > 0 waits until input arrives or n ms have passed; a negative value (`DUI_REPAINT_NEVER`) waits until input arrives. Messages that produce no contract event (a timer, a move over the title bar) do not end the wait. The wait is a blocking system call, not a loop that spins. Returns False once the window has been asked to close (or was destroyed); the caller then leaves its loop and calls `close`.
- `UiWindow.post(msg: int, wp: int, lp: int) -> bool` — Post a message to this window's own queue. It then travels the path a real message takes (`PeekMessageW` -> `TranslateMessage` -> `DispatchMessageW` -> the window procedure -> `poll`). For tests.
- `UiWindow.post_mouse(msg: int, x: int, y: int, mk: int) -> bool` — Post a mouse move or button message for client position (x, y). `mk` are the MK_* flags a real message would carry (1 = left button down, 2 = right, 16 = middle; 4 = Shift held, 8 = Ctrl held, which reach the core as modifiers). The message is marked with `DUI_W32_SYNTHETIC`.
- `UiWindow.post_wheel(x: int, y: int, delta: int) -> bool` — Post a vertical wheel message for client position (x, y); a real one carries screen coordinates, so they are converted here. Marked with `DUI_W32_SYNTHETIC`.
- `UiWindow.set_synthetic_only(on: bool)` — Test isolation: when on, the window procedure drops every mouse message that does not carry `DUI_W32_SYNTHETIC` in wParam, that is, everything the real pointer produces. Messages posted with `post_mouse` / `post_wheel` still take the whole normal path.
- `UiWindow.post_after(ms: int, msg: int, wp: int, lp: int)` — Post a message to this window's queue ms milliseconds from now (a one-shot system timer; one pending message at a time). Lets a single-threaded test wake a poll that is blocked. For tests.
- `UiWindow.set_track_leave(on: bool)` — Whether mouse moves arm TrackMouseEvent (default True). A test that posts synthetic mouse messages turns it off: Windows answers an armed tracker at once with WM_MOUSELEAVE when the real pointer is elsewhere, which would end every synthetic hover.
- `UiWindow.time_us() -> int` — Microseconds since `open`, monotonic (`QueryPerformanceCounter`).
- `UiWindow.time_ms() -> int` — Milliseconds since `open`, monotonic.
- `UiWindow.scale_permille() -> int` — DPI scale of the window's monitor (1000 = 96 dpi).
- `UiWindow.client_w() -> int` — Return client width in pixels.
- `UiWindow.client_h() -> int` — Return client height in pixels.
- `UiWindow.focused() -> bool` — Return whether the active native window has focus.
- `UiWindow.paint_count() -> int` — `WM_PAINT` messages handled so far.
- `UiWindow.clipboard_set(s: str)` — Put `s` on the clipboard as Unicode text.
- `UiWindow.clipboard_get() -> str` — The clipboard's text, or "" when it holds none.
- `UiWindow.ime_set(enabled: bool, x: int, y: int, w: int, h: int)` — Record the caret rectangle (client pixels) and move the input method's composition and candidate windows to it. `enabled` False only forgets the rectangle: the input method is left attached.
- `UiWindow.set_cursor(kind: int)` — Pointer shape over the client area (`DUI_CURSOR_*`).
- `UiWindow.stock_cursor(kind: int) -> int` — The system's cursor handle for a `DUI_CURSOR_*` kind (see `dui_win32_cursor_res`); 0 for `DUI_CURSOR_NONE`. Stock cursors are shared by the system and never freed.
- `UiWindow.cursor_handle() -> int` — The cursor handle the window shows over its client area now.
- `UiWindow.apply(out: UiOutput)` — Carry out the core's requests for this frame: cursor shape, clipboard copy, clipboard paste (delivered as text by the next `poll`), IME caret rectangle.
- `UiWindow.set_present_mode(mode: int)` — `DUI_W32_PRESENT_AUTO` (default), `_CONVERT` or `_DIRECT`. DIRECT is still subject to the probe.
- `UiWindow.set_skip_same(on: bool)` — Whether `render_and_present` skips a frame whose draw list is identical to the one on screen (default True). Off: every frame is rasterized and presented whole (for measuring full frames).
- `UiWindow.set_dirty_rects(on: bool)` — [ONO-0407] Repaint and present only the damaged rectangles of a frame (default True); off: every changed frame is repainted whole.
- `UiWindow.set_dirty_check(on: bool)` — [ONO-0407] Debug: render every frame whole as well and compare it with the partial repaint, pixel by pixel (`dirty_mismatch_px`, `dirty_bad_frames`, `dirty_checked`). Costs a full raster per frame.
- `UiWindow.dirty_mismatch_px() -> int` — Return the number of differing pixels found by repaint verification.
- `UiWindow.dirty_bad_frames() -> int` — Return the number of checked frames with repaint differences.
- `UiWindow.dirty_checked() -> int` — Return the number of frames checked by repaint verification.
- `UiWindow.rects_ok(direct: bool) -> bool` — Whether sub-rectangle presents are proven for the path.
- `UiWindow.direct_ok(w: int) -> bool` — Whether the DIRECT path is proven for frames `w` pixels wide.
- `UiWindow.present(fb: UiFramebuffer)` — Show `fb` in the client area, top-left aligned, unscaled.
- `UiWindow.present_rects(fb: UiFramebuffer, rects: list[int])` — [ONO-0407] Show only the rectangles (x, y, w, h each) of `fb`; the rest of the client area keeps what is on screen. Falls back to `present` when a sub-rectangle present is not proven for the path, or when the path changed since the last frame.
- `UiWindow.render_and_present(fb: UiFramebuffer, draw: UiDrawList) -> bool` — Size `fb` to the client area, rasterize `draw` into it and show it. With `skip_same` on, a draw list identical to the one already on screen costs one comparison and nothing else. Returns True when pixels were presented. IMAGE commands need `render_images_and_present`.
- `UiWindow.render_images_and_present(fb: UiFramebuffer, draw: UiDrawList, images: UiImages) -> bool` — [ONO-0407] `render_and_present` with the application's images. The image versions are stamped into `draw`; then only the damaged rectangles are rasterized and presented (dirty rectangles, on by default); a frame with no damage is skipped (`skipped`). `fb` must keep the last presented frame between calls: after drawing anything else into it, call `invalidate`.
- `UiWindow.invalidate()` — Forget the frame on screen, so the next `render_and_present` repaints everything even if the draw list did not change.
- `UiWindow.capture() -> list[int]` — Read the client area back from the window (`BitBlt` into a memory bitmap, then `GetDIBits`): `client_w * client_h` pixels, 0xFFRRGGBB, row-major. Empty when it could not be read.

### `daomaiui.render.animation`

- `dui_clamp(v: int, lo: int, hi: int) -> int` — Clamp an integer to the supplied minimum and maximum.
- `dui_ease(kind: int, t: int) -> int` — Eased progress, permille, for linear progress `t` (permille; clamped to 0 .. 1000). Every curve maps 0 to 0 and 1000 to 1000 and never goes backwards. An unknown `kind` is linear.
- `dui_lerp(a: int, b: int, t: int) -> int` — The value `t` permille of the way from `a` to `b`, rounded to the nearest int. `t` = 0 gives exactly `a`, 1000 exactly `b`.
- `dui_progress(elapsed_ms: int, duration_ms: int) -> int` — Linear progress, permille, of something that takes `duration_ms` and began `elapsed_ms` ago (clamped; a duration <= 0 is finished at once).
- `dui_lerp_color(c0: int, c1: int, t: int) -> int` — Blend two 0xAARRGGBB colors, channel by channel (straight alpha).
- `dui_color_alpha(c: int, alpha_permille: int) -> int` — `c` with its alpha multiplied by `alpha_permille` / 1000.

### `daomaiui.render.damage`

- `DuiDrawSeq.clear()` — Reset the recorded drawing sequence.
- `dui_seq_build(s: DuiDrawSeq, draw: UiDrawList, sw: int, sh: int)` — Flatten `draw` (for a sw x sh surface) into `s`.
- `dui_seq_equal(a: DuiDrawSeq, i: int, b: DuiDrawSeq, j: int) -> bool` — Command i of `a` and command j of `b` paint the same pixels.
- `DuiRects.clear()` — Remove all tracked rectangles.
- `DuiRects.count() -> int` — Return the number of tracked rectangles.
- `DuiRects.set_limit(n: int)` — Set the rectangle limit used when merging damage.
- `DuiRects.as_list() -> list[int]` — The rectangles as x, y, w, h each.
- `DuiRects.area() -> int` — Return the sum of tracked rectangle areas.
- `DuiRects.add(x0: int, y0: int, x1: int, y1: int)` — Add a nonempty damage rectangle to the tracked region.
- `DuiRects.reduce(limit: int)` — Merge until at most `limit` rectangles remain and no two overlap or touch with a union that costs (almost) nothing: always the pair whose union adds the fewest pixels.
- `dui_damage(prev: DuiDrawSeq, cur: DuiDrawSeq, out: DuiRects)` — Add to `out` the bounds of every command of `prev` and `cur` that the in-order alignment of the two sequences leaves unmatched.
- `UiRepaint.set_enabled(on: bool)` — Enable or disable dirty-region repaint handling.
- `UiRepaint.set_check(on: bool)` — Enable or disable comparison against a full repaint.
- `UiRepaint.invalidate()` — Forget the frame on screen: the next changed frame is repainted whole (after drawing something else into the framebuffer, or when the surface lost its contents).
- `UiRepaint.rect_count() -> int` — Return the number of dirty rectangles for the current repaint.
- `UiRepaint.prepare(draw: UiDrawList, images: UiImages, w: int, h: int) -> bool` — Stamp the image versions into `draw` and work out what the next frame must repaint on a w x h surface. False: nothing changed (the frame can be skipped entirely).
- `UiRepaint.render(fb: UiFramebuffer, draw: UiDrawList, images: UiImages, w: int, h: int)` — Rasterize what `prepare` decided into `fb`, which must hold the previous frame (it is resized, and repainted whole, when its size is not w x h). The frame then counts as the one on screen.
- `UiRepaint.commit(w: int, h: int)` — The sequence built by `prepare` is now the one on screen (`render` calls this; a caller that rasterizes by itself calls it too).

### `daomaiui.render.effects`

- `dfx_sin(turn: int) -> int` — Sine of an angle given in 1/65536 of a turn; 16.16.
- `dfx_cos(turn: int) -> int` — Cosine of an angle given in 1/65536 of a turn; 16.16.
- `dfx_deg_to_turn(deg: int) -> int` — 24.8 degrees -> 1/65536 of a turn (rounded).
- `dfx_ease_kind(family: int, mode: int) -> int` — The curve kind of a family (DFX_FAM_*) and mode (DFX_MODE_*).
- `dfx_bezier(x1: int, y1: int, x2: int, y2: int) -> int` — A curve kind for CSS `cubic-bezier(x1, y1, x2, y2)`; the arguments are in 1/1000 (x clamped to 0 .. 1000, y to -4000 .. 8000).
- `dfx_steps(n: int, jump_start: bool) -> int` — A curve kind for CSS `steps(n, end)` (or `start` with `jump_start`): n equal steps; `end` holds the old value during the first step, `start` jumps at once.
- `dfx_ease_css(which: int) -> int` — The CSS keywords as curve kinds: 0 `ease`, 1 `ease-in`, 2 `ease-out`, 3 `ease-in-out` (the cubic-beziers CSS defines for them).
- `dfx_ease(kind: int, t: int) -> int` — The eased value (16.16; back and elastic leave 0 .. DFX_ONE on the way) of the curve `kind` at progress t (16.16, clamped to 0 .. DFX_ONE). `kind`: a DFX_* curve constant, or what `dfx_bezier` / `dfx_steps` return. Exactly 0 at 0 and DFX_ONE at DFX_ONE for every curve.
- `dfx_lerp(a: int, b: int, e: int) -> int` — a + (b - a) * e, e in 16.16 (it may lie outside 0 .. DFX_ONE: the result then overshoots), rounded.
- `dfx_lerp_color(c0: int, c1: int, e: int) -> int` — Mix two 0xAARRGGBB colours at e (16.16, clamped), interpolating premultiplied channels, so a fade to or from transparent does not pass through grey.
- `dfx_progress(elapsed_ms: int, dur_ms: int) -> int` — Linear progress 0 .. DFX_ONE of `elapsed_ms` in `dur_ms`.
- `dfx_anim_progress(elapsed_ms: int, dur_ms: int, delay_ms: int, iterations: int, direction: int, fill: int) -> int` — Where a keyframe animation is `elapsed_ms` after it was started: progress through its keyframes, 0 .. DFX_ONE, or -1 when it has no effect then (before its delay without a backwards fill, after its end without a forwards fill). `iterations` is the count x 1000 (1500 = one and a half) or DFX_INFINITE; `direction` DFX_DIR_*, `fill` DFX_FILL_*, as CSS defines them.
- `dfx_anim_running(elapsed_ms: int, dur_ms: int, delay_ms: int, iterations: int) -> bool` — True while the animation still changes (it needs frames).
- `dfx_keyframes(offs: list[int], vals: list[int], easing: int, p: int) -> int` — Value at progress p (16.16) of the keyframes (offs[i], vals[i]), offsets ascending in 16.16; `easing` shapes every interval, as CSS `animation-timing-function` does. Before the first / after the last keyframe: that keyframe's value.
- `dfx_keyframes_color(offs: list[int], vals: list[int], easing: int, p: int) -> int` — `dfx_keyframes` for colours.
- `DfxState.reset()` — Clear animation rows, timelines and effect state.
- `DfxState.sweep()` — Forget the rows that were not used in the frame that just ended.
- `DfxState.tick(frame: int)` — Update the frame number and sweep stale animation rows when needed.
- `DfxState.find(rid: int) -> int` — Row of `rid` (marked as used this frame) or -1.
- `DfxState.add(rid: int, a: int, b: int, c: int, t0: int, dur: int, ease: int) -> int` — Append an animation row and return its storage index.
- `DfxState.trans(now: int, rid: int, target: int, dur: int, ease: int, delay: int, color: bool, first: int, use_first: bool) -> int` — One transition row: a = from, b = to, c = delay, dur 0 = at rest.
- `DfxState.spring(now: int, rid: int, target: int, stiffness: int, damping: int) -> int` — One spring row: a = position, b = velocity, c = target, t0 = time integrated up to, dur = 1 while moving.
- `DfxState.clock(now: int, rid: int, restart: bool, armed: bool) -> int` — Milliseconds since the row was (re)started; -1 while it never was (`armed` = False creates it idle).
- `DfxState.set_ab(i: int, a: int, b: int)` — Replace the first two stored values of an animation row.
- `DfxState.row_b(rid: int) -> int` — Read the row’s first stored value by ID or return zero.
- `DfxState.row_c(rid: int) -> int` — Read the row’s second stored value by ID or return zero.
- `DfxState.tl_begin()` — Start building a timeline and reset its cursor.
- `DfxState.tl_group(mode: int)` — Begin a timeline group using the requested sequence or parallel mode.
- `DfxState.tl_group_end()` — Finish the active timeline group and restore its parent.
- `DfxState.tl_add(track: int, frm: int, to: int, dur: int, ease: int)` — Add an eased segment to a track with the supplied endpoints and duration.
- `DfxState.tl_wait(ms: int)` — Add a wait to the current timeline group.
- `DfxState.tl_end() -> int` — Close open groups and return the new timeline handle.
- `DfxState.tl_value(tl: int, track: int, t: int, default: int, color: bool) -> int` — Evaluate a timeline track at the supplied time, using a fallback for missing values.
- `DfxState.tl_total(tl: int) -> int` — Return the total duration of the timeline, or zero for an invalid handle.
- `DfxState.build(ox: int, oy: int, tx: int, ty: int, sx: int, sy: int, rot: int, skx: int, sky: int)` — M = translate(o + t) . rotate . skew . scale . translate(-o).
- `DfxState.set_matrix(a: int, b: int, c: int, d: int, e: int, f: int)` — Replace the six coefficients of the active affine transform.
- `DfxState.fx_push(v: int)` — Push an integer onto the effect stack.
- `DfxState.fx_pop() -> int` — Pop an integer from the effect stack, returning zero when empty.
- `dfx_reset()` — Forget every transition, spring, clock and timeline (a test that drives several `Ui` objects calls this between them).
- `dfx_transition(ui: Ui, tid: int, target: int, dur_ms: int, easing: int, delay_ms: int) -> int` — The value of the transition `tid` this frame: it follows `target`, taking `dur_ms` (after `delay_ms`) along the curve `easing` whenever the target changes. A change while it is still moving starts the new transition from the value it has reached, not from the old target. The first time an id is seen it is at its target. Asks for frames only while moving.
- `dfx_transition_color(ui: Ui, tid: int, target: int, dur_ms: int, easing: int, delay_ms: int) -> int` — `dfx_transition` for a 0xAARRGGBB colour.
- `dfx_transition_from(ui: Ui, tid: int, first: int, target: int, dur_ms: int, easing: int, delay_ms: int) -> int` — `dfx_transition` that starts at `first` the first time the id is seen (something that animates in when it appears).
- `dfx_moving() -> bool` — True when the value returned by the last `dfx_transition*` / `dfx_spring` call had not arrived yet.
- `dfx_spring(ui: Ui, sid: int, target: int, stiffness: int, damping: int) -> int` — A damped spring pulling the value `sid` towards `target`; both in 16.16 of whatever unit the caller uses (DFX_ONE = 1.0: a progress, or pixels x 65536). `stiffness` is the spring constant per unit mass (1/s^2: 120 soft, 170 lively, 400 stiff) and `damping` the friction (1/s: 26 with 170 settles without ringing, 12 overshoots and rings). Integrated in fixed 4 ms steps (semi-implicit Euler), so the motion does not depend on the frame rate; it snaps to the target and stops asking for frames once it is within 1/1000 and nearly still.
- `dfx_clock(ui: Ui, cid: int, restart: bool) -> int` — Milliseconds since the clock `cid` was first asked for, or since the last call with `restart`. Asks for no frame by itself.
- `dfx_since(ui: Ui, cid: int, trigger: bool) -> int` — Milliseconds since `trigger` was last True for this id, or -1 if it never was (one-shot effects: shake, bounce, ripple).
- `dfx_animate(ui: Ui, cid: int, dur_ms: int, delay_ms: int, iterations: int, direction: int, fill: int) -> int` — Run a keyframe-style animation on the clock `cid` (started when the id is first seen): returns `dfx_anim_progress` for this frame and asks for frames while it runs (always, for DFX_INFINITE).
- `dfx_tl_begin()` — Start building a timeline. At the top level steps run one after another (a sequence).
- `dfx_tl_sequence()` — Open a group whose steps run one after another.
- `dfx_tl_parallel()` — Open a group whose steps all start together; the group lasts as long as its longest step.
- `dfx_tl_group_end()` — Close the group opened last.
- `dfx_tl_tween(track: int, frm: int, to: int, dur_ms: int, easing: int)` — A step: the value of `track` (any small number the caller chooses) goes from `frm` to `to` in `dur_ms` along `easing`.
- `dfx_tl_wait(ms: int)` — A step that only takes time.
- `dfx_tl_end() -> int` — Finish the timeline and return its handle (kept until `dfx_reset`).
- `dfx_tl_duration(tl: int) -> int` — Total length of the timeline, ms.
- `dfx_tl_value(tl: int, track: int, t_ms: int, default: int) -> int` — Value of `track` at time `t_ms`: inside a step the eased value, between steps the end value of the step before, before the first step its start value; `default` when the track has no step.
- `dfx_tl_color(tl: int, track: int, t_ms: int, default: int) -> int` — `dfx_tl_value` for a track of colours.
- `dfx_tl_play(ui: Ui, tl: int, cid: int, loop: bool) -> int` — The time (ms) a timeline instance `cid` has reached; it starts when the id is first seen. With `loop` it wraps around for ever, otherwise it stops at the end. Asks for frames while it runs.
- `dfx_tl_restart(ui: Ui, cid: int)` — Start the timeline instance `cid` again from 0.
- `dfx_matrix(ox: int, oy: int, tx: int, ty: int, sx: int, sy: int, rot: int, skx: int, sky: int)` — Build (without applying) the matrix of `dfx_transform_begin`; read it with `dfx_map_x` / `dfx_map_y` / `dfx_unmap_x` / `dfx_unmap_y`.
- `dfx_map_x(x: int, y: int) -> int` — x of the point (x, y) (24.8) under the matrix built last.
- `dfx_map_y(x: int, y: int) -> int` — y of the point (x, y) (24.8) under the matrix built last.
- `dfx_unmap_x(x: int, y: int) -> int` — x of the point that the matrix built last maps to (x, y).
- `dfx_unmap_y(x: int, y: int) -> int` — y of the point that the matrix built last maps to (x, y).
- `dfx_transform_begin(ui: Ui, ox: int, oy: int, tx: int, ty: int, sx: int, sy: int, rot: int, skx: int, sky: int)` — Transform everything painted and registered until `dfx_transform_end`: scale by (sx, sy) (16.16), skew by (skx, sky), rotate by `rot` (24.8 degrees, clockwise) - all about the origin (ox, oy) - then move by (tx, ty); origin and translation in 24.8 pixels of the current space. The identity costs nothing: no command is emitted and nothing is pushed.
- `dfx_matrix_begin(ui: Ui, a: int, b: int, c: int, d: int, e: int, f: int)` — `dfx_transform_begin` with a matrix given directly: x' = (a x + c y) / 65536 + e, y' = (b x + d y) / 65536 + f (e, f 24.8). It must be invertible.
- `dfx_transform_end(ui: Ui)` — End the transform begun last.
- `dfx_translate_begin(ui: Ui, tx: int, ty: int)` — Move by (tx, ty), 24.8 pixels. End with `dfx_transform_end`.
- `dfx_scale_begin(ui: Ui, ox: int, oy: int, s: int)` — Scale by `s` (16.16) about (ox, oy). End with `dfx_transform_end`.
- `dfx_rotate_begin(ui: Ui, ox: int, oy: int, deg: int)` — Rotate by `deg` (24.8 degrees, clockwise) about (ox, oy). End with `dfx_transform_end`.
- `dfx_to_device_x(ui: Ui, x: int, y: int) -> int` — Device x (24.8) of the point (x, y) of the current transformed space (where on the screen a transformed widget really is).
- `dfx_to_device_y(ui: Ui, x: int, y: int) -> int` — Device y (24.8) of the point (x, y) of the current transformed space.
- `dfx_pointer_over(ui: Ui, x: int, y: int, w: int, h: int) -> bool` — The pointer is inside the pixel rectangle (and the clip), whatever widget is under it: the hover test of a container.
- `dfx_opacity_begin(ui: Ui)` — Start an opacity group: whatever is painted until `dfx_opacity_end` (shapes, text, images, by any widget) comes out faded. Each command is faded on its own, so overlapping translucent parts show through each other (not a flattened group as CSS `opacity` gives).
- `dfx_opacity_end(ui: Ui, alpha: int)` — End the group, fading it to `alpha` (16.16; DFX_ONE = unchanged).
- `dfx_tint_range(draw: UiDrawList, start: int, end: int, tint: int, amount: int)` — Move the colour of every command in the offsets start .. end of `draw.cmds` (and the stops of their gradients) towards the RGB of `tint` by `amount` (16.16); alphas are kept.
- `dfx_colorize_begin(ui: Ui)` — Start a colourise group (see `dfx_colorize_end`).
- `dfx_colorize_end(ui: Ui, tint: int, amount: int)` — End the group: everything painted inside is moved towards the colour `tint` by `amount` (16.16; DFX_ONE = flat `tint`, shapes keep their alpha). Pictures are tinted through their tint colour.
- `dfx_drop_shadow(ui: Ui, x: int, y: int, w: int, h: int, r: int, dx: int, dy: int, blur: int, color: int)` — A soft shadow of the rounded box (x, y, w, h, r), 24.8, moved by (dx, dy) and blurred by `blur`: paint it before the item. The shadow is that of the item's box, not of the pixels it paints.
- `dfx_glow(ui: Ui, x: int, y: int, w: int, h: int, r: int, size: int, color: int)` — A glow of `size` (24.8) around the rounded box: two unshifted shadow layers, a wide soft one and a tight bright one.
- `dfx_press_begin(ui: Ui, wid: int, x: int, y: int, w: int, h: int, scale: int)` — Press-scale: the item in the pixel rectangle shrinks to `scale` (16.16, e.g. 62259 = 95 %) about its centre while widget `wid` is held down, and springs back when released. Call it BEFORE `ui.interact`, end with `dfx_press_end`.
- `dfx_press_end(ui: Ui)` — End `dfx_press_begin`.
- `dfx_lift_begin(ui: Ui, lid: int, raised: bool, lift: int) -> int` — Hover-lift: while `raised` the content moves up by `lift` (24.8 pixels), eased over 160 ms both ways. Returns the progress (16.16) so the caller can grow a shadow with it. End with `dfx_lift_end`.
- `dfx_lift_end(ui: Ui)` — End `dfx_lift_begin`.
- `dfx_pulse_begin(ui: Ui, cx: int, cy: int, period_ms: int, amount: int)` — Pulse: scale between 1 and 1 + `amount` (16.16) about (cx, cy) (24.8) along a sine, once per `period_ms`, for as long as it is called (it always asks for the next frame). End with `dfx_pulse_end`.
- `dfx_pulse_end(ui: Ui)` — End `dfx_pulse_begin`.
- `dfx_shake_offset(ui: Ui, sid: int, trigger: bool, amp: int, dur_ms: int) -> int` — Shake: the horizontal offset (24.8) of three damped swings of amplitude `amp` lasting `dur_ms`, started whenever `trigger` is True (a rejected input). 0 at rest.
- `dfx_shake_begin(ui: Ui, sid: int, trigger: bool, amp: int, dur_ms: int)` — `dfx_shake_offset` applied as a translation. End with `dfx_transform_end`.
- `dfx_bounce_offset(ui: Ui, bid: int, trigger: bool, amp: int, dur_ms: int) -> int` — Bounce: the vertical offset (24.8, negative = up) of a hop of height `amp` that lands and bounces three times, lasting `dur_ms`, started whenever `trigger` is True. 0 at rest.
- `dfx_bounce_begin(ui: Ui, bid: int, trigger: bool, amp: int, dur_ms: int)` — `dfx_bounce_offset` applied as a translation. End with `dfx_transform_end`.
- `dfx_presence(ui: Ui, pid: int, shown: bool, dur_ms: int) -> int` — Progress (16.16) of something appearing (towards DFX_ONE while `shown`) or disappearing (towards 0), eased out; it starts at 0 the first time the id is seen, so a new thing animates in.
- `dfx_enter_begin(ui: Ui, pid: int, shown: bool, how: int, x: int, y: int, w: int, h: int, dist: int, dur_ms: int) -> bool` — Fade / slide / scale something in while `shown` and out again when it no longer is. `how` is a set of DFX_ENTER_* bits; (x, y, w, h) is its pixel rectangle (the centre of the scale) and `dist` the slide distance in pixels. Returns False when it is completely gone: then paint nothing and do NOT call `dfx_enter_end`. Otherwise paint the content and call `dfx_enter_end`.
- `dfx_enter_end(ui: Ui)` — End `dfx_enter_begin` (only when it returned True).
- `dfx_shimmer(ui: Ui, x: int, y: int, w: int, h: int, r: int, base: int, shine: int, period_ms: int)` — Skeleton placeholder: the rounded box (24.8) in the colour `base` with a band of `shine` sweeping across it once per `period_ms`. Always asks for the next frame.
- `dfx_clipped_circle(ui: Ui, cx: int, cy: int, rad: int, x: int, y: int, w: int, h: int, r: int, color: int)` — A filled circle (centre and radius 24.8) clipped to the rounded box (x, y, w, h, r), anti-aliased on both outlines: the circle is flattened and cut against the flattened box.
- `dfx_ripple(ui: Ui, wid: int, x: int, y: int, w: int, h: int, r: int, color: int, dur_ms: int)` — Ripple: a disc of `color` grows from the point where widget `wid` was pressed until it covers the rounded box (pixel rectangle, radius in pixels) and fades out, in `dur_ms`. Call it AFTER `ui.interact` for the widget (it reads `ui.last`), on top of the widget's background.

### `daomaiui.render.images`

- `UiImages.slot_of(image: int) -> int` — Slot of image `image`, or -1 when it is not registered.
- `UiImages.count() -> int` — Images registered now.
- `UiImages.width(image: int) -> int` — Return image width, or zero for an invalid handle.
- `UiImages.height(image: int) -> int` — Return image height, or zero for an invalid handle.
- `UiImages.version(image: int) -> int` — Current version of `image` (1 after `register`), -1 if unknown.
- `UiImages.is_opaque(image: int) -> bool` — Return whether the image is marked opaque.
- `UiImages.offset(image: int) -> int` — Where the pixels of `image` start in `pool` (row-major, `width` per row); -1 if unknown. For code that writes pixels in place, which must then call `touch`.
- `UiImages.pixel(image: int, x: int, y: int) -> int` — Read a pixel at a valid coordinate, returning zero for an invalid image handle.
- `UiImages.register(w: int, h: int, pixels: list[int]) -> int` — Add an image of w x h pixels (0xAARRGGBB, row-major; `pixels` may be shorter: the rest is transparent). Returns its id (>= 1).
- `UiImages.update(image: int, w: int, h: int, pixels: list[int]) -> bool` — New pixels for `image` (the size may change). Its version grows by one. False when the id is unknown.
- `UiImages.update_opaque(image: int, w: int, h: int, pixels: list[int]) -> bool` — `update` for pixels the caller knows to be opaque (a decoded video frame): no scan, the opaque fast paths are taken.
- `UiImages.update_bgra(image: int, w: int, h: int, data: list[u8], stride: int) -> bool` — New pixels from a packed 32-bit B, G, R, A byte buffer (what most decoders and Windows produce), `stride` bytes per row. One conversion pass; the image then draws like any other.
- `UiImages.touch(image: int, opaque: bool)` — The pixels of `image` were changed in place (through `offset`): count a new version.
- `UiImages.free(image: int)` — Forget `image`; its id may be handed out again by `register`.
- `UiImages.compact()` — Move every image to the front of a new pool, dropping the holes left by freed or grown images.
- `UiImages.stamp(draw: UiDrawList)` — Write the current version of every image an IMAGE command of `draw` refers to into its parameter block (-1 for an unknown id). Back ends call this before comparing or rendering a draw list.
- `dui_image_pixels(w: int, h: int, color: int) -> list[int]` — A w x h pixel list filled with `color` (to register a blank image).
- `dui_img_map_setup(m: DuiImgMap, images: UiImages, slot: int, dx: int, dy: int, dw: int, dh: int, sx: int, sy: int, sw: int, sh: int, tint: int, mode: int) -> bool` — Prepare `m` for drawing slot `slot` into the destination box (dx, dy, dw, dh) from the source rectangle (sx, sy, sw, sh), all 24.8 (sw <= 0: the whole image). False when there is nothing to draw.
- `dui_img_span(pix: list[int], w: int, src: list[int], m: DuiImgMap, y: int, x0: int, x1: int, cov: int)` — Draw the image into pixels [x0, x1) of row y (already clipped) with shape coverage `cov` (1..255).
- `dui_img_draw(pt: DuiPainter, pix: list[int], src: list[int], m: DuiImgMap, x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int)` — Draw the image mapped by `m` into the box (x, y, w, h) (24.8) with the given corner radii, under the painter's clip. A pixel-aligned box with square corners is filled row by row; anything else goes through the painter's exact-area coverage (anti-aliased rounded corners and fractional edges).

### `daomaiui.render.paint`

- `dui_rgb(r: int, g: int, b: int) -> int` — Opaque colour from 0..255 channels.
- `dui_rgba(r: int, g: int, b: int, a: int) -> int` — Colour from 0..255 channels and a 0..255 alpha (straight alpha).
- `dui_color_with_alpha(color: int, a: int) -> int` — `color` with its alpha replaced by `a` (0..255).
- `dui_color_tint(color: int, permille: int) -> int` — `color` at alpha `permille` / 1000, rounded: the app's `alpha(c, a)` and `tint(a)`. 80 -> 0x14, 100 -> 0x1A, 140 -> 0x24, 160 -> 0x29, 240 -> 0x3D, 280 -> 0x47, 320 -> 0x52. The alpha `color` already has is ignored.
- `dui_color_fade(color: int, permille: int) -> int` — `color` with its alpha multiplied by `permille` / 1000 (a disabled control is its normal colour faded to 500, a disabled menu row to 400).
- `dui_color_mix(c0: int, c1: int, t: int) -> int` — Per-channel interpolation from `c0` (t = 0) to `c1` (t = 256), alpha included, on the stored values (animated colour changes).
- `dui_color_over(dst: int, src: int) -> int` — Straight-alpha source-over of `src` on `dst`, both 0xAARRGGBB.
- `dui_paint_isqrt(n: int) -> int` — floor(sqrt(n)) for n >= 0.
- `dui_paint_sin(pt: DuiPainter, a: int) -> int` — sin(a) * 65536 for `a` in 24.8 degrees (any range). Exact at multiples of 90 degrees; elsewhere a whole-degree table with linear interpolation (error below 3 / 65536).
- `dui_paint_cos(pt: DuiPainter, a: int) -> int` — cos(a) * 65536 for `a` in 24.8 degrees.
- `dui_paint_pixels(w: int, h: int, color: int) -> list[int]` — A new w x h pixel list filled with `color`.
- `dui_paint_target(pt: DuiPainter, w: int, h: int)` — Describe the pixel list the next calls draw into (w x h pixels) and reset the clip rectangle to all of it.
- `dui_paint_clip(pt: DuiPainter, x: int, y: int, w: int, h: int)` — Set the clip rectangle (whole pixels), intersected with the target.
- `dui_paint_clip_reset(pt: DuiPainter)` — Reset the painter clip to its full drawing area.
- `dui_paint_clear(pt: DuiPainter, pix: list[int], color: int)` — Store `color` in every pixel of the clip rectangle (no blending).
- `dui_paint_gradient(pt: DuiPainter, bx: int, by: int, bw: int, bh: int, deg: int, pos: list[int], cols: list[int])` — Arm a CSS `linear-gradient(deg, stops)` for the NEXT shape drawn; after that shape the painter is back to solid colours. (bx, by, bw, bh) is the gradient box in 24.8, normally the rectangle of the element; the shape itself may be anything and may extend beyond the box (the end colours continue). `deg` is the CSS angle in 24.8 degrees: 0 points up, 90 right, 180 down. As in CSS the gradient line passes through the centre of the box and is long enough for the first and last colours to reach the corners. `pos` are the stop positions, 0..65536 along that line, in non-decreasing order; `cols` the stop colours. Colours are interpolated premultiplied, on the stored sRGB values. The `color` argument of the shape supplies only an opacity (its alpha) while a gradient is armed; pass 0xFFFFFFFF for none. The colours come from a table of 256 entries along the line (1024 when the line is longer than 384 px), so a hard stop is placed to within one table step.
- `dui_paint_xform(pt: DuiPainter, a: int, b: int, c: int, d: int, e: int, f: int, ia: int, ib: int, ic: int, jd: int, ie: int, jf: int)` — Map every outline drawn from now on through the affine matrix x' = (a x + c y) / 65536 + e, y' = (b x + d y) / 65536 + f (a..d 16.16, e, f and the coordinates 24.8), until `dui_paint_xform_reset`. The second six values are the inverse matrix in the same layout (the caller has it; gradients need it). What follows the matrix: every shape that is built as an outline (rectangles, rounded rectangles, strokes, ellipses, arcs, sweeps, lines, polylines, polygons) and linear / radial gradients. Shadows are blurred masks and are NOT mapped here: the rasterizer (dui_raster) re-derives or resamples them.
- `dui_paint_xform_reset(pt: DuiPainter)` — Back to drawing in device coordinates.
- `dui_paint_xform_enable(pt: DuiPainter, on: bool)` — Suspend (False) or resume (True) the matrix set by `dui_paint_xform` without forgetting it.
- `dui_paint_gradient_radial(pt: DuiPainter, bx: int, by: int, bw: int, bh: int, pos: list[int], cols: list[int])` — Arm a radial gradient for the NEXT shape: the first stop at the centre of the box (bx, by, bw, bh), the last on the ellipse through its corners (CSS `radial-gradient(ellipse farthest-corner, ...)`; a square box gives a circle). Stops and opacity as for `dui_paint_gradient`. One integer square root per pixel (seeded from the previous pixel), so it costs several times a linear gradient.
- `dui_paint_gradient2(pt: DuiPainter, bx: int, by: int, bw: int, bh: int, deg: int, c0: int, c1: int)` — `dui_paint_gradient` with two stops: `c0` at the start of the line, `c1` at its end.
- `dui_paint_solid(pt: DuiPainter)` — Disarm a gradient that was armed and not used.
- `dui_paint_rrect4(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, color: int)` — Fill a rounded rectangle with one radius per corner (top-left, top-right, bottom-right, bottom-left). Edges may be fractional.
- `dui_paint_rrect(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, r: int, color: int)` — Fill a rounded rectangle, the same radius on all corners.
- `dui_paint_rect(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, color: int)` — Fill a rectangle. Fractional edges cover their pixels in proportion.
- `dui_paint_rrect4_stroke(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, width: int, align: int, color: int)` — Stroke the outline of a rounded rectangle `width` wide. `align` is DUI_STROKE_INSIDE (a CSS border), _CENTER or _OUTSIDE (a ring around the rectangle). The inner corner radius is the outer one minus the width. A whole-pixel width on a pixel-aligned rectangle gives hard edges.
- `dui_paint_rrect_stroke(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, r: int, width: int, align: int, color: int)` — `dui_paint_rrect4_stroke` with the same radius on all corners.
- `dui_paint_ellipse(pt: DuiPainter, pix: list[int], cx: int, cy: int, rx: int, ry: int, color: int)` — Fill an ellipse with centre (cx, cy) and radii rx, ry.
- `dui_paint_circle(pt: DuiPainter, pix: list[int], cx: int, cy: int, r: int, color: int)` — Fill a circle.
- `dui_paint_ellipse_stroke(pt: DuiPainter, pix: list[int], cx: int, cy: int, rx: int, ry: int, width: int, color: int)` — Stroke an ellipse, `width` wide, centred on the outline (the edges are the ellipses with radii +- width / 2, exact for a circle).
- `dui_paint_circle_stroke(pt: DuiPainter, pix: list[int], cx: int, cy: int, r: int, width: int, color: int)` — Stroke a circle, `width` wide, centred on radius `r`.
- `dui_paint_arc(pt: DuiPainter, pix: list[int], cx: int, cy: int, r: int, width: int, a0: int, a1: int, cap: int, color: int)` — Stroke the part of a circle of radius `r` between the angles a0 and a1 (24.8 degrees, clockwise on screen from the +x axis; 270 degrees is straight up): a ring segment `width` wide. `cap` is DUI_CAP_BUTT or DUI_CAP_ROUND. A sweep of 360 degrees or more is the whole ring.
- `dui_paint_line(pt: DuiPainter, pix: list[int], x0: int, y0: int, x1: int, y1: int, width: int, cap: int, color: int)` — A straight line `width` wide from (x0, y0) to (x1, y1), with butt or round caps. The coordinates are the centre line: a 1 px horizontal line that fills pixel row y exactly runs along y + 0.5.
- `dui_paint_polyline(pt: DuiPainter, pix: list[int], xs: list[int], ys: list[int], width: int, closed: bool, color: int)` — A connected run of thick lines through the points (xs[i], ys[i]) with round joins and round caps; `closed` joins the last point to the first. The segments are combined as a union (the maximum of their coverages), so a translucent colour is not doubled where they overlap.
- `dui_paint_polygon(pt: DuiPainter, pix: list[int], xs: list[int], ys: list[int], color: int)` — Fill the closed polygon through the points (xs[i], ys[i]). Exact for convex and other simple polygons, either orientation. For a polygon that crosses itself the rule is |winding| clamped to 1: lobes of either orientation are filled, a region wound twice the same way is filled once.
- `dui_paint_triangle(pt: DuiPainter, pix: list[int], x0: int, y0: int, x1: int, y1: int, x2: int, y2: int, color: int)` — Fill a triangle (arrow heads, chevron wedges).
- `dui_paint_rrect_sweep(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, r: int, width: int, t0: int, t1: int, cap: int, color: int)` — Stroke a PART of the outline of a rounded rectangle (radius `r` on all corners), `width` wide and centred on the outline: the moving highlight of a state ring. `t0` and `t1` are positions along the perimeter in 1/65536 of a turn, clockwise from the left end of the top edge; t1 may exceed 65536 to run through the start point, and a difference of 65536 or more is the whole ring. `cap` is DUI_CAP_BUTT or DUI_CAP_ROUND.
- `dui_paint_shadow4(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, tl: int, tr: int, br: int, bl: int, dx: int, dy: int, blur: int, spread: int, color: int, occluded: bool)` — One layer of a CSS `box-shadow` for the rounded rectangle (x, y, w, h, radii): offset (dx, dy), blur radius `blur`, spread distance `spread`, colour `color`. Call it once per layer, first layer of the CSS list LAST, then draw the box itself. The shadow's shape is the box grown by `spread` (radii as CSS defines), moved by the offset and blurred with a Gaussian of standard deviation blur / 2, approximated by three box blurs. `blur` is limited to DUI_PAINT_BLUR_MAX. A solid colour only; an armed gradient is ignored and stays armed. `occluded` = True promises that an opaque box will be painted over (x, y, w, h) afterwards: the pixels it is sure to cover are skipped. That changes the result only if the promise is broken. (CSS itself never shows an outer shadow under its box; with `occluded` = False the whole shadow is painted, as egui does.)
- `dui_paint_shadow(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, r: int, dx: int, dy: int, blur: int, spread: int, color: int, occluded: bool)` — `dui_paint_shadow4` with the same radius on all corners.
- `dui_paint_shadow_layers(pt: DuiPainter, pix: list[int], x: int, y: int, w: int, h: int, r: int, layers: list[int], occluded: bool)` — A multi-layer box shadow: `layers` holds five ints per layer (dx, dy, blur, spread in 24.8, then the colour); they are painted in list order, the first one underneath (the layout of the theme's shadow presets).

### `daomaiui.render.raster`

- `UiFramebuffer.resize(w: int, h: int)` — Allocate w x h pixels, all 0 (transparent black), and load the font.
- `UiFramebuffer.add_skipped()` — Increment the count of skipped drawing operations.
- `UiFramebuffer.set_clip(x: int, y: int, w: int, h: int)` — Set the clip rectangle subject to the active raster bounds.
- `UiFramebuffer.pixel(x: int, y: int) -> int` — Read the framebuffer pixel at the supplied coordinate.
- `UiFramebuffer.span(y: int, x0: int, x1: int, color: int)` — Blend `color` over the pixels [x0, x1) of row y, clipped.
- `UiFramebuffer.fill_rect(x: int, y: int, w: int, h: int, color: int)` — Fill the part of the rectangle inside the clip region.
- `UiFramebuffer.round_rect(x: int, y: int, w: int, h: int, color: int, radius: int, stroke: int)` — Filled (stroke == 0) or outlined rounded rectangle. The outline is `stroke` pixels wide and lies inside the rectangle.
- `UiFramebuffer.line(x0: int, y0: int, x1: int, y1: int, color: int, thickness: int)` — Bresenham line stamped with a thickness x thickness square.
- `UiFramebuffer.aa_round_rect(x: int, y: int, w: int, h: int, color: int, radius: int, stroke: int)` — A rounded RECT command through the painter: anti-aliased corners, hard straight edges (they are pixel-aligned). Same geometry as `round_rect`: the outline lies inside the rectangle.
- `UiFramebuffer.aa_line(x0: int, y0: int, x1: int, y1: int, color: int, thickness: int)` — A LINE command. Axis-aligned: the pixels `line` stamps, as one rectangle. Otherwise an anti-aliased capsule through the centres of the squares `line` would stamp, round caps.
- `UiFramebuffer.paint_cmd(draw: UiDrawList, kind: int, x: int, y: int, w: int, h: int, color: int, p1: int, p2: int)` — Draw one painter command (DUI_CMD_RRECT .. DUI_CMD_PATH); 24.8 geometry, parameter blocks in `draw.ext`.
- `UiFramebuffer.image_cmd(draw: UiDrawList, images: UiImages, x: int, y: int, w: int, h: int, tint: int, p1: int)` — [ONO-0407] Draw one IMAGE command (24.8 box, parameter block at `draw.ext[p1]`) from `images`. An unknown image id draws nothing and is counted in `skipped`.
- `UiFramebuffer.text(x: int, y: int, s: str, color: int, font: int)` — Draw a single-line run whose box has its top-left at (x, y). Font id 0 (handle < 65536): the built-in font at pixel scale k; code points outside ASCII 32..126 are drawn as a hollow box. Font id >= 1: the TrueType face of that id in the registry (dui_fonts), anti-aliased, with the baseline `ascent` below y. A handle whose font is not registered draws nothing and is counted in `skipped`.
- `UiFramebuffer.set_xform(draw: UiDrawList, at: int, x: int, y: int, w: int, h: int)` — Make the matrix at `draw.ext[at]` (an XFORM command's `p1`: twelve ints, the matrix then its inverse) the transform in force; `at` = 0 ends it. (x, y, w, h) is the device clip rectangle that was in force where the outermost transform began: every CLIP inside is a rectangle of the transformed space and is intersected with it.
- `UiFramebuffer.xf_clip(x: int, y: int, w: int, h: int)` — A CLIP command under a transform: the bounding box of the transformed rectangle (exact for translation and scaling, conservative under rotation or skew), never larger than the clip the transform began in.
- `UiFramebuffer.xf_text(x: int, y: int, s: str, color: int, font: int)` — A TEXT command under a transform that is not a whole-pixel translation. Built-in font: every lit run of a glyph column is a transformed rectangle (exact edges). TrueType: the run is rendered at the size nearest to its size times the transform's scale into the scratch surface and resampled through the transform (smooth; slightly softer than upright text).
- `UiFramebuffer.xf_shadow(draw: UiDrawList, x: int, y: int, w: int, h: int, color: int, p1: int, p2: int)` — A SHADOW command under a transform. Translation and scaling: the shadow of the transformed box (exact when the scale is uniform). Rotation or skew: the whole local shadow is painted into the scratch surface and resampled through the transform.
- `UiFramebuffer.xf_image(draw: UiDrawList, images: UiImages, x: int, y: int, w: int, h: int, tint: int, p1: int)` — An IMAGE command under a transform: the picture follows translation and scaling exactly; under rotation or skew it is drawn upright, scaled, centred where its centre lands (images are not rotated).
- `UiFramebuffer.xf_cmd(draw: UiDrawList, images: UiImages, with_images: bool, kind: int, x: int, y: int, w: int, h: int, color: int, p1: int, p2: int)` — Draw one command under the transform in force.
- `dui_render(fb: UiFramebuffer, draw: UiDrawList)` — Paint every command of `draw` into `fb`, in order. IMAGE commands need a registry (`dui_render_images`); here they are counted in `fb.skipped`.
- `dui_render_images(fb: UiFramebuffer, draw: UiDrawList, images: UiImages)` — [ONO-0407] `dui_render` with the images of `images`.
- `dui_render_region(fb: UiFramebuffer, draw: UiDrawList, images: UiImages, x: int, y: int, w: int, h: int)` — [ONO-0407] Repaint only the pixels of the rectangle (x, y, w, h): every clip is intersected with it and commands whose painted bounds (`dui_cmd_bounds`) miss it are not even started. Inside the rectangle the pixels are exactly those of a full render, provided the frame's first command fills the surface opaquely (it does: the window background), because every pixel there is then rebuilt from scratch.
- `DuiBox.set(x0: int, y0: int, x1: int, y1: int)` — Set the box from the supplied corner coordinates.
- `dui_cmd_bounds(draw: UiDrawList, i: int, b: DuiBox)` — [ONO-0407] Pixels the command at offset `i` of `draw.cmds` may touch, before clipping, into `b` (empty for CLIP). Generous where the exact extent is costly to know (text: half a line on every side for glyph overhang; shadows: twice the blur), never too small: the dirty-rectangle repaint relies on it.
- `dui_xform_bounds(draw: UiDrawList, at: int, b: DuiBox)` — Replace the pixel box `b` (what a command touches in its own coordinates, `dui_cmd_bounds`) by the box of its image under the matrix stored at `draw.ext[at]` (the `p1` of the XFORM command in force; 0 or an offset outside `ext` leaves `b` alone). One pixel generous on every side.
- `dui_fb_to_ppm(fb: UiFramebuffer) -> str` — The framebuffer as a plain-text PPM (P3) image, alpha dropped. For looking at headless test output; write it with `fs.write_text`.

### `daomaiui.text.edit_buffer`

- `dui_te_clean(s: str) -> str` — Text as a single-line field accepts it: line breaks and tabs become a space, other control characters (below 32, and 127) are dropped.
- `dui_te_is_word_cp(cp: int) -> bool` — True for code points that belong to a word for Ctrl+Left/Right: ASCII letters, digits and '_', and everything outside ASCII (so accented Vietnamese letters never split a word).
- `dui_te_prev_word(text: str, i: int) -> int` — Caret stop at the start of the word before position `i`.
- `dui_te_next_word(text: str, i: int) -> int` — Caret stop at the end of the word after position `i`.
- `UiTextEdit.focus(owner: int, text: str, select_all: bool)` — Start editing `text` for widget `owner`. The caret goes to the end; `select_all` selects everything (keyboard focus), else nothing.
- `UiTextEdit.blur()` — Stop editing (the field lost focus).
- `UiTextEdit.sync(text: str)` — The application passed `text` as the field's value this frame. If it differs from what the editor holds (the application changed it), adopt it, keep the caret in range and drop the undo history.
- `UiTextEdit.begin_batch()` — Clear the output flags before feeding one frame's events.
- `UiTextEdit.has_selection() -> bool` — Return whether cursor and selection anchor differ.
- `UiTextEdit.sel_start() -> int` — Return the lower selection offset.
- `UiTextEdit.sel_end() -> int` — Return the upper selection offset.
- `UiTextEdit.selected_text() -> str` — Return the selected text.
- `UiTextEdit.set_cursor(pos: int, extend: bool)` — Move the caret to `pos` (clamped). `extend` keeps the anchor, so the selection grows or shrinks (Shift+arrow, mouse drag).
- `UiTextEdit.select_all()` — Select the entire buffer.
- `UiTextEdit.select_word(pos: int)` — Select the word at caret stop `pos` (a double click): the run of word code points (`dui_te_is_word_cp`) that contains the code point after `pos`, else the one that ends at `pos`; when neither side is a word, the single code point after `pos` (before it at the end). The anchor goes to the start, the caret to the end.
- `UiTextEdit.keep_visible(caret_px: int, total_px: int, view_px: int)` — Adjust `scroll_px` so the caret (at `caret_px` from the start of the text, whose full advance is `total_px`) lies inside a view `view_px` wide, without leaving empty space after the text.
- `UiTextEdit.insert(s: str)` — Insert `s` at the caret, replacing the selection. `s` is cleaned with `dui_te_clean`; with `max_len` set, the part that does not fit is dropped.
- `UiTextEdit.text_input(s: str)` — Committed text from the keyboard, an IME or a paste.
- `UiTextEdit.delete_selection() -> bool` — Delete the selected text. Returns False if nothing was selected.
- `UiTextEdit.backspace(word: bool)` — Delete the selection, else the code point (or word) before the caret.
- `UiTextEdit.delete_forward(word: bool)` — Delete the selection, else the code point (or word) after the caret.
- `UiTextEdit.copy()` — Request a clipboard copy of the selection (nothing if empty).
- `UiTextEdit.cut()` — Copy and delete the selection if present.
- `UiTextEdit.paste()` — Ask for the clipboard; the back end delivers it as text input.
- `UiTextEdit.undo()` — Restore the previous editing state.
- `UiTextEdit.redo()` — Reapply the most recent undone edit.
- `UiTextEdit.checkpoint()` — Save the current text, selection and undo position for rollback.
- `UiTextEdit.rollback()` — Restore the saved checkpoint and discard later undo records.
- `UiTextEdit.set_text_undoable(text: str, cursor: int)` — Replace the whole text as one undo step (masked fields edit position by position, outside `insert`). Caret at `cursor`, no selection.
- `UiTextEdit.set_selection(anchor: int, cursor: int)` — Select [anchor, cursor) (clamped); the caret is at `cursor` (inline completion selects the completed suffix).
- `UiTextEdit.key(key: int, mods: int) -> bool` — Apply one key-down event (`DUI_KEY_*` or an upper-case ASCII letter, with `DUI_MOD_*` bits). Returns True if the key was used. Left/Right (Ctrl: by word), Home/End (also Up/Down), Shift extends the selection, Backspace/Delete (Ctrl: by word), Ctrl+A/C/X/V/Z/Y, Shift+Ctrl+Z = redo, Shift+Delete = cut, Enter = submit, Escape = cancel. Cmd counts as Ctrl.

### `daomaiui.text.font_bitmap`

- `dui_font5x7_columns() -> list[int]` — Return the column masks for the built-in 5×7 bitmap font.

### `daomaiui.text.font_registry`

- `dui_fonts_load_file(path: str) -> int` — Load a .ttf file and register it. Returns its font id (1..), or 0 when the file is missing, is not a usable TrueType font, or the registry is full. Loading the same path again returns the id it already has.
- `dui_fonts_load_bytes(data: list[int]) -> int` — Register a face from font bytes (copied). Returns its font id or 0.
- `dui_fonts_count() -> int` — Number of registered faces; valid font ids are 1..count.
- `dui_fonts_has(font_id: int) -> bool` — Return whether a font ID is in the current registry.
- `dui_fonts_size_px(font_pt: int, scale_permille: int) -> int` — Pixels per em for a text size in typographic points (1/72 inch) at the given DPI scale (1000 = 96 dpi): pt * scale * 96 / (72 * 1000), rounded, at least 1.
- `dui_fonts_handle(font_id: int, font_pt: int, scale_permille: int) -> int` — Font handle `(font_id << 16) | size_px` for a registered face.
- `dui_fonts_text_advance(s: str, font: int) -> int` — Advance of a single-line run in whole pixels: the caret position after `s`, and the width the run occupies.
- `dui_fonts_ascent(font: int) -> int` — Pixels from the top of a line box to the baseline.
- `dui_fonts_descent(font: int) -> int` — Pixels from the baseline to the bottom of a line box (positive).
- `dui_fonts_text_height(font: int) -> int` — Height of a one-line run's box: ascent + descent.
- `dui_fonts_line_height(font: int) -> int` — Baseline-to-baseline distance: ascent + descent + line gap.
- `dui_fonts_text_index_at(s: str, font: int, x: int) -> int` — Caret stop (code-point index, 0..len(s)) nearest to pixel offset `x` from the start of the run.
- `dui_fonts_text_fit(s: str, font: int, max_w: int) -> int` — How many leading code points of `s` fit in `max_w` pixels.
- `dui_fonts_draw_text(pix: list[int], pw: int, ph: int, cx0: int, cy0: int, cx1: int, cy1: int, x: int, y: int, s: str, font: int, color: int) -> int` — Draw a single-line run whose line box has its top-left at (x, y) into a `pw` x `ph` pixel buffer (0xAARRGGBB, row-major), clipped to [cx0, cx1) x [cy0, cy1). Returns the advance in pixels, or -1 when the handle's font id is not registered (nothing is drawn).

### `daomaiui.text.glyph_cache`

- `dui_face_load_file(path: str) -> DuiFace` — Load a .ttf file as a face. Check `dui_face_ok` / `.font.err`.
- `dui_face_load(data: list[int]) -> DuiFace` — Load a face from font bytes (copied). Check `dui_face_ok`.
- `dui_face_ok(fc: DuiFace) -> bool` — Return whether the face’s font loaded successfully.
- `dui_face_ascent(fc: DuiFace, px: int) -> int` — Pixels from the top of a line to the baseline at size `px` (pixels per em), rounded up.
- `dui_face_descent(fc: DuiFace, px: int) -> int` — Pixels from the baseline to the bottom of a line (positive).
- `dui_face_line_height(fc: DuiFace, px: int) -> int` — Baseline-to-baseline distance: ascent + descent + line gap.
- `dui_glyph_get(fc: DuiFace, gid: int, px: int) -> int` — Cache entry index for glyph `gid` at `px` pixels per em, rasterizing it on a miss. The index is valid until the next call that misses (a miss may drop the whole cache); read the entry through the `dui_glyph_*` accessors or the `e_*` columns of the face. Returns -1 when the face is in an error state.
- `dui_glyph_width(fc: DuiFace, e: int) -> int` — Return the cached glyph width.
- `dui_glyph_height(fc: DuiFace, e: int) -> int` — Return the cached glyph height.
- `dui_glyph_left(fc: DuiFace, e: int) -> int` — Return the cached glyph’s left bearing.
- `dui_glyph_top(fc: DuiFace, e: int) -> int` — Return the cached glyph’s top bearing.
- `dui_glyph_advance_fx(fc: DuiFace, e: int) -> int` — Return the cached glyph’s fixed-point advance.
- `dui_glyph_coverage(fc: DuiFace, e: int, x: int, y: int) -> int` — Coverage 0..255 of pixel (x, y) of a cached bitmap; 0 outside it.
- `dui_glyph_coverage_sum(fc: DuiFace, e: int) -> int` — Sum the glyph’s cached coverage samples.
- `dui_glyph_measure_text_fx(fc: DuiFace, s: str, px: int) -> int` — Advance of a single-line run in 26.6 pixels: glyph advances plus pair kerning. Reads only hmtx/kern; it never rasterizes.
- `dui_glyph_measure_text(fc: DuiFace, s: str, px: int) -> int` — Advance width of a single-line run in whole pixels (rounded). This is the value `dui_glyph_draw_text` returns for the same arguments.
- `dui_glyph_draw_text(fc: DuiFace, pix: list[int], pw: int, ph: int, cx0: int, cy0: int, cx1: int, cy1: int, x: int, baseline: int, s: str, px: int, color: int) -> int` — Draw a single-line run into a framebuffer and return its advance in pixels. `pix` is `pw` x `ph` pixels, one int each, 0xAARRGGBB, row-major (the layout of `UiFramebuffer.pix`). [cx0, cx1) x [cy0, cy1) is the clip rectangle. The pen starts at x; `baseline` is the y of the baseline, which lies on the boundary between pixel rows `baseline - 1` and `baseline` (a flat-bottomed letter's last inked row is `baseline - 1`). A line whose top is at `y` uses `baseline = y + dui_face_ascent(fc, px)`. `px` is pixels per em; `color` is 0xAARRGGBB, its alpha scales the coverage. One glyph per code point in string order, pair kerning from `kern`, code points without a glyph draw the font's .notdef box.

### `daomaiui.text.labels`

- `dui_hash_str(seed: int, s: str) -> int` — 32-bit FNV-1a of the code points of `s`, chained on `seed` (the parent scope's id). Never returns 0.
- `dui_hash_int(seed: int, n: int) -> int` — Hash an integer into a widget ID using the supplied seed.
- `dui_label_text(label: str) -> str` — The visible part of a label: everything before the first `##`.
- `dui_label_id_part(label: str) -> str` — The part of a label that is hashed into the widget id. "Save" -> "Save" (text is the id) "Save##row3" -> "Save##row3" (same text, different id) "Count 7###cnt" -> "cnt" (text may change, id stays)
- `dui_font_handle(font_id: int, size_px: int) -> int` — Pack the font ID and pixel size into a font handle.
- `dui_font_id(font: int) -> int` — Extract the font ID from a handle.
- `dui_font_size_px(font: int) -> int` — Extract the pixel size from a handle.
- `dui_builtin_scale(font: int) -> int` — Integer pixel scale k of a built-in font handle (size_px = 8 k).
- `dui_builtin_font(font_pt: int, scale_permille: int) -> int` — Built-in font handle nearest to `font_pt` points at the given scale.
- `dui_font_select(font_id: int, font_pt: int, scale_permille: int) -> int` — Font handle for widget text: font `font_id` at `font_pt` points and the given DPI scale. Id 0, or an id that is not registered, gives the built-in bitmap font (whose size is the nearest multiple of 8 px to `font_pt` PIXELS at 100 %). A TrueType face takes `font_pt` as typographic points: size_px = font_pt * scale * 96 / (72 * 1000).
- `dui_text_width(s: str, font: int) -> int` — Width in pixels of a single-line run. Built-in font: every code point is one cell, without the gap after the last glyph. TrueType: the run's advance (no shaping, no combining marks).
- `dui_text_height(font: int) -> int` — Height of a one-line run's box. Built-in font: the glyph height. TrueType: ascent + descent; the baseline is `ascent` below the top.
- `dui_text_line_height(font: int) -> int` — Distance from the top of one line of a multi-line block to the top of the next.
- `dui_text_advance(s: str, font: int) -> int` — Pen advance of a single-line run: where the next glyph would start, relative to the start of the run. This is the caret position after `s` (for the built-in font, unlike `dui_text_width`, it includes the gap after the last glyph).
- `dui_text_index_at(s: str, font: int, x: int) -> int` — Caret stop (code-point index, 0..len(s)) nearest to pixel offset `x` from the start of the run. Used to place the caret with the pointer.
- `dui_text_fit(s: str, font: int, max_w: int) -> int` — How many leading code points of `s` fit in `max_w` pixels (`dui_text_width(s[0:n], font) <= max_w` for the n returned).

### `daomaiui.text.layout`

- `dui_text_align_x(x: int, box_w: int, line_w: int, align: int) -> int` — Left edge of a line `line_w` wide placed in a box `box_w` wide that starts at `x`, for `DUI_ALIGN_LEFT / CENTER / RIGHT`. A line wider than the box is always left-aligned (its start stays visible).
- `dui_text_split_lines(s: str) -> list[str]` — `s` split at "\n" ("\r" dropped). Always at least one element.
- `dui_text_wrap(s: str, font: int, max_w: int) -> list[str]` — `s` broken into lines no wider than `max_w` pixels in `font` (see the rules at the top of this file). Always at least one line. A line can be wider than `max_w` only when a single code point is.
- `dui_text_block_width(lines: list[str], font: int) -> int` — Width of the widest line.
- `dui_text_ellipsis(s: str, font: int, max_w: int) -> str` — `s` if it fits in `max_w` pixels, else its longest prefix (trailing spaces removed) followed by "..." that does. When not even the dots fit, as many dots as do (possibly none).

### `daomaiui.text.true_type`

- `dui_ttf_load(data: list[int]) -> TtfFont` — Parse a font from bytes (one int 0..255 per byte). The bytes are copied; the caller keeps `data`. Check `.err` on the result.
- `dui_ttf_load_file(path: str) -> TtfFont` — Read and parse a .ttf file. A missing file gives err TTF_ERR_NO_FILE (no trap). The bytes are not copied.
- `dui_ttf_error_text(err: int) -> str` — Convert a TrueType error code to diagnostic text.
- `dui_ttf_glyph_index(f: TtfFont, cp: int) -> int` — Glyph index for a Unicode code point; 0 (.notdef) when the font has no glyph for it or the font is in an error state.
- `dui_ttf_advance(f: TtfFont, gid: int) -> int` — Advance width of a glyph in font units.
- `dui_ttf_left_bearing(f: TtfFont, gid: int) -> int` — Left side bearing of a glyph in font units.
- `dui_ttf_kern(f: TtfFont, left: int, right: int) -> int` — Kerning adjustment in font units between two glyph indices (usually negative or 0), from the `kern` table. 0 when the font has none.
- `dui_ttf_text_advance(f: TtfFont, s: str) -> int` — Advance of a single-line run in font units: the sum of the glyph advances plus pair kerning. One glyph per code point (no shaping).
- `dui_ttf_outline(f: TtfFont, gid: int, out: TtfOutline) -> bool` — Replace `out` with the outline of glyph `gid` in font units. Returns True on success; an empty glyph (space) succeeds with zero points. Returns False, leaving `out` empty, when the font is in an error state, `gid` is out of range, or the glyph data is malformed.
- `dui_ttf_contour_count(out: TtfOutline) -> int` — Return how many contours the outline contains.
- `dui_ttf_point_count(out: TtfOutline) -> int` — Return how many points the outline contains.

### `daomaiui.theme.style_sheet`

- `DssState.flush()` — The rules changed: every computed style and every widget's animation state is forgotten.
- `DssState.clear()` — Clear parsed styles and their cached state.
- `DssState.memo(s: str) -> int` — Hash of a type or class string, remembered for the last four.
- `DssState.load(text: str) -> int` — Parse stylesheet text and return the number of errors added.
- `DssState.var_color(vh: int) -> int` — The colour the custom property of name hash `vh` holds (the last definition loaded wins, as for `var()`), DSS_UNSET when there is no such property or its value is not one colour.
- `DssState.scope_push(th: int, cls: str, idh: int, state: int)` — Push a selector scope with type, classes, ID hash and state.
- `DssState.scope_pop()` — Pop the current selector scope, if any.
- `DssState.compute(th: int, cls: str, idh: int, state: int) -> int` — Work out the computed style of an element inside the current scopes and append it to the pool; returns its offset.
- `DssState.lookup(th: int, cls: str, clsh: int, idh: int, state: int) -> int` — The cached computed style for these inputs (computed on a miss).
- `DssState.sweep()` — Discard cached rows that are stale for the current frame.
- `DssState.tick(frame: int)` — Advance the stylesheet frame and sweep stale cache entries when needed.
- `DssState.select(now: int, wid: int, th: int, cls: str, clsh: int, label: str, state: int)` — Make the style of widget `wid` current, starting a transition when it changed and stepping what is moving.
- `DssState.box_push(a: int, b: int, c: int, d: int, e: int, f: int, g: int, h: int, i: int, j: int, k: int, l: int)` — Push the supplied style-box record fields.
- `DssState.box_pop() -> int` — Pop one style-box stack value, returning zero when empty.
- `DssState.set_content(x: int, y: int, w: int, h: int)` — Store the current content rectangle.
- `dss_clear()` — Forget every rule, keyframe set, custom property, error and warning.
- `dss_load(text: str) -> int` — Parse a style sheet and add its rules after those already loaded (later rules win at equal specificity). Never fails: what cannot be understood is reported in `dss_error` ("line:column: message") and skipped up to the next ';' or '}', unknown properties are collected in `dss_warning`. Returns the number of errors of this call. Every computed style is recomputed afterwards and running transitions are dropped.
- `dss_error_count() -> int` — Errors reported by the `dss_load` calls since `dss_clear`.
- `dss_error(i: int) -> str` — Error i: "line:column: message" (positions count from 1).
- `dss_warning_count() -> int` — Warnings (unknown properties, approximated features) so far.
- `dss_warning(i: int) -> str` — Warning i: "line:column: message".
- `dss_rule_count() -> int` — Selector / declaration-block pairs loaded (a comma list counts once per selector).
- `dss_computed_count() -> int` — Computed styles worked out since the module was loaded (it stops growing once every (type, class, id, state) in use has been seen).
- `dss_pool_size() -> int` — Integers held by the computed styles and the transition blocks (statistics: it does not grow while nothing new is seen or started).
- `dss_computed(type_name: str, cls: str, id_name: str, state: int) -> int` — Handle of the computed style of an element of type `type_name` with the class names in `cls` (space separated), the id `id_name` and the state bits `state` (DSS_HOVER | ...), inside the scopes open now. Cached: the same inputs give the same handle without recomputing.
- `dss_record_types(on: bool)` — Start (True) or stop recording the type names `dss_begin` and `dss_computed` are called with (every widget and part that asks the sheet for its style). Starting clears what was recorded. Off by default; while off the only cost is one test of a flag per call, and nothing is allocated. For tests and tools: a sheet author's list of the types a screen uses (`dss_recorded_types`).
- `dss_record_clear()` — Forget the recorded types (recording stays on or off): call at the start of a frame to get that frame's types.
- `dss_recording() -> bool` — Return whether stylesheet recording is active.
- `dss_recorded_types() -> list[str]` — The distinct type names recorded since `dss_record_types(True)` or `dss_record_clear()`, in the order first seen (a copy).
- `dss_value(cs: int, field: int) -> int` — Field `field` (DSS_*) of the computed style `cs`.
- `dss_var(name: str) -> int` — The colour (0xAARRGGBB) of the custom property `name` (`"--accent"` or `"accent"`) as the loaded sheets define it, the last definition winning as for `var()`. `DSS_UNSET` when no loaded sheet defines it or its value is not one colour (a length, a list, `currentcolor`).
- `dss_var_or(name: str, fallback: int) -> int` — `dss_var(name)`, or `fallback` when it is `DSS_UNSET`.
- `dss_style_from_sheet(ui: Ui) -> int` — Make `ui.style`'s colours those of the loaded sheets, so that what no rule reaches (widgets and parts not wired to the sheet, the window background `Ui.begin_frame` paints) follows the sheet's palette. Call it between frames, after `dss_load`, and again after loading the sheets of another theme. Reads the palette variables of DESIGN.md 3.13 (`--page --surface --surface-2 --sunken --border --border-strong --ink --muted --accent --accent-strong --on-accent --hover --ok --warn --danger`) and then the `app-window` rule (its `background` and `color` win over `--page` and `--ink`). A field whose variable is missing keeps its value; metrics, fonts and `kit_look` are not touched. With no sheet loaded it changes nothing. Returns how many palette variables were found.
- `dss_scope_begin(type_name: str, cls: str, label: str, state: int)` — Enter a container for descendant selectors (`card .title`, `card:hover button`): the widgets styled until `dss_scope_end` have an ancestor of this type, class, id and state.
- `dss_scope_end()` — Leave the container entered by `dss_scope_begin`.
- `dss_state(ui: Ui, wid: int, checked: bool) -> int` — The state bits of widget `wid` as the core knows them before `interact`: DSS_HOVER, DSS_PRESSED, DSS_FOCUS, or DSS_DISABLED inside a disabled scope; plus DSS_CHECKED when `checked`.
- `dss_begin(ui: Ui, type_name: str, cls: str, label: str, wid: int, state: int)` — Make the computed style of a widget current: type `type_name` ("button", "toggle::knob" ...), class names `cls`, the id from `label` (what follows `##`, else the label) and the state bits. A change of style since the last frame starts the transitions the new style declares, from the values showing now; a `@keyframes` animation named by the style runs on the frame clock. The `dss_*` getters and `dss_box_begin` then read the values of this frame. Asks for another frame only while something is moving.
- `dss_styled() -> bool` — True when at least one rule of the sheet (with declarations) matches the widget made current by `dss_begin`. A widget that also has a look of its own from `ui.style` paints that one when this is False, so an application without a style sheet looks as it did.
- `dss_moving() -> bool` — True when the style made current last is in a transition or a running animation.
- `dss_get(field: int) -> int` — Raw value of a field (DSS_*) of the current style.
- `dss_is_set(field: int) -> bool` — False when the sheet gave no value for this field.
- `dss_len(ui: Ui, field: int, ref: int) -> int` — A length field of the current style in 24.8 pixels; a percentage is taken of `ref` (24.8 pixels), an em of the style's font size. 0 when unset.
- `dss_px(ui: Ui, field: int) -> int` — A length field of the current style in whole pixels (rounded).
- `dss_color(ui: Ui) -> int` — The text colour of the current style (`color`), or the theme's text colour when the sheet gives none.
- `dss_font(ui: Ui) -> int` — Font handle for the current style's `font-size` / `font-weight` (the body font when neither is given).
- `dss_radius_px(ui: Ui, w: int, h: int) -> int` — The largest corner radius of the current style for a `w` x `h` pixel box, in pixels (a percentage is taken of the smaller side): what a widget hands to a clip or to `dfx_ripple`.
- `dss_outer_w(ui: Ui, content_w: int) -> int` — Width in pixels of the box around a content `content_w` pixels wide: plus padding and border, or the style's `width`, kept inside `min-width` / `max-width` (the box model is border-box).
- `dss_outer_h(ui: Ui, content_h: int) -> int` — Height in pixels of the box around a content `content_h` pixels high.
- `dss_box_fx(ui: Ui, x: int, y: int, w: int, h: int)` — `dss_box_begin` with the box in 24.8 pixels (a part that moves by fractions of a pixel, like a switch's knob).
- `dss_box_begin(ui: Ui, x: int, y: int, w: int, h: int)` — Paint the box of the current style at the pixel rectangle: enter its transform (about `transform-origin`) and its opacity group, then the box shadows, the background (colour or gradient, rounded by `border-radius`) and the border. Call it BEFORE `ui.interact`, so the widget is hit-tested where it is drawn. The content box (inside border and padding) is then in `dss_content_x / _y / _w / _h`. Close with `dss_box_end`.
- `dss_content_x() -> int` — Left of the content box of the last `dss_box_begin`, pixels.
- `dss_content_y() -> int` — Top of the content box of the last `dss_box_begin`, pixels.
- `dss_content_w() -> int` — Width of the content box of the last `dss_box_begin`, pixels.
- `dss_content_h() -> int` — Height of the content box of the last `dss_box_begin`, pixels.
- `dss_box_end(ui: Ui)` — Close `dss_box_begin`: paint the outline (outside the box, `outline` / `outline-offset`: the focus ring), set the cursor the style asks for while hovered, and leave the opacity group and the transform.
- `dss_label(ui: Ui, text: str, cls: str)` — A line of text of type `label`, styled by the sheet (colour, font size and weight, padding, background, margin).
- `dss_button(ui: Ui, label: str, cls: str) -> bool` — A push button of type `button` drawn entirely from the style sheet; True in the frame it is clicked. `cls`: its class names. States the sheet can style: `:hover`, `:pressed`, `:focus`, `:disabled`. With `ripple: <colour> [<time>]` in its style a disc spreads from the point of each press.
- `dss_toggle(ui: Ui, label: str, cls: str, on: bool) -> bool` — A switch drawn from the style sheet: type `toggle` is the track (`width`, `height`, background, `:checked`), `toggle::knob` the knob (its `width` / `height`, default: the track's content height). The knob travels on a spring, so it overshoots a little and settles. Returns the new value (toggled by a click).
- `dss_card_begin(ui: Ui, label: str, cls: str, w_pt: int)` — Start a container of type `card`, `w_pt` points wide (0: the width left in the layout), whose box comes from the style sheet; what follows is laid out inside its padding until `dss_card_end`. `:hover` is true while the pointer is anywhere over the card, so a sheet can lift it (`card:hover { transform: translateY(-4px); box-shadow: ... }`); the content moves with it. Widgets inside can be addressed with descendant selectors (`card .title`). The padding is the same on all four sides: `padding-left` plus the left border width (a layout group takes one number).
- `dss_card_end(ui: Ui)` — Close `dss_card_begin`.
- `dss_widget(ui: Ui, type_name: str, cls: str, label: str, wid: int, state: int) -> bool` — `dss_begin` then `dss_styled()`: True when the sheet styles this widget (then paint it with `dss_box_begin` .. `dss_box_end`).
- `dss_part(ui: Ui, type_name: str, cls: str, label: str, pid: int, state: int, x: int, y: int, w: int, h: int) -> bool` — A part of a widget (`type::part`, id `pid`, usually `ui.anim_id(wid, n)`) at a pixel rectangle: when the sheet styles it, its box is painted and True returned (close it with `dss_box_end`); else nothing is painted and the widget paints the part its own way.
- `dss_part_fx(ui: Ui, type_name: str, cls: str, label: str, pid: int, state: int, x: int, y: int, w: int, h: int) -> bool` — `dss_part` with the rectangle in 24.8 pixels.
- `dss_fit_w(ui: Ui, content_w: int, default_w: int) -> int` — Width of a styled widget: content plus the sheet's padding and border, at least the widget's own `default_w`, then the sheet's `width` / `min-width` / `max-width` (pixels).
- `dss_fit_h(ui: Ui, content_h: int, default_h: int) -> int` — Height of a styled widget, as `dss_fit_w`.
- `dss_size_or(ui: Ui, field: int, default_px: int) -> int` — A length field (`DSS_WIDTH`, `DSS_HEIGHT` ...) of the current style in pixels, or `default_px` when the sheet does not give it.
- `dss_color_or(fallback: int) -> int` — `color` of the current style, or `fallback` (the widget's own ink).
- `dss_font_or(ui: Ui, fallback: int) -> int` — The font of the current style's `font-size` / `font-weight`, or the widget's own `fallback` font when the sheet gives neither.
- `dss_bg_or(fallback: int) -> int` — The solid background of the current style (for a widget that paints a fill of its own, such as a progress chunk or a check mark), or `fallback` when the sheet gives none (transparent).
- `dss_text_in(ui: Ui, x: int, y: int, w: int, h: int, s: str, font: int, color: int, align: int) -> int` — One line of text in the pixel box, centred vertically; `align` 0 left, 1 centre, 2 right. Returns its width.
- `dss_content_text(ui: Ui, s: str, font: int, color: int, align: int) -> int` — `dss_text_in` in the content box of the last `dss_box_begin`.
- `dss_use(cs: int, state: int)` — Make the computed style `cs` (a handle from `dss_computed`) current without a motion row: `dss_styled`, `dss_get`, `dss_box_begin` .. `dss_box_end` then read it. For a part repeated many times in a frame (the check box of every row of a table): the caller resolves the style once per state and frame and paints each item with it, so an item costs no look-up at all. No transitions or animations (they need an id); `state` only decides whether the style's cursor applies (`DSS_HOVER`).

### `daomaiui.theme.style`

- `UiStyle.set_font(font_id: int, font_pt: int)` — Text font from the next frame on: id 0 is the built-in bitmap font, >= 1 a face registered with `dui_fonts_load_file`; `font_pt` is its size (TrueType: typographic points).
- `UiStyle.set_fonts_px(font_id: int, bold_id: int, body_pt: int)` — [ONO-0403] Body face, semibold face and the body size in points that are pixels at 100 % (the kit look's text sizes are given that way: 14 means 14 px at 100 %, as in CSS). From the next frame on.
- `UiStyle.shadow_copy(which: int) -> list[int]` — [ONO-0403] A copy of shadow preset `which`: 1 small, 2 modal, 3 popup, 4 tile hover, 5 toast, 6 knob (DUI_SHADOW_* in dui_ui).
- `UiStyle.set_dark()` — Apply the built-in dark palette.
- `UiStyle.set_light()` — Apply the built-in light palette.

### `daomaiui.theme.viewphone`

- `dui_viewphone_palette_light() -> ViewphonePalette` — The light ViewPhone palette.
- `dui_viewphone_palette_dark() -> ViewphonePalette` — The dark ViewPhone palette.
- `dui_viewphone_style(p: ViewphonePalette) -> UiStyle` — [ONO-0403] A complete `UiStyle` in the ViewPhone look from palette `p`: the classic fields mapped as PAINT_NOTES.md 7.3 says, every kit token copied, `kit_look` on. Fonts are not known here: install them with `style.set_fonts_px(regular_id, semibold_id, 14)` (or keep the built-in bitmap font).
- `dui_viewphone_light() -> UiStyle` — [ONO-0403] The light ViewPhone look as a complete `UiStyle`.
- `dui_viewphone_dark() -> UiStyle` — [ONO-0403] The dark ViewPhone look as a complete `UiStyle`.

### `daomaiui.theme.widgets`

- `dsh_label(ui: Ui, text: str, cls: str = "")` — `ui.label` (one line; a text with "\\n" stays stock). Type `label`.
- `dsh_button(ui: Ui, label: str, cls: str = "") -> bool` — `ui.button`. Type `button` (the kit's buttons share it).
- `dsh_small_button(ui: Ui, label: str, cls: str = "") -> bool` — `ui.small_button`. Type `small-button`.
- `dsh_text_button(ui: Ui, label: str, cls: str = "") -> bool` — `ui.text_button` (a link). Type `text-button`.
- `dsh_checkbox(ui: Ui, label: str, checked: bool, cls: str = "") -> bool` — `ui.checkbox`. Type `checkbox`, part `checkbox::indicator` (`:checked`).
- `dsh_radio(ui: Ui, label: str, current: int, value: int, cls: str = "") -> int` — `ui.radio`. Type `radio`, part `radio::indicator` (`:checked`).
- `dsh_collapsing(ui: Ui, label: str, cls: str = "") -> bool` — `ui.collapsing` (same open state, kept under the same id). Type `collapsing`, `:checked` and `:on` while open; `color` is the text and the chevron.
- `dsh_selectable(ui: Ui, label: str, selected: bool, cls: str = "") -> bool` — `ui.selectable` (as wide as the layout; rows touch). Type `selectable`, `:checked` while selected.
- `dsh_slider(ui: Ui, label: str, value: int, lo: int, hi: int, cls: str = "") -> int` — `ui.slider` (same keys and dragging; the label to the right). Type `slider`, parts `slider::groove`, `slider::fill`, `slider::handle`.
- `dsh_progress(ui: Ui, value: int, total: int, cls: str = "")` — `ui.progress` (no text when styled). Type `progress`, part `progress::chunk`.
- `dsh_separator(ui: Ui, cls: str = "")` — `ui.separator`. Type `separator`: its `height` (a row: `width`) and box; the default is the stock 1 px rule.
- `dsh_tooltip(ui: Ui, text: str, cls: str = "") -> bool` — `ui.tooltip`. Type `tooltip` (box, `color`, font, padding; painted above everything like the core's own).
- `dsh_tooltip_after(ui: Ui, text: str, delay_ms: int, cls: str = "") -> bool` — `ui.tooltip_after`. Type `tooltip`. The box appears where the core's would (near the pointer, kept on the surface).
- `dsh_text_edit(ui: Ui, label: str, text: str, cls: str = "") -> str` — `ui.text_edit` (same editing, keys and results). Type `text-edit` (`:hover :focus :disabled`; `width`, padding, font, `color`), parts `text-edit::selection` (`background`), `text-edit::caret` (`background`), `text-edit::placeholder` (`color`, with a hint).
- `dsh_text_edit_ex(ui: Ui, label: str, text: str, hint: str, lead_pt: int, cls: str = "") -> str` — `ui.text_edit_ex` (a hint, room for a leading icon). Type `text-edit`, as `dsh_text_edit`.
- `dsh_begin_popup(ui: Ui, name: str, cls: str = "") -> bool` — `ui.begin_popup`. Type `popup` (the panel: background, border, radius, shadow, opacity / transform / animation over the content; `padding-left` insets the content on every side). Close with `dsh_end_popup`.
- `dsh_end_popup(ui: Ui)` — Close `dsh_begin_popup` (or a styled combo list).
- `dsh_combo(ui: Ui, label: str, current: int, items: list[str], cls: str = "") -> int` — `ui.combo` (same keys, popup and result). Type `combo` (`:hover :pressed :focus :disabled`, `:on` / `:checked` while the list is open; `width`, padding, font, `color` of the value), part `combo::arrow` (`color` of the chevron), the list `combo::popup` (its panel) and `combo::item` (a row: `:hover`, `:checked` for the current item).
- `dsh_begin_scroll(ui: Ui, label: str, w_pt: int, h_pt: int, cls: str = "")` — `ui.begin_scroll` (the same area, offsets and input). Close with `dsh_end_scroll(ui, cls)`; its scroll bars are the parts `scroll-area::scroll-bar` (the track) and `scroll-area::scroll-bar::handle` (the thumb; `:hover`, `:pressed`).
- `dsh_end_scroll(ui: Ui, cls: str = "")` — `ui.end_scroll` with the bars painted by the sheet (see `dsh_begin_scroll`); the stock bars when no rule styles them.
- `dui_sheet(dark: bool = False) -> str` — A complete style sheet for the stock widgets of this module, light or `dark` (the palette of `dk_sheet_vars`); also `app-window` (the window background) and `toggle` (`dss_toggle`).
- `dui_all_sheets(dark: bool = False) -> str` — Every style sheet the toolkit ships, light or `dark`, in the order they are meant to be loaded: the core group (`dk_sheet`, `dcl_sheet`, `dui_sheet`), then `din_sheet`, `dvw_sheet`, `dct_sheet`, `ddl_sheet`, and last the core palette (`dk_sheet_vars`) again, so that the variables an application reads (`dss_var`, `dss_style_from_sheet`) or uses in a sheet of its own loaded afterwards are the palette of DESIGN.md 3.13. dss_clear() dss_load(dui_all_sheets(dark)) dss_load(my_sheet) # optional dss_style_from_sheet(ui) # ui.style follows the sheet

### `daomaiui.views.cells`

- `dvw_cell_text(ui: Ui, v: DvwView, s: str) -> str` — A text cell (left-aligned unless the column says otherwise), cut with "..." to fit. An editable cell returns the new text on the frame its in-place edit is committed, else `s`.
- `dvw_cell_number(ui: Ui, v: DvwView, s: str) -> str` — A number cell: the caller's formatted text, right-aligned. Editing works as for `dvw_cell_text` (the caller parses what comes back).
- `dvw_cell_check(ui: Ui, v: DvwView, on: bool) -> bool` — A check box cell; a click on the box or Space on the current cell toggles it. Returns the new value. [ONO-0477] Under a sheet: part `<type>::check` (`:checked`, `:hover` of its row, `:disabled`; `width` is its size, `color` the mark).
- `dvw_cell_progress(ui: Ui, v: DvwView, permille: int)` — A progress bar (0..1000) with its percentage.
- `dvw_cell_icon(ui: Ui, v: DvwView, text: str, color: int, image: int)` — An icon-mode item: a rounded square of `color` (or image `image` of the application's UiImages when > 0) over its label, cut to fit.

### `daomaiui.views.columns`

- `dvw_columns_select(cv: DvwColumns, level: int, item: int)` — Select `item` in column `level` from code, as a click there would: the selection of the deeper columns is dropped, column `level + 1` shows the children of `item`, and the item is scrolled into view by the next `dvw_columns_count` of that column. `level` may be at most `len(cv.path)` (the column right of the last selected item); other values, or a negative item, are ignored. Call it before `dvw_columns_begin` (at start, to show the second column) or after `dvw_columns_end`; `cv.changed` reports only the user's changes.
- `dvw_columns_set_path(cv: DvwColumns, path: list[int])` — Select a whole path from code: `path[L]` in column L (an empty list clears the selection; the path ends at its first negative entry). The deepest column is scrolled to its item; an entry beyond the items its column has is dropped, with what follows it, by `dvw_columns_count`.
- `dvw_columns_begin(ui: Ui, cv: DvwColumns, label: str, w_pt: int, h_pt: int, col_w_pt: int, row_h_pt: int, cls: str)` — Start a column view, columns `col_w_pt` wide. Then `while dvw_columns_level(ui, cv):` gives one column per level.
- `dvw_columns_level(ui: Ui, cv: DvwColumns) -> bool` — Next column: `cv.level` (0 .. len(cv.path)); its parent items are `cv.path[0 .. level - 1]`. Answer with `dvw_columns_count`.
- `dvw_columns_count(ui: Ui, cv: DvwColumns, n: int)` — How many items column `cv.level` has; then `dvw_columns_next`.
- `dvw_columns_next(ui: Ui, cv: DvwColumns) -> bool` — Next visible item of the column: `cv.item`, its rectangle in `cv.cell_x/y/w/h`. Answer with `dvw_columns_item`.
- `dvw_columns_item(ui: Ui, cv: DvwColumns, text: str, has_children: bool)` — Draw the next item in the active column and indicate whether it has children.
- `dvw_columns_end(ui: Ui, cv: DvwColumns)` — Finish the columns view and restore any active item clip.

### `daomaiui.views.edit_done_row`

- `dvw_edit_done_row(v: DvwView) -> int` — View row (table, list) or key (tree) of the edit committed this frame.

### `daomaiui.views.header`

- `dvw_header_add(h: DvwHeader, title: str, width_pt: int, kind: int) -> int` — Add a column; returns its logical index. Numbers are right-aligned, check boxes centred, everything else left-aligned.
- `dvw_header_count(h: DvwHeader) -> int` — Return the number of columns in the header.
- `dvw_header_set_width(h: DvwHeader, col: int, width_pt: int)` — Set the requested width of a column in logical points.
- `dvw_header_set_min_width(h: DvwHeader, col: int, min_pt: int)` — Set the minimum width of a column in logical points.
- `dvw_header_set_hidden(h: DvwHeader, col: int, hidden: bool)` — Set whether a column is hidden.
- `dvw_header_set_align(h: DvwHeader, col: int, align: int)` — Set the alignment of a column.
- `dvw_header_set_editable(h: DvwHeader, col: int, editable: bool)` — Set whether a column is editable.
- `dvw_header_set_sort(h: DvwHeader, col: int, direction: int)` — Show the sort indicator on `col` (-1 / DVW_SORT_NONE: none). Does not set `sort_changed` (that reports the user's clicks).
- `dvw_header_visual(h: DvwHeader, col: int) -> int` — Visual position of logical column `col` (hidden columns included).
- `dvw_header_move(h: DvwHeader, src: int, dst: int)` — Move the column at visual position `src` so that it ends at visual position `dst` (both over all columns, hidden ones included).
- `dvw_header_layout(ui: Ui, h: DvwHeader, view_w: int)` — Pixel layout of the visible columns for a view `view_w` pixels wide: `h.vis` (logical index per visual slot), `h.vx` (left edge from the start of the content), `h.vw` (width), `h.total_w`.
- `dvw_header(ui: Ui, h: DvwHeader, label: str, cls: str) -> bool` — A header on its own, as wide as the layout allows: resize, fit, reorder and sort as in a view. Returns `h.sort_changed`. Lay out the columns under it with `h.vis / vx / vw` (pixels from its left edge).

### `daomaiui.views.list`

- `dvw_list_sections(v: DvwView, starts: list[int])` — Sections of the list: the item index where each one starts, ascending (empty: no sections). Cheap to call every frame.
- `dvw_list_begin(ui: Ui, v: DvwView, label: str, count: int, w_pt: int, h_pt: int, row_h_pt: int, cls: str)` — Start a list of `count` items (`v.icon_mode`: a grid of icons through `ui.grid_begin`). Then `while dvw_list_next(ui, v):`.
- `dvw_list_next(ui: Ui, v: DvwView) -> bool` — Next visible entry: an item (`v.item`, the cell rectangle) or, with `v.is_section`, a section header (`v.section`; the last entry of a frame may be the sticky header, `v.is_sticky`).
- `dvw_list_section(ui: Ui, v: DvwView, title: str)` — Paint a section header (inside `dvw_list_next` when `v.is_section`).
- `dvw_list_end(ui: Ui, v: DvwView)` — Finish the list or icon layout for the frame.

### `daomaiui.views.model`

- `dvw_text_starts(text: str, prefix: str) -> bool` — `text` starts with `prefix`, ignoring case (type-ahead).
- `dvw_text_contains(text: str, part: str) -> bool` — `part` occurs in `text`, ignoring case (filters).

### `daomaiui.views.order`

- `dvw_order_reset(o: DvwOrder, count: int)` — Model order, nothing filtered out.
- `dvw_order_set_count(o: DvwOrder, count: int)` — The model grew or shrank: new items are appended (shown, unsorted: sort again if wanted), items at or past `count` are dropped.
- `dvw_order_count(o: DvwOrder) -> int` — Number of items shown.
- `dvw_order_model(o: DvwOrder, shown: int) -> int` — Model index of shown position `shown`.
- `dvw_order_shown(o: DvwOrder, model: int) -> int` — Shown position of model index `model`, -1 if filtered out.
- `dvw_order_unsort(o: DvwOrder)` — Back to model order (the filter stays).
- `dvw_order_sort_int(o: DvwOrder, keys: list[int], descending: bool)` — Stable sort by `keys[model]` (one int per model item).
- `dvw_order_sort_str(o: DvwOrder, keys: list[str], descending: bool, ignore_case: bool)` — Stable sort by `keys[model]` (code-point order; `ignore_case` folds letters first).
- `dvw_order_filter(o: DvwOrder, keep: list[int])` — Show only the model items with `keep[model] != 0` (sorted order kept).
- `dvw_order_filter_begin(o: DvwOrder)` — Filter by asking: `while dvw_order_filter_next(o): dvw_order_filter_keep(o, matches(o.item))`.
- `dvw_order_filter_next(o: DvwOrder) -> bool` — Advance to the next item for a filtering decision and apply results at the end.
- `dvw_order_filter_keep(o: DvwOrder, keep: bool)` — Record whether to keep the current filtering item.
- `dvw_order_sort_begin(o: DvwOrder, descending: bool)` — Sort with the caller's comparison (stable merge sort): `while dvw_order_sort_next(o): dvw_order_sort_answer(o, cmp(o.cmp_a, o.cmp_b))`, where cmp < 0 means model item `cmp_a` goes first, > 0 `cmp_b`, 0 keeps them in their present order.
- `dvw_order_sort_next(o: DvwOrder) -> bool` — Advance the incremental sort to its next comparison.
- `dvw_order_sort_answer(o: DvwOrder, cmp: int)` — The comparison of `o.cmp_a` with `o.cmp_b` (negative, 0, positive).

### `daomaiui.views.property_grid`

- `dvw_property_grid_begin(ui: Ui, v: DvwView, hdr: DvwHeader, label: str, w_pt: int, h_pt: int, cls: str)` — A two-column tree of names and editors. `hdr` has two columns (name, value); groups are nodes with children. Then the `dvw_tree_ask` loop, then `while dvw_property_grid_next(ui, v):` with `dvw_cell_text` for column 0 and a `dvw_prop_*` editor for column 1. A click on a value (or F2, or typing) edits text, numbers and colours in place.
- `dvw_property_grid_next(ui: Ui, v: DvwView) -> bool` — Advance to the next property-grid item and return whether one remains.
- `dvw_property_grid_end(ui: Ui, v: DvwView)` — Close the property-grid view.
- `dvw_color_text(c: int) -> str` — `#RRGGBB` (opaque) or `#AARRGGBB`.
- `dvw_parse_color(s: str, fallback: int) -> int` — `#RGB`, `#RRGGBB` or `#AARRGGBB` (the `#` optional, either case).
- `dvw_prop_text(ui: Ui, v: DvwView, s: str) -> str` — A text property; returns the new text when an edit is committed.
- `dvw_prop_int(ui: Ui, v: DvwView, n: int) -> int` — A whole-number property, edited as text; text that is not a number is ignored (the value stays).
- `dvw_prop_bool(ui: Ui, v: DvwView, on: bool) -> bool` — A yes / no property: a check box (click or Space).
- `dvw_prop_choice(ui: Ui, v: DvwView, current: int, items: list[str]) -> int` — One of `items`: the toolkit's combo box over the cell.
- `dvw_prop_color(ui: Ui, v: DvwView, c: int) -> int` — A colour property: a swatch and its hex text, edited as text.

### `daomaiui.views.seek`

- `dvw_seek(v: DvwView) -> bool` — Type-ahead: True while the view wants the text of row `v.seek_row` (a tree: node `v.seek_key`) to compare with what was typed; answer with `dvw_seek_text`. Only on the frames the user typed; each row is asked at most once, starting at the current row.
- `dvw_seek_text(v: DvwView, text: str)` — The text of `v.seek_row`; when it starts with what was typed (case ignored) that row becomes current and selected, and the search ends.

### `daomaiui.views.selection`

- `dvw_is_selected(v: DvwView, row: int, col: int) -> bool` — Whether view row `row`, logical column `col` is selected (a tree or a list: the row; `col` is ignored).
- `dvw_row_is_selected(v: DvwView, row: int) -> bool` — Whether any cell of view row `row` is selected.
- `dvw_selected_rows(v: DvwView) -> list[int]` — View rows with a selected cell, ascending (cost: rows x selection steps; call it when the selection changed, not every frame).
- `dvw_clear_selection(v: DvwView)` — Clear the selection and mark it changed.
- `dvw_select_all(v: DvwView)` — Select all available items when extended selection is enabled.
- `dvw_set_current(v: DvwView, row: int, col: int)` — Make view row `row` (and logical column `col`) the current item and select it alone; it is scrolled into view on the next layout.

### `daomaiui.views.sheet`

- `dvw_sheet(dark: bool = False) -> str` — A complete, light style sheet for the views of this module: `table`, `tree`, `list`, `property-grid`, `column-view`, their parts (`::header`, `::header-cell`, `::row`, `::cell`, `::branch`, `list::item`, `list::section`, `column-view::column`, `column-view::item`) and their states. Load it with `dss_load(dvw_sheet())`. The colours are variables (`--dvw-*`), so an application can load its own `:root` after it. `dark`: the same rules in dark colours.
- `dvw_sheet_dark() -> str` — The same sheet in dark colours: `dvw_sheet(True)` (kept for older callers).

### `daomaiui.views.table`

- `dvw_table_begin(ui: Ui, v: DvwView, hdr: DvwHeader, label: str, rows: int, w_pt: int, h_pt: int, row_h_pt: int, cls: str)` — Start a table of `rows` rows with the columns of `hdr`, `w_pt` x `h_pt` points (0: the width left / to the bottom of the surface), rows `row_h_pt` high (0: from the font). Handles the frame's input and the header; then `while dvw_table_next(ui, v):` yields the visible cells.
- `dvw_table_next(ui: Ui, v: DvwView) -> bool` — Next visible cell: `v.row` (view row), `v.col` (logical column), the rectangle `v.cell_x/y/w/h`, `v.cell_sel`, `v.cell_cur`. False when all are done.
- `dvw_table_end(ui: Ui, v: DvwView)` — Close the active table view.

### `daomaiui.views.tree`

- `dvw_tree_ask(v: DvwView) -> bool` — True while the tree wants the children of node `v.ask_key` (`DVW_ROOT` for the top level): give each with `dvw_tree_child`, in order. A node is asked once, when it is first opened (and again only after `dvw_tree_reset`). Call after `dvw_tree_begin`, until False.
- `dvw_tree_child(v: DvwView, key: int, has_children: bool)` — One child of `v.ask_key` (inside the `dvw_tree_ask` loop). `key` is the application's id of the node; `has_children` shows the expand arrow (a node that turns out to have none loses it when opened).
- `dvw_tree_reset(v: DvwView)` — Forget every node (the application changed its tree). The top level and the nodes that were open are asked for again by the next `dvw_tree_ask` loop; open, selected, current and checked nodes keep their state by key.
- `dvw_tree_find(v: DvwView, key: int) -> int` — Internal index of the node with `key`, -1 if not known (linear).
- `dvw_tree_expand(v: DvwView, key: int, is_open: bool)` — Open or close the node with `key` from code. [ONO-0479] A key the tree does not know yet (its parent was not asked for) is remembered as a pending expansion: the node opens when `dvw_tree_child` gives it, and its children are asked for in the same `dvw_tree_ask` loop. So a branch several levels deep opens in the first frame when its keys are expanded before the loop (at start: right after creating the view), as far as the data source answers in that loop. Closing a pending key forgets it.
- `dvw_tree_expand_keys(v: DvwView, keys: list[int])` — [ONO-0479] `dvw_tree_expand(v, key, True)` for each key, known or pending (a path from the top: `[1, 13]` opens node 1 and its child 13).
- `dvw_tree_pending(v: DvwView, key: int) -> bool` — [ONO-0479] True when `key` is not known yet and waits to be opened.
- `dvw_tree_is_open(v: DvwView, key: int) -> bool` — Return whether the node with this key is open.
- `dvw_tree_check(v: DvwView, key: int) -> int` — Check state of the node with `key`: 0 off, 1 partial, 2 on.
- `dvw_tree_set_check(v: DvwView, key: int, state: int)` — Set a node's check state (0 / 2); its branch and parents follow.
- `dvw_tree_is_selected(v: DvwView, key: int) -> bool` — Return whether the node with this key is selected.
- `dvw_tree_selected_keys(v: DvwView) -> list[int]` — Return the keys of selected nodes.
- `dvw_tree_current_key(v: DvwView) -> int` — Key of the current node, DVW_ROOT when there is none.
- `dvw_tree_visible_count(v: DvwView) -> int` — Return how many nodes are visible in the tree.
- `dvw_tree_begin(ui: Ui, v: DvwView, hdr: DvwHeader, label: str, w_pt: int, h_pt: int, row_h_pt: int, cls: str)` — Start a tree; logical column 0 of `hdr` holds the tree (a tree with no other columns: one column, `hdr.visible = False`). Then the `dvw_tree_ask` loop, then `while dvw_tree_next(ui, v):`.
- `dvw_tree_next(ui: Ui, v: DvwView) -> bool` — Next visible cell of the tree: `v.key` (the node), `v.depth`, `v.row` (visible row), `v.col`. The first column's rectangle starts after the indentation, arrow and check box.
- `dvw_tree_end(ui: Ui, v: DvwView)` — Close the active tree view.

### `daomaiui.widgets.avatar`

- `dcl_initials(name: str) -> str` — The initials of a name: the first letter of the first and of the last word, upper-cased when ASCII ("Ada Lovelace" gives "AL").
- `dcl_avatar(ui: Ui, name: str, size_pt: int, image: int, presence: int, cls: str = "") -> int` — A round avatar `size_pt` across: the picture `image` (an id of the application's UiImages; 0 for none), else the initials of `name` in white on a colour derived from the name (the same name always gives the same colour). `presence` DCL_PRESENCE_* adds a status dot at the lower right. Returns the colour used for the background (0 with an image).

### `daomaiui.widgets.breadcrumb`

- `dcl_breadcrumb_hidden_first(ui: Ui, label: str) -> int` — After `dcl_breadcrumb(ui, label, ...)`: the first item that was collapsed into the "..." part (-1 when none).
- `dcl_breadcrumb_hidden_last(ui: Ui, label: str) -> int` — Return the last hidden segment index for the breadcrumb, or `-1`.
- `dcl_breadcrumb(ui: Ui, label: str, items: list[str], cls: str = "") -> int` — A path of clickable levels separated by chevrons (Home > Projects > Tigr). When the width left cannot hold them all, the middle ones collapse into one "..." part, keeping the first item and as many of the last as fit. Returns the index of the item clicked on this frame, DCL_CRUMB_MORE when the "..." part was (the collapsed range is `dcl_breadcrumb_hidden_first` .. `_last`), else -1. The last item is the current one and is drawn bold.

### `daomaiui.widgets.button_box`

- `dcl_button_box(ui: Ui, label: str, mask: int, default_btn: int, order: int, cls: str = "") -> int` — A dialog's standard buttons (QDialogButtonBox): `mask` is a bit set of DCL_BB_* (OK, Cancel, Yes, No, Apply, Close, Save, Discard, Help, Retry), right-aligned in the width left. `default_btn` (one DCL_BB_* bit, or 0) gets the default ring and answers Enter while nothing else has focus; Escape answers the rejecting button (Cancel, else Close, else No) while nothing has focus. `order` DCL_ORDER_WINDOWS (OK Cancel ... Help) or DCL_ORDER_MAC (Help ... Discard Cancel OK). Returns the DCL_BB_* bit of the button that fired on this frame, else 0.

### `daomaiui.widgets.button_group`

- `dcl_button_group_row(ui: Ui, label: str, current: int, items: list[str], cls: str = "") -> int` — A row of exclusive checkable buttons (Qt's QButtonGroup with exclusive buttons): one button is checked, a click checks another, Left / Right with focus move the check (and the focus) one button on. All buttons are as wide as the widest text. Returns the checked index.
- `dcl_button_group_column(ui: Ui, label: str, current: int, items: list[str], cls: str = "") -> int` — `dcl_button_group_row` stacked top to bottom (Up / Down move the check).

### `daomaiui.widgets.color_swatch`

- `dcl_color_swatch(ui: Ui, label: str, color: int, size_pt: int, selected: bool, cls: str = "") -> bool` — A colour chip (0xAARRGGBB; a translucent colour shows over a checkerboard) of `size_pt`: a border, an accent ring while `selected` or hovered. True on the frame it is clicked.

### `daomaiui.widgets.command_link`

- `dcl_command_link(ui: Ui, title: str, desc: str, cls: str = "") -> bool` — A command link: a title line, a description under it and an arrow at the left; the whole row is the button. Takes the width left in the layout (or `ui.set_next_width`). True on the frame it is clicked.

### `daomaiui.widgets.dial`

- `dcl_dial(ui: Ui, label: str, value: int, lo: int, hi: int, step: int, opts: int, notches: int, size_pt: int, cls: str = "") -> int` — A rotary knob over `lo..hi`: drag round the centre (the value follows the pointer's angle), or with focus Left/Down and Right/Up by `step`, PageUp/PageDown by ten steps, Home/End; the wheel turns it while hovered. The sweep is 270 degrees with the gap at the bottom; DCL_DIAL_WRAP makes it a full circle starting at the top where `hi` wraps back to `lo` (a compass); `notches` marks are painted round the outside (0: none). DCL_DIAL_VALUE writes the value in the middle. Returns the value.

### `daomaiui.widgets.divider_label`

- `dcl_divider_label(ui: Ui, text: str, align: int, cls: str = "") -> int` — A horizontal line across the width left with a caption in it (DCL_ALIGN_LEFT, _CENTER, _RIGHT). Returns the width.

### `daomaiui.widgets.elide`

- `dcl_elide_text(s: str, font: int, max_w: int, mode: int) -> str` — `s` shortened to fit `max_w` pixels with "..." where characters were taken out: at the start (DCL_ELIDE_LEFT), the middle or the end.
- `dcl_label_elide(ui: Ui, text: str, mode: int, color: int, cls: str = "") -> bool` — One line of text that is shortened with "..." when it does not fit the width left in the layout (or `ui.set_next_width`): DCL_ELIDE_LEFT keeps the end (file paths), _MIDDLE both ends, _RIGHT the start. `color` 0 is the text colour. The full text is the tooltip of an elided label. Returns True when it was elided.

### `daomaiui.widgets.fab`

- `dcl_fab(ui: Ui, label: str, icon: int, cls: str = "") -> bool` — A floating action button: a round accent button with a shadow (it lifts on hover). With a visible `label` it is an extended pill with the text beside the icon. True on the frame it is clicked.

### `daomaiui.widgets.gauge`

- `dcl_gauge(ui: Ui, label: str, value: int, lo: int, hi: int, size_pt: int, zones: list[int], unit: str, cls: str = "") -> int` — An arc gauge `size_pt` across: a 270 degree scale from `lo` to `hi` (clamped), coloured zones (`zones` holds three ints per zone: from, to, colour; data colours chosen by the caller, e.g. green / amber / red), a needle that glides to the value and the value with `unit` under the hub. Returns the value shown (clamped).

### `daomaiui.widgets.icon_toggle`

- `dcl_icon_toggle(ui: Ui, label: str, icon_off: int, icon_on: int, on: bool, cls: str = "") -> bool` — An icon-only toggle (a heart, a star, a bell): square, `icon_off` while off and `icon_on` in the accent colour while on. `label` is its id (and its accessible name). Pass the state, store the result.

### `daomaiui.widgets.icon`

- `dcl_icon(ui: Ui, kind: int, cx: int, cy: int, size: int, color: int)` — An icon centred on (cx, cy), `size` across, all 24.8: dui_kit's DK_ICON_* below 20, the DCL_ICON_* below.

### `daomaiui.widgets.immediate_button`

- `Button.interact(mouse_x, mouse_y, mouse_down)` — Call once per frame from the draw loop. Returns this frame's `Response`. Click semantics (matching egui's `Response::clicked()`): a click requires the press to have STARTED while hovering this widget, and completes only on the release frame if the pointer is STILL over the widget then. Pressing elsewhere and dragging onto the widget does not count; pressing on the widget and dragging off before releasing cancels the click (both proven by the test cases below).

### `daomaiui.widgets.key_cap`

- `dcl_key_cap(ui: Ui, combo: str, cls: str = "") -> int` — A keyboard shortcut drawn as keys: "Ctrl + K" gives two caps with a plus between. Not interactive. Returns the number of keys.

### `daomaiui.widgets.lcd_number`

- `dcl_lcd_number(ui: Ui, text: str, height_pt: int, color: int, cls: str = "") -> int` — Seven-segment digits like an LCD, `height_pt` high. `text` may hold the digits, `-` for a sign, `.` for a decimal point, `:` for a clock, a space and the letters A b C d E F H L o P r u (as Qt's QLCDNumber); unlit segments are shown faint. `color` 0 is the accent. Returns the width in pixels.

### `daomaiui.widgets.link`

- `dcl_link(ui: Ui, text: str, visited: bool, cls: str = "") -> bool` — A hyperlink: accent text (the visited colour when `visited`), an underline while hovered or focused, the hand cursor. True on the frame it is clicked (Enter or Space with focus too).

### `daomaiui.widgets.pagination`

- `dcl_pagination(ui: Ui, label: str, page: int, pages: int, cls: str = "") -> int` — Page navigation for `pages` pages (1-based `page`): first and previous buttons, the page numbers (the first, the last, and the current one with one on each side; "..." stands for a gap longer than one page), next and last. The buttons that cannot act are disabled. Left / Right while a page button has focus change the page and keep the focus on it. Returns the page (clamped to 1..pages).

### `daomaiui.widgets.progress_ex`

- `dcl_progress_ex(ui: Ui, label: str, permille: int, opts: int, text: str, warn_at: int, danger_at: int, cls: str = "") -> int` — A progress bar of `permille` (0..1000). DCL_PG_VERTICAL fills from the bottom, DCL_PG_SEGMENTED is a row of blocks, DCL_PG_TEXT writes `text` (or the percentage when it is empty) inside, DCL_PG_THRESHOLD colours the fill by value (ok below `warn_at`, warning from it, danger from `danger_at`: a disk usage bar), DCL_PG_INDETERMINATE is a stripe that runs along while the amount is unknown (it asks for frames while shown). The fill glides to a new value. Width `slider_w_pt` (120 pt tall vertical) unless `set_next_width`. Returns the value shown, permille.

### `daomaiui.widgets.progress_ring`

- `dcl_progress_ring(ui: Ui, label: str, permille: int, size_pt: int, indeterminate: bool, cls: str = "") -> int` — A circular progress indicator `size_pt` across: a track ring, the arc from the top clockwise for `permille` (0..1000) and, from 40 pt up, the percentage in the middle. `indeterminate`: a growing and shrinking arc that turns (asks for frames while shown). Returns the value shown.

### `daomaiui.widgets.push_button`

- `dcl_push_button(ui: Ui, label: str, opts: int, checked: bool, cls: str = "") -> int` — A push button: `control_h_pt` high, as wide as its text (or `ui.set_next_width`). `opts` is a bit set of DCL_BTN_*. Returns a bit set: DCL_R_CLICK on the frame it fires (a click, Space/Enter with focus, or Enter anywhere while nothing else has focus for DCL_BTN_DEFAULT), DCL_R_MENU instead of it for DCL_BTN_MENU (open your popup under `ui.last`; Down with focus does it too), DCL_R_CHECKED = the checked state after the call for DCL_BTN_CHECKABLE (pass the previous one in).

### `daomaiui.widgets.range`

- `dcl_range_pack(lo_val: int, hi_val: int) -> int` — The two ends of a range slider as one int (values within +-2^30; what `dcl_range_slider` takes and returns): `dcl_range_lo` / `dcl_range_hi` unpack it.
- `dcl_range_lo(packed: int) -> int` — Extract the lower bound from a packed range value.
- `dcl_range_hi(packed: int) -> int` — Extract the upper bound from a packed range value.
- `dcl_range_slider(ui: Ui, label: str, packed: int, lo: int, hi: int, min_gap: int, step: int, opts: int, tick_every: int, cls: str = "") -> int` — A slider with two handles over `lo..hi`; the handles cannot cross and stay `min_gap` units apart. Takes and returns the two values packed by `dcl_range_pack` (unpack with `dcl_range_lo` / `dcl_range_hi`). Drag a handle, press on the track to move the nearer one there, or with focus on a handle: Left/Down, Right/Up by `step`, Home/End to the limit. Options DCL_SL_VERTICAL / _TICKS / _LABELS / _BUBBLE as `dcl_slider_ex`.

### `daomaiui.widgets.rating`

- `dcl_rating(ui: Ui, label: str, value: int, stars: int, half: bool, cls: str = "") -> int` — A star rating. `value` counts steps: whole stars, or (with `half`) half stars, so 0 .. `stars` or 0 .. 2 x `stars`. Hovering previews the value under the pointer, a click sets it (a click on the value already set clears it), Left/Right with focus step, Home clears, End is the maximum. Returns the value.

### `daomaiui.widgets.rich_label`

- `dcl_rich_label(ui: Ui, markup: str, cls: str = "") -> int` — Wrapped text with a small markup: `<b>bold</b>`, `<i>italic</i>`, `<c=RRGGBB>coloured</c>`, `<a>link</a>`, `<br>` for a line break, and `&lt; &gt; &amp;` for the characters of the markup. The width is what is left in the layout (or `ui.set_next_width`). Links are underlined, brighter when hovered, Tab stops, and the hand cursor shows over them. Returns the index (0, 1, ... in order of appearance) of the link clicked on this frame, else -1.

### `daomaiui.widgets.scroll_bar`

- `dcl_scroll_bar(ui: Ui, label: str, offset: int, content: int, view: int, line: int, opts: int, cls: str = "") -> int` — A stand-alone scroll bar. `offset` is how far the content is scrolled (0 .. content - view), `content` / `view` the extents of the content and of what is visible (the thumb is the visible fraction, at least 20 pt long). Drag the thumb; press the track beside it for one `view` page towards the pointer; the optional arrow buttons (DCL_SB_ARROWS) and the keys (Up/Left, Down/Right) move by `line`, PageUp/PageDown by a page, Home/End to the ends; held parts repeat; the wheel scrolls while hovered. DCL_SB_VERTICAL: vertical (160 pt long unless `set_next_width`), otherwise horizontal over the width left. Returns the offset.

### `daomaiui.widgets.sheet`

- `dcl_sheet(dark: bool = False) -> str` — A complete style sheet for the controls (types in docs/css_types_core.md), light or `dark`, on the palette of `dk_sheet_vars`.

### `daomaiui.widgets.skeleton`

- `dcl_skeleton(ui: Ui, width_pt: int, height_pt: int, radius_pt: int, cls: str = "") -> int` — A placeholder block shown while content loads: a quiet rounded rectangle (a circle when it is square and the radius is large). Static. `width_pt` 0 takes the width left.
- `dcl_skeleton_text(ui: Ui, lines: int, width_pt: int, cls: str = "") -> int` — `lines` skeleton text lines; the last one is shorter.

### `daomaiui.widgets.slider`

- `dcl_slider_ex(ui: Ui, label: str, value: int, lo: int, hi: int, step: int, page: int, opts: int, tick_every: int, cls: str = "") -> int` — A slider over `lo..hi` (inclusive), horizontal or (DCL_SL_VERTICAL; `lo` at the bottom) vertical, with tick marks every `tick_every` units (DCL_SL_TICKS), numbers under them (DCL_SL_LABELS) and a value bubble while the knob is dragged (DCL_SL_BUBBLE). Drag the knob; a press on the track beside the knob moves it one `page` towards the pointer; with focus Left/Down and Right/Up step by `step`, PageDown/PageUp by `page`, Home/End jump to the ends; the wheel steps while hovered. Length `style.slider_w_pt` (160 pt vertical) unless `set_next_width`. Returns the value; `ui.last.changed`, `ui.last` = the whole control.

### `daomaiui.widgets.sparkline`

- `dcl_sparkline(ui: Ui, values: list[int], width_pt: int, height_pt: int, kind: int, color: int, cls: str = "") -> int` — A tiny chart of `values`, scaled between their smallest and largest: DCL_SPARK_LINE (the last point marked), _AREA (the line over a faint fill) or _BARS (bars from zero or the minimum). `color` 0 is the accent. `width_pt` 0 takes the width left. Returns the number of values.

### `daomaiui.widgets.split_button`

- `dcl_split_button(ui: Ui, label: str, icon: int, primary: bool, cls: str = "") -> int` — A split button: the main action and an arrow part that opens a menu. Returns DCL_R_CLICK for the main part, DCL_R_MENU for the arrow part (Down with focus too), 0 otherwise; `ui.last` is the whole button.

### `daomaiui.widgets.status_light`

- `dcl_status_light(ui: Ui, state: int, text: str, cls: str = "") -> int` — A round indicator lamp (DCL_LIGHT_OFF, _OK, _WARN, _ERROR, _BUSY) with a glow and a highlight, and `text` to its right. BUSY pulses and asks for frames while it is shown; the others are static. Returns `state`.

### `daomaiui.widgets.tool_button`

- `dcl_tool_button(ui: Ui, label: str, icon: int, opts: int, checked: bool, cls: str = "") -> int` — A tool button: an icon (DK_ICON_* / DCL_ICON_*), optionally with the text of `label` beside it or under it (`opts & 3`: DCL_TB_ICON_ONLY, _TEXT_BESIDE, _TEXT_UNDER, _TEXT_ONLY), an arrow glyph (DCL_TB_ARROW), a checkable state (DCL_TB_CHECKABLE), the face only on hover (DCL_TB_AUTORAISE) and a separate popup part (DCL_TB_MENU: its click is DCL_R_MENU in the result). Result bits as `dcl_push_button`.


### `daomaiui.text.font_registry` (multi-font families)

- `dui_fonts_load_file(path: str) -> int` / `dui_fonts_load_bytes(data: list[int]) -> int` — register a TrueType face; returns its face id (1..16) or 0.
- `dui_font_family(name: str) -> int` — family id for `name` (created empty if new). Predefined: `DUI_FAMILY_PROPORTIONAL`, `DUI_FAMILY_MONOSPACE`, `DUI_FAMILY_ICON`.
- `dui_font_family_add(family_id: int, font_id: int) -> bool` — append a face to a family's fallback chain (priority order).
- `dui_font_family_add_file(family_id: int, path: str) -> int` — load and append in one call (missing file → 0, skipped).
- `dui_font_family_add_bytes(family_id: int, data: list[int]) -> int` — register bytes and append (how an add-on font module joins a family).
- `dui_font_family_pick(family_id: int, cp: int) -> int` — the face chosen for a code point.
- `dui_font_family_handle(family_id: int, size_px: int) -> int` / `dui_font_family_select(family_id: int, font_pt: int, scale_permille: int) -> int` — a text handle selecting a family; accepted by every `dui_text_*` metric and `paint_text`, resolving fallback per code point.
- `dui_font_family_len`, `dui_font_family_at`, `dui_font_family_by_name`, `dui_font_family_name`, `dui_font_family_count`, `dui_font_is_family` — inspection.

### `daomaiui.kit.icon_font`

- `dui_icon_font_load(path: str) -> int` — load an icon .ttf (e.g. `resources/lucide.ttf`); joins the Icon and Proportional families. Also `dui_icon_font_load_bytes`, `dui_icon_font_id`, `dui_icon_font_loaded`.
- `dui_icon_glyph(ui: Ui, cp: int, cx: int, cy: int, size: int, color: int) -> bool` — paint an icon-font glyph centred on pixel (cx, cy). `dui_icon_name(ui, name, ...)` by Lucide name; `dui_icon_glyph_fx(...)` in 24.8 coordinates.
- `dui_icon_resolve_cp(kind: int) -> int` / `dui_icon_dk_to_lucide(kind: int) -> int` — map `DK_ICON_*` ids (and pass raw PUA code points through) to Lucide code points.

### `daomaiui.kit.icons_lucide`

- `dui_lucide_cp(name: str) -> int` — Lucide glyph name (kebab case) → PUA code point, or 0. `dui_lucide_count() -> int`. Constants `DUI_LIC_*` (e.g. `DUI_LIC_CROWN`) mirror the app's icon list.

### `daomaiui.render.images_png`

- `dui_image_load_png(images: UiImages, path: str) -> int` — decode a PNG file (via `tigr-image`) and register it in the image store; returns the image id (>= 1) or 0.
- `dui_image_load_png_bytes(images: UiImages, data: list[int]) -> int` — the same from raw bytes. `dui_image_register_png(images, img)` registers an already-decoded `PngImage`.

## Module map

See [MODULE_MAP.md](MODULE_MAP.md) for source ownership, public API signatures and import/dependency edges.


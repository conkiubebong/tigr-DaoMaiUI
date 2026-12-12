# DaoMaiUI bundled fonts and drop-in slots

DaoMaiUI owns the multi-font **mechanism** (named families + per-code-point
fallback chain, see `daomaiui/text/font_registry.tg`). It bundles the small
scripts; large scripts (CJK) are separate installable font modules. Every font
here is OFL or ISC; keep each font's license file beside it.

## Bundled now

| File | Script coverage | License |
| --- | --- | --- |
| `../lucide.ttf` | Lucide icon glyphs (PUA U+E0xx..U+E5xx) | ISC (`../LICENSE-lucide`) |

## Drop-in slots (coordinator to supply the .ttf — do NOT fake these)

Place the file here, add its license file, and the app's font setup picks it up
with `dui_font_family_add_file(DUI_FAMILY_PROPORTIONAL, path)` (missing files are
skipped, so the kit still runs without them).

| Expected file | Script(s) | Where it plugs in | Source (OFL) |
| --- | --- | --- | --- |
| `be-vietnam-pro-regular.ttf` (or `noto-sans-regular.ttf`) | Latin + Vietnamese + Portuguese (Latin Extended) | Proportional[0] (primary body face) | Be Vietnam Pro / Noto Sans |
| `be-vietnam-pro-semibold.ttf` | Latin/vi/pt semibold | register as a separate face for `style.font_bold_id` / a "ProportionalBold" family | Be Vietnam Pro |
| `noto-sans-thai-regular.ttf` | Thai | Proportional fallback (after Latin) | Noto Sans Thai |
| `noto-emoji-regular.ttf` (or an emoji subset) | Emoji | Proportional fallback (after Thai) | Noto Emoji |
| `noto-sans-mono-regular.ttf` | Latin monospace | Monospace[0] | Noto Sans Mono |

The Lucide icon font is appended to the Proportional chain automatically by
`dui_icon_font_load`, so icon code points mixed into a text run resolve even
without the other drop-ins.

## CJK is a SEPARATE module (do not bundle here)

Noto Sans CJK is ~10-16 MB per weight; bundling it would bloat the core kit.
Ship it as an add-on font module (e.g. `tigr-fonts-noto-cjk`) that an app
installs only when it needs Chinese / Japanese / Korean. The add-on registers
its face into a DaoMaiUI family **at runtime through the public API**, so the
fallback chain behaves identically whether a face lives in the core kit or in an
add-on:

```tigr
from daomaiui.text.font_registry import dui_font_family, dui_font_family_add_bytes
# the add-on module exposes its font bytes:
from noto_cjk import noto_sans_cjk_bytes

fam = dui_font_family("Proportional")
dui_font_family_add_bytes(fam, noto_sans_cjk_bytes())   # appended as a fallback
```

## Building the default Proportional chain in an app

```tigr
from daomaiui.text.font_registry import dui_font_family, dui_font_family_add_file
from daomaiui.kit.icon_font import dui_icon_font_load

res = "modules/tigr-daomaiui/daomaiui/resources/"
prop = dui_font_family("Proportional")
dui_font_family_add_file(prop, res + "fonts/be-vietnam-pro-regular.ttf")  # Latin+vi+pt
dui_font_family_add_file(prop, res + "fonts/noto-sans-thai-regular.ttf")  # Thai
dui_font_family_add_file(prop, res + "fonts/noto-emoji-regular.ttf")      # emoji
dui_icon_font_load(res + "lucide.ttf")                                    # icons (also joins Proportional)
# CJK (optional add-on): dui_font_family_add_bytes(prop, noto_sans_cjk_bytes())
```

Each `..._add_file` that finds no file returns 0 and is skipped, so an app ships
only the scripts it needs.

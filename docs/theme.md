# Loom's Sunset Red theme

| Color | Role | Hex | Use in `/loom` |
| --- | --- | --- | --- |
| Crimson Red | Primary | `#E72C2C` | Start of the Loom wordmark |
| Vibrant Red | Accent | `#F52E28` | Clickable command links |
| Scarlet | Secondary | `#E7422C` | Section headings |
| Sunset Orange | Highlight | `#E88C30` | End of the wordmark, CPU and plugin timing bars, active TPS |
| Soft Blush | Secondary text | `#FEDCDC` | Labels, separators and hints |
| Warm White | Primary text | `#FFF8F5` | Values and descriptions |

## Recommended gradient

Blend Crimson Red (`#E72C2C`) into Sunset Orange (`#E88C30`) from left to right.
The four letters of **ʟᴏᴏᴍ** sample this gradient at equal intervals.

```css
linear-gradient(90deg, #E72C2C, #E88C30)
```

Keep the standard green, yellow, gold and red indicators for health, warnings,
strict plugin routing and failures so their meanings stay consistent across reports.

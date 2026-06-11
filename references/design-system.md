# Reference · Design system per client

How to set up and maintain a brand-consistent design system for each Power BI client engagement.

## Why a design system matters

A report without a design system looks like "IT built this." A report with a design system looks like "a professional delivered this." The difference is 30 minutes of setup that saves hours of rework.

Benefits:
- Every new visual inherits brand colors automatically
- No more "can you make the blue a bit darker?" in UAT
- Consistency across pages without manual effort
- Theme JSON is version-controllable and reusable

## The 7-color system

Power BI uses an ordered array of data colors. The first color in the array is the default for the first data series, the second for the second, and so on.

| Slot | Role | Guidance |
|---|---|---|
| Color 1 | **Primary** — first series, main KPI, primary accent | Client's primary brand color |
| Color 2 | **Secondary** — second series, supporting elements | Client's secondary brand color |
| Color 3 | **Accent** — highlights, alerts, call-to-action | A contrasting warm or bright tone |
| Color 4 | **Extended 1** — third series in multi-series charts | Complementary to 1-3 |
| Color 5 | **Extended 2** — fourth series | Should work in the same palette |
| Color 6 | **Extended 3** — fifth series | Distinct enough from 1-5 at a glance |
| Color 7 | **Extended 4** — sixth series and beyond | Final palette extension |

### Rules
- Maximum 7 colors per visual. If you need more, redesign the visual.
- Test all 7 colors together in a stacked bar chart — they must be distinguishable.
- Check contrast ratios for accessibility (WCAG AA: 4.5:1 for text, 3:1 for large elements).
- Never use pure red (#FF0000) or pure green (#00FF00) — they're ugly and inaccessible.

## Font strategy

| Element | Recommendation |
|---|---|
| **Title font** | Client's brand font if available. Otherwise: Segoe UI Semibold, DIN, or Inter. |
| **Body font** | Same family, regular weight. Or Segoe UI for maximum compatibility. |
| **KPI numbers** | Same family, bold or semibold. Large size (28-40pt for hero metrics). |

### Rules
- Stick to 1-2 font families maximum
- If the client's brand font isn't available in Power BI, find the closest match
- Segoe UI is the safest default — it renders identically on every Windows machine and in the Service
- Custom fonts work in Desktop but may not render in the Service or embedded — test before committing

## theme.json structure

A valid Power BI theme file:

```json
{
  "name": "Client Name Theme",
  "dataColors": [
    "#1A73E8",
    "#34A853",
    "#FBBC04",
    "#EA4335",
    "#5F6368",
    "#137333",
    "#A142F4"
  ],
  "background": "#FFFFFF",
  "foreground": "#202124",
  "tableAccent": "#1A73E8",
  "maximum": "#EA4335",
  "center": "#FBBC04",
  "minimum": "#34A853",
  "good": "#34A853",
  "neutral": "#FBBC04",
  "bad": "#EA4335",
  "visualStyles": {
    "*": {
      "*": {
        "general": [{
          "responsive": true
        }],
        "title": [{
          "fontFamily": "Segoe UI Semibold",
          "fontSize": 12,
          "fontColor": { "solid": { "color": "#202124" } }
        }],
        "labels": [{
          "fontFamily": "Segoe UI",
          "fontSize": 10,
          "fontColor": { "solid": { "color": "#5F6368" } }
        }]
      }
    }
  }
}
```

### Key properties

| Property | What it controls |
|---|---|
| `dataColors` | The 7-color array for data series |
| `background` | Default page background |
| `foreground` | Default text color |
| `tableAccent` | Table/matrix header highlight color |
| `maximum` / `center` / `minimum` | Conditional formatting gradient endpoints |
| `good` / `neutral` / `bad` | Semantic colors for KPI indicators |
| `visualStyles` | Default formatting for all visuals (fonts, sizes, responsiveness) |

### Loading the theme

1. In Power BI Desktop: **View → Themes → Browse for themes**
2. Select your `theme.json` file
3. All new visuals inherit the theme automatically
4. Existing visuals keep their current formatting (reset manually if needed)
5. To update: edit `theme.json` → reload via View → Themes → Browse

## brand-guide.md structure

The `brand-guide.md` file in `02_Design_System/` captures the design system in human-readable format:

```markdown
## Colors
| Role | Hex | Usage |
|---|---|---|
| Primary | #1A73E8 | Main accent, first data series, buttons |
| Secondary | #34A853 | Supporting elements, second series |
| Accent | #FBBC04 | Highlights, alerts, CTAs |
| ... | ... | ... |

## Fonts
- Title: Segoe UI Semibold · 12pt
- Body: Segoe UI · 10pt
- KPI: Segoe UI Bold · 32pt

## Logo
- Path: _Attachments/{client}-logo.png
- Minimum size: 120x40px
- Placement: top-left corner of first page

## Layout rules
- Page size: 16:9 (1280x720) for presentations, custom for embedded
- Margins: 16px on all sides
- Grid: 12-column grid (each column ~100px at 1280 width)
- Visual spacing: 8px minimum between elements

## Don'ts
- Don't use 3D effects
- Don't use gradients in data visuals
- Don't use more than 7 colors per visual
- Don't use background images behind data
- Don't use WordArt-style text formatting
```

## Conditional formatting palette

Beyond the 7 data colors, define semantic colors for conditional formatting:

| Purpose | Recommended |
|---|---|
| Positive / good | Green — `#34A853` or client's success color |
| Warning / neutral | Amber — `#FBBC04` or client's warning color |
| Negative / bad | Red — `#EA4335` or client's alert color |
| Background highlight | Light tint of primary — `#E8F0FE` |
| Null / no data | Light grey — `#F1F3F4` |

These are set in the `good` / `neutral` / `bad` properties of `theme.json` and reused across all conditional formatting rules in the report.

## Dark mode considerations

If the client needs a dark-background version:
- Swap `background` and `foreground` in theme.json
- Use lighter tints of the 7 data colors (increase luminance by 20-30%)
- White or light grey for text: `#E8EAED`
- Dark background: `#1E1E1E` or `#202124`
- Create a separate `theme-dark.json` — don't try to make one theme work for both

## Checklist before starting build

- [ ] 7 hex colors confirmed with client
- [ ] Primary + body fonts selected
- [ ] Logo file received and sized
- [ ] theme.json created and tested in Power BI Desktop
- [ ] Page dimensions agreed (16:9 / custom)
- [ ] Conditional formatting palette defined
- [ ] brand-guide.md completed and saved in `02_Design_System/`

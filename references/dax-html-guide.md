# Reference · DAX + HTML visual guide

Correct patterns for DAX measures, HTML visuals in Power BI, and common pitfalls.

## DAX documentation pattern

Every non-trivial DAX measure should be logged in `03_Build/dax-log.md` with this structure:

```markdown
### {Measure Name}
- **Purpose**: what it calculates, in plain English
- **Used on**: which pages / visuals reference it
- **Dependencies**: which other measures or columns it references

​```dax
{Measure Name} =
VAR _result = ...
RETURN _result
​```

- **Rationale**: why this approach over alternatives
- **Edge cases**: what happens with blanks, zeros, or filters
```

This is not for every `SUM()`. It's for measures where the logic is complex enough that future-you (or the client's team) would need to think twice.

## DAX best practices (opinionated)

### Naming conventions

| Type | Convention | Example |
|---|---|---|
| Measure | PascalCase, descriptive | `TotalRevenue`, `AvgOrderValue`, `YoYGrowthPct` |
| Calculated column | PascalCase with prefix | `_SortOrder`, `_IsActive` |
| Variable | Prefix with underscore | `_result`, `_previousYear`, `_filteredTable` |
| Measure table | Dedicated table | `_Measures` (no data rows, just measures) |

### Structure

```dax
// Good: use variables for readability
Revenue YoY % =
VAR _currentYear = [Total Revenue]
VAR _previousYear = CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))
VAR _result =
    DIVIDE(
        _currentYear - _previousYear,
        _previousYear,
        BLANK()
    )
RETURN
    _result
```

### Rules
- **ALWAYS use DIVIDE()** instead of `/` — handles division by zero gracefully
- **Use VAR/RETURN** for any measure longer than 1 line — makes debugging possible
- **Prefix variables with underscore** — distinguishes them from measures at a glance
- **One measure table** — create a table called `_Measures` with no data, attach all measures there
- **Comment the WHY, not the WHAT** — `// Exclude returns per finance team request` not `// Calculate sum`
- **Test with BLANK()** — every measure should handle missing data without errors

### Common time intelligence patterns

```dax
// Year-to-date
Revenue YTD =
TOTALYTD([Total Revenue], 'Date'[Date])

// Previous year same period
Revenue PY =
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR('Date'[Date]))

// Rolling 12 months
Revenue R12M =
CALCULATE(
    [Total Revenue],
    DATESINPERIOD('Date'[Date], MAX('Date'[Date]), -12, MONTH)
)

// Month-over-month change
Revenue MoM % =
VAR _current = [Total Revenue]
VAR _previous = CALCULATE([Total Revenue], DATEADD('Date'[Date], -1, MONTH))
RETURN DIVIDE(_current - _previous, _previous, BLANK())
```

## HTML visuals in Power BI

Power BI supports HTML rendering in certain visuals (HTML Content visual, some custom visuals, and Deneb). Here's how to structure HTML that renders correctly.

### Basic HTML measure pattern

```dax
HTML Card =
VAR _value = FORMAT([Total Revenue], "$#,##0")
VAR _label = "Total Revenue"
VAR _trend = IF([Revenue MoM %] > 0, "▲", "▼")
VAR _trendColor = IF([Revenue MoM %] > 0, "#34A853", "#EA4335")
VAR _trendPct = FORMAT(ABS([Revenue MoM %]), "0.0%")
RETURN
"<div style='font-family: Segoe UI; padding: 8px;'>
    <div style='font-size: 11px; color: #5F6368; text-transform: uppercase; letter-spacing: 1px;'>" & _label & "</div>
    <div style='font-size: 32px; font-weight: 600; color: #202124; margin: 4px 0;'>" & _value & "</div>
    <div style='font-size: 13px; color: " & _trendColor & ";'>" & _trend & " " & _trendPct & " vs last month</div>
</div>"
```

### HTML rules for Power BI

1. **Inline styles only** — no `<style>` blocks, no external CSS, no `<link>` tags
2. **No JavaScript** — Power BI strips all `<script>` tags for security
3. **Single-line strings** — DAX concatenates strings, so line breaks are cosmetic only
4. **Font stack**: always start with `Segoe UI` for consistency with the rest of the report
5. **Use the client's theme colors** — reference hex codes from `theme.json`
6. **Test in the Service** — some HTML renders differently in Desktop vs Service vs Embedded

### Responsive HTML pattern

```dax
HTML Responsive Card =
VAR _value = FORMAT([Total Revenue], "$#,##0")
RETURN
"<div style='
    font-family: Segoe UI, sans-serif;
    padding: 12px;
    display: flex;
    flex-direction: column;
    height: 100%;
    justify-content: center;
'>
    <div style='font-size: clamp(10px, 2vw, 12px); color: #5F6368;'>Revenue</div>
    <div style='font-size: clamp(20px, 5vw, 36px); font-weight: 600;'>" & _value & "</div>
</div>"
```

### Conditional formatting via HTML

```dax
HTML Status Badge =
VAR _status = SELECTEDVALUE('Projects'[Status])
VAR _color =
    SWITCH(
        _status,
        "On Track", "#34A853",
        "At Risk", "#FBBC04",
        "Off Track", "#EA4335",
        "#5F6368"
    )
RETURN
"<div style='
    display: inline-block;
    padding: 4px 12px;
    border-radius: 12px;
    background-color: " & _color & ";
    color: white;
    font-family: Segoe UI;
    font-size: 12px;
    font-weight: 600;
'>" & _status & "</div>"
```

### HTML table pattern (for HTML Content visual)

```dax
HTML Mini Table =
VAR _rows =
    CONCATENATEX(
        TOPN(5, 'Products', [Total Revenue], DESC),
        "<tr>
            <td style='padding: 4px 8px; border-bottom: 1px solid #E8EAED;'>" & 'Products'[Name] & "</td>
            <td style='padding: 4px 8px; border-bottom: 1px solid #E8EAED; text-align: right;'>" & FORMAT([Total Revenue], "$#,##0") & "</td>
        </tr>",
        ""
    )
RETURN
"<table style='font-family: Segoe UI; font-size: 12px; width: 100%; border-collapse: collapse;'>
    <thead>
        <tr style='border-bottom: 2px solid #202124;'>
            <th style='padding: 4px 8px; text-align: left;'>Product</th>
            <th style='padding: 4px 8px; text-align: right;'>Revenue</th>
        </tr>
    </thead>
    <tbody>" & _rows & "</tbody>
</table>"
```

## SVG in Power BI

Power BI also supports inline SVG for sparklines, icons, and mini-charts:

```dax
SVG Sparkline =
VAR _maxVal = MAXX(ALL('Date'[Month]), [Total Revenue])
VAR _points =
    CONCATENATEX(
        SUMMARIZE('Date', 'Date'[MonthNum], "Val", [Total Revenue]),
        ('Date'[MonthNum] - 1) * 20 & "," & (100 - ([Val] / _maxVal * 100)),
        " "
    )
RETURN
"data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='240' height='100'>
    <polyline points='" & _points & "' fill='none' stroke='%231A73E8' stroke-width='2'/>
</svg>"
```

### SVG rules
- Use `data:image/svg+xml;utf8,` prefix for Image URL fields
- URL-encode special characters: `#` → `%23`, `<` → `%3C`
- Keep SVGs simple — complex paths cause performance issues
- Test across browsers if using Embedded

## Common pitfalls

| Pitfall | Fix |
|---|---|
| HTML not rendering | Make sure you're using an HTML-capable visual (HTML Content, Deneb) — native visuals don't render HTML |
| Broken formatting in Service | Test in the Service, not just Desktop — rendering engines differ |
| Slow HTML measures | Avoid CONCATENATEX over large tables — pre-aggregate first |
| Division errors | Always use DIVIDE() with a BLANK() fallback |
| Wrong date comparisons | Ensure your Date table is marked as a Date table in the model |
| Circular dependency | Extract the value into a VAR before using it in the HTML string |

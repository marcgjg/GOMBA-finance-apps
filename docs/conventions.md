# GOMBA App Suite: Visual Conventions

One-page reference for keeping the teaching apps visually consistent. Applies to every app in the suite (NPV/IRR, Business Valuation, Capital Structure, Two-Asset Frontier, PV/FV, Bond YTM, Industry Matching Game, Best Practices, Beta Hunt).

## 1. Palette

Always import from `gomba_theme` where possible (`COLORWAY`, and the constants below as raw hex).

| Role | Hex | Use |
|---|---|---|
| Navy (primary) | `#1E3A8A` | Headings, primary series, section pills |
| Blue (bright) | `#2563EB` | Gradients (with navy), hover states, "Cost of Capital"-type accents |
| Ink | `#1E293B` | Body text, levered-value curves |
| Slate | `#64748B` | Reference lines, de-emphasised series, footer text |
| Border | `#E2E8F0` | Card and table borders |
| Card background | `#F8FAFC` | Card backgrounds, zebra rows |
| Green | `#059669` | Positive results, "correct", secondary series |
| Red | `#DC2626` | Negative values, warnings, tax shield |
| Orange | `#F97316` | Contrast series (Stock B) |
| Violet | `#7C3AED` | Unlevered reference lines, contrast series |
| Amber/gold | `#CA8A04` | Gold accents, "edited" bars, mid-tier scores |

Off-palette colors to avoid: matplotlib defaults (`#1f77b4`, `#d62728`, …), Bootstrap (`#28a745`, `#dc3545`, `#ffc107`), Tailwind rainbow gradients (`#667eea`, `#f093fb`, `#4facfe`, …), pure black and pure `#999`/`#333` grays.

## 2. Charts (Plotly)

- Every app starts with `from gomba_theme import apply_theme` (plus `svg_download_button`, `COLORWAY` as needed) and calls `apply_theme()` right after the imports.
- **Streamlit's theme wins on screen.** `st.plotly_chart` applies the theme derived from `config.toml` (our light config) by default, overriding the figure's own template: the gomba template's fonts, sizes, backgrounds and legend box do NOT reach the rendered chart. (Passing `theme=None` opts out; the suite instead embraces Streamlit's light theme and sets text sizes explicitly in each chart.)
- **Set explicitly in `update_layout` for classroom projection**: title `font=dict(size=28)`, axis titles `font=dict(size=22)`, `tickfont=dict(size=18)`, legend `font=dict(size=18)`. The shared template still styles the SVG exports (navy centered titles, ink text, margins, legend box), so downloads look designed.
- **Leave to Streamlit's theme**: `plot_bgcolor`, `paper_bgcolor`, per-axis `gridcolor`, general `font=`.
- **Set per chart only**: title text, axis titles, height, dtick/tick ranges, axis ranges, hovermode, legend position (when non-default), and genuinely chart-specific margins (e.g. extra bottom room for angled tick labels).
- Curve/marker colors come from `COLORWAY` in order; de-emphasised series (saved frontiers) use the greyscale ramp `#9CA3AF → #1F2937`.
- SVG export always uses the theme's `svg_download_button(fig, filename=..., key=...)`; never hand-roll the Plotly.toImage HTML. The camera PNG button keeps its `toImageButtonOptions` config.
- Charts sit inside a bordered card (see §4).

## 3. Native Streamlit components (prefer these)

| Instead of | Use |
|---|---|
| `<div class="card">` opened/closed across separate `st.markdown` calls (never renders) | `with st.container(border=True):` |
| Hand-rolled HTML metric boxes | `st.metric` |
| Hand-rolled info/warning/success boxes | `st.info` / `st.warning` / `st.error` / `st.success` (with `icon=`) |
| HTML superscript formulas | `st.latex` |
| `st.markdown("---")` separators | `st.divider()` |
| `use_container_width=True` (deprecated in 1.56) | `width='stretch'` |
| `st.components.v1.html` (deprecated) | the theme's `svg_download_button` (uses `st.iframe`) |
| Row labels as the DataFrame index | Keep them (e.g. Rank) as an ordinary column — `st.table` hides the row index |

Bordered cards may use section headers in either style: a `st.subheader` colored navy via CSS, or the `.section-pill` navy-gradient band (Business Valuation style).

## 4. Shared CSS block

Include this (or the app-specific subset) in every app:

```css
/* Real bordered cards */
[data-testid="stVerticalBlockBorderWrapper"] {
    background-color: #F8FAFC;
    border: 1px solid #E2E8F0;
    border-radius: 10px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.06);
}
/* Section subheader */
.subheader {
    font-size: 1.5rem; font-weight: 600; color: #1E3A8A;
    margin-bottom: 0.5rem;
}
/* Body text and widget labels: suite-wide sizes */
.stMarkdown p, .stMarkdown li,
.block-container p, .block-container li,
[data-testid="stMarkdownContainer"] p,
[data-testid="stMarkdownContainer"] li { font-size: 17px; }
label, label p, [data-testid="stWidgetLabel"] p { font-size: 16px !important; }
/* Keep st.metric headline figures large: the 17px body-text rule above
   would otherwise shrink the value inside st.metric */
[data-testid="stMetricValue"] [data-testid="stMarkdownContainer"] p { font-size: 1.8rem; font-weight: 700; }
.stSlider { padding-bottom: 1rem; }
/* Shared footer */
.footer {
    text-align: center; margin-top: 2rem; padding-top: 1rem;
    border-top: 1px solid #E2E8F0; font-size: 0.8rem; color: #64748B;
}
```

Extra rules used by specific apps, copy when relevant:

- Slider tick-bar fix: `.stSlider [data-testid="stSliderTickBar"] { margin-top: 0.5rem !important; }` (needed whenever sliders show tick labels).
- Synced slider/text pairs: sidebar-scope or nested-horizontal-block `align-items: flex-end` plus 14px text input sizing (Capital Structure, Two-Asset Frontier).
- Expander styling: `[data-testid="stExpander"]` border/background/summary hover (Business Valuation).
- Dark sidebar (collaborative apps): dark navy `#16255E` background, light text `#E8EDF5`, labels/placeholders `#B0BFD4` at full opacity (Best Practices).

## 5. Page scaffold

1. Imports, then `apply_theme()`.
2. `st.set_page_config(...)` with `layout="wide"`, an emoji `page_icon`, and `initial_sidebar_state="expanded"` when there is a sidebar.
3. Shared CSS block.
4. Centered navy `<h1>` with emoji, then an `st.expander("ℹ️ About this tool")` description.
5. Content: bordered cards; native callouts for tips/results/errors.
6. Unified `.footer` div, identical structure in every app:

```python
st.markdown(
    '<div class="footer">'
    '{App Name}&nbsp;|&nbsp;Developed by Prof.&nbsp;Marc&nbsp;Goergen&nbsp;with the help of&nbsp;Claude&nbsp;and&nbsp;Vibe'
    f'<br>© {datetime.now().year} Marc&nbsp;Goergen. All rights reserved.'
    '</div>',
    unsafe_allow_html=True,
)
```

The year is computed at runtime (`from datetime import datetime`), so it never needs updating.

## 6. Input helpers (reuse, don't rewrite)

European-locale number entry is a suite-wide concern; the canonical helpers live in the apps that need them (copy them in):

- `parse_locale_float(raw)`: accepts `.` or `,` as decimal separator.
- `number_input_flex(...)`: text-field `st.number_input` replacement with parsing + clamping.
- `synced_text_field(...)` / `_sync_slider_to_text` / `_sync_text_to_slider`: slider ↔ typed-value pairs, with pre-seeded session-state defaults (never mix `value=` with session-state writes).

## 7. Deployment

- `gomba_theme.py` must sit next to every app that imports it (all except Beta Hunt, which has no Plotly figures).
- Shared requirements baseline: `streamlit==1.56.0`, `plotly==5.24.1`, `pandas>=2.3.3`, `numpy>=2.1.0`; add per-app extras (`numpy_financial`, `supabase`, `pytz`, `Pillow`, `openpyxl`, `pyarrow<25`).
- After any CSS change, verify the selectors against Streamlit 1.56 (test ids such as `stVerticalBlockBorderWrapper`, `stExpander`, `stWidgetLabel`); old class names like `.streamlit-expanderHeader` are dead.
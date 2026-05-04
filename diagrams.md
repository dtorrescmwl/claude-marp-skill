# Marp Diagrams and Charts -- Fallback Tools

> **Mermaid is the default.** See `primer.md` for the mermaid inline usage
> guide. This file covers the tools you reach for when mermaid cannot express
> what you need.

---

## When to Use This File

Load this file only when mermaid isn't the right fit:

- **Quantitative charts with real data** -- bar/line/pie with specific numeric values. Use matplotlib or plotly.
- **Detailed UML** -- precise class/component/activity diagrams with specific notation. Use PlantUML.
- **Architecture with specific aesthetic** -- e.g., hand-drawn/"sketch" style. Use D2.
- **Zero-install environment** -- no npm, no node. Use Kroki via curl.
- **Detailed graph layouts** -- when you need specific ranking/clustering control. Use Graphviz.
- **Custom shapes / icons / legends** -- simple vector graphics. Use inline SVG.

For everything else, use mermaid.

## Tool Overview

| Tool | Best For | Install | Needs Browser? |
|------|----------|---------|----------------|
| **Mermaid** | Flows, sequences, states, ER, Gantt | `npm i -D @kazumatu981/markdown-it-kroki` | No (uses Kroki) |
| **Graphviz (dot)** | Dependency graphs, pipelines, state machines | `winget install Graphviz.Graphviz` | No |
| **D2** | Architecture diagrams, modern aesthetics | `choco install d2` | No |
| **PlantUML** | Detailed UML (class, sequence, component) | `choco install plantuml` | No (needs Java) |
| **Kroki API** | Any format, zero install | None (just `curl`) | No |
| **Matplotlib** | Data charts (bar, line, pie, heatmap) | `pip install matplotlib` | No |
| **Plotly + Kaleido** | Plotly-style charts, static export | `pip install plotly kaleido` | Yes (Chrome) |

> Mermaid is listed here for completeness. **The default mermaid approach lives in the primer** (`primer.md`) -- inline in markdown via the Kroki+Marp plugin. Do not build a separate mermaid export workflow; just use the plugin.

## Embedding Pattern (All Tools)

All tools produce SVG or PNG. Embed the same way:

```markdown
![w:800px](./diagrams/chart.svg)          <!-- Inline, sized -->
![bg contain](./diagrams/architecture.svg) <!-- Background, fit -->
![bg left:40%](./diagrams/flow.svg)        <!-- Split layout -->
```

Use `--allow-local-files` when exporting to PDF/PPTX with local images.

---

## Graphviz (dot)

```bash
winget install -e --id Graphviz.Graphviz
```

Write DOT language, render:

```bash
cat > pipeline.dot << 'EOF'
digraph Pipeline {
    rankdir=LR
    node [shape=box, style=filled, fillcolor="#e8f4fd"]
    Web [label="Web App"]
    Mobile [label="Mobile App"]
    Sync [label="sync_pipeline.py"]
    DB [label="Database", shape=cylinder]
    Dash [label="Dashboard"]
    Web -> Sync; Mobile -> Sync; Sync -> DB; DB -> Dash
}
EOF

dot -Tsvg -o pipeline.svg pipeline.dot
dot -Tpng -Gdpi=300 -o pipeline.png pipeline.dot
```

---

## D2 (Modern Declarative Diagrams)

```bash
choco install d2
```

Clean syntax, auto-layout, optional hand-drawn ("sketch") style:

```bash
cat > arch.d2 << 'EOF'
direction: right
web: Web App { shape: cloud }
mobile: Mobile App { shape: cloud }
azure: Azure Function {
  sync: sync_timer
  alerts: alerts_timer
}
db: Database { shape: cylinder }
dash: Dashboard

web -> azure.sync: extract
mobile -> azure.sync: extract
azure.sync -> db: upsert
db -> dash: queries
EOF

d2 arch.d2 arch.svg
d2 --sketch arch.d2 arch-sketch.svg    # Hand-drawn style
d2 --layout=elk arch.d2 arch-elk.svg   # ELK layout engine
```

---

## PlantUML

```bash
choco install plantuml
# Or: curl -L -o plantuml.jar https://github.com/plantuml/plantuml/releases/latest/download/plantuml.jar
```

```bash
cat > sequence.puml << 'EOF'
@startuml
actor User
participant "Web App" as Web
participant "Payment API" as Pay
database "Database" as DB

User -> Web: Submit Order
Web -> Pay: Charge
Pay --> Web: Succeeded
Web -> DB: Order Created
DB --> User: Confirmation
@enduml
EOF

java -jar plantuml.jar -tsvg sequence.puml
```

---

## Kroki API (Zero-Install, Any Format)

Free hosted service at `https://kroki.io`. Supports 25+ diagram formats
(Mermaid, Graphviz, PlantUML, D2, Excalidraw, DBML, ERD, and more).
No local install -- just `curl`:

```bash
# Mermaid -> SVG (only use curl+Kroki if you cannot set up the plugin)
curl -s -X POST "https://kroki.io/mermaid/svg" \
  -H "Content-Type: text/plain" \
  -d 'graph TD
    A[Web] --> B[Database]
    B --> C[Dashboard]' \
  -o flow.svg

# Graphviz -> SVG
curl -s -X POST "https://kroki.io/graphviz/svg" \
  -H "Content-Type: text/plain" \
  -d 'digraph { rankdir=LR; A -> B -> C }' \
  -o graph.svg

# PlantUML -> SVG (no local Java needed!)
curl -s -X POST "https://kroki.io/plantuml/svg" \
  -H "Content-Type: text/plain" \
  --data-binary @sequence.puml \
  -o sequence.svg

# D2 -> SVG
curl -s -X POST "https://kroki.io/d2/svg" \
  -H "Content-Type: text/plain" \
  --data-binary @arch.d2 \
  -o arch.svg
```

---

## Matplotlib (Python Charts)

No browser needed. Use `Agg` backend for headless rendering:

```python
# chart.py
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun']
revenue = [45000, 52000, 48000, 61000, 58000, 67000]

fig, ax = plt.subplots(figsize=(10, 5))
bars = ax.bar(months, revenue, color='#2196F3', edgecolor='white')
ax.set_ylabel('Revenue ($)')
ax.set_title('Monthly Revenue 2026')
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)

for bar, val in zip(bars, revenue):
    ax.text(bar.get_x() + bar.get_width()/2, bar.get_height() + 500,
            f'${val:,.0f}', ha='center', va='bottom', fontsize=9)

plt.tight_layout()
plt.savefig('revenue.png', dpi=200, bbox_inches='tight')
plt.close()
```

```bash
python chart.py
```

Also works with **Seaborn** (`pip install seaborn`) for heatmaps, statistical
plots, and distribution charts -- same `Agg` backend approach.

---

## Plotly + Kaleido (Plotly-Style Static Charts)

```bash
pip install plotly kaleido>=1.0.0
```

```python
# chart_plotly.py
import plotly.graph_objects as go

fig = go.Figure(data=[go.Bar(
    x=['Q1', 'Q2', 'Q3', 'Q4'],
    y=[1200, 1850, 2300, 2750],
    marker_color='#2196F3'
)])
fig.update_layout(title='Quarterly Revenue', template='plotly_white',
                  width=900, height=500)
fig.write_image('revenue.png', scale=2)
```

Kaleido v1 requires Chrome installed. Run `kaleido_get_chrome` if missing.

---

## Inline SVG (Simple Shapes Only)

For small icons, legends, or color swatches, paste SVG directly (requires `--html`):

```markdown
<div>
<svg width="400" height="60" xmlns="http://www.w3.org/2000/svg">
  <rect x="0"   y="10" width="80" height="35" rx="8" fill="#4CAF50"/>
  <text x="40"  y="33" text-anchor="middle" fill="white" font-size="13">Active</text>
  <rect x="100" y="10" width="80" height="35" rx="8" fill="#FF9800"/>
  <text x="140" y="33" text-anchor="middle" fill="white" font-size="13">Paused</text>
  <rect x="200" y="10" width="80" height="35" rx="8" fill="#f44336"/>
  <text x="240" y="33" text-anchor="middle" fill="white" font-size="13">Cancelled</text>
</svg>
</div>
```

Wrap in `<div>` to avoid Marp's internal SVG nesting issues.

---

## Recommended Defaults for Automated Generation

| Need | Use |
|------|-----|
| Diagrams, flows, sequences, states, ER, Gantt | **Mermaid inline** (see `primer.md`) -- the default |
| Data charts with real numeric values | **Matplotlib** -- `Agg` backend, no browser |
| Architecture diagrams with sketch aesthetic | **D2** `--sketch` mode |
| Detailed UML (class/activity/component) | **Kroki + PlantUML** (no Java install needed) |
| Zero-install one-off diagram | **Kroki via curl** |
| Custom icons/legends/swatches | **Inline SVG** |

Mermaid handles most cases. Only drop down to these tools when you have a
specific reason -- otherwise you're adding setup and maintenance burden.

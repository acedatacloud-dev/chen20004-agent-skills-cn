# Data Visualization

Adapted from markdown-viewer/skills on GitHub. The original is a documd-visuals skill package with 242 verified examples across 31 goal domains and five rendering engines. Muse does not run the documd CLI, so this version keeps the routing method and the quality rules and renders with Muse artifact tools instead.

## Route the request to a goal first

- Ask what the reader must decide or understand, then match it to one goal: show a trend, compare options, explain a process, report a status, map a structure or rank items.

- Pick the chart only after the goal is fixed, because the goal decides the chart, not the data shape.

- Refuse a chart when a short sentence answers the question faster.

## Pick the simplest chart that fits

- Use a line for change over time, a bar for comparison across categories, a pie only for two or three parts of a whole, and a table when exact values matter more than shape.

- Use a flowchart for a process, a diagram for a structure, and a timeline for a sequence.

- Keep one chart to one message. A chart that needs a legend paragraph is two charts.

## Keep one palette and one scale

- Use one color per series and keep the same color meaning the same thing across every chart in the set.

- Start a value axis at zero for bars and label the axis when it does not start at zero for lines.

- Write the unit in the axis label or the title, never only in a footnote.

## Verify the data before rendering

- Check every number against its source and date, and drop any number that cannot be traced.

- Check that the chart shows the same numbers as the text around it.

- Read the finished chart once as a stranger and ask whether the takeaway is visible in three seconds.

## What this version cannot do

- The original renders figures as text in Markdown through PlantUML, Vega, ECharts and an infographic engine. Muse renders through artifact HTML widgets instead, so the exact engine output differs.

- The 242 examples in the original are verified against its own CLI. This version reuses the method and the goal routing, not the example files.

- Muse does not run the original check scripts for theme drift and contrast, so check contrast and legibility by reading the rendered result.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Draft the chart as a small table first and confirm the numbers with the user, then render it.

- Use the same chart type for the same kind of data across a series so readers learn to read it once.

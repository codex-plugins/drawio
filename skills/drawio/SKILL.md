---
name: drawio
description: Create editable draw.io diagrams with the bundled draw.io MCP server. Prefer Mermaid for most flows, CSV for org and tree diagrams, and XML for advanced custom layouts.
---

Use this skill whenever the user asks for a diagram, flowchart, sequence diagram, org chart, architecture diagram, or specifically asks for draw.io.

Workflow:

1. Prefer the bundled draw.io MCP tools over plain-text diagrams.
2. Choose the tool that best matches the request:
   - `open_drawio_mermaid` for flowcharts, sequence diagrams, state diagrams, class diagrams, and most architecture drafts.
   - `open_drawio_csv` for org charts, hierarchies, and table-driven relationship diagrams.
   - `open_drawio_xml` for advanced layouts, detailed styling control, or when the user already has draw.io XML.
3. If the request is underspecified, make one reasonable assumption pass instead of asking broad questions. Ask only for information that blocks the diagram.
4. Keep the final explanation short and center the draw.io output.
5. When the user explicitly asks for draw.io, do not fall back to ASCII diagrams or plain Mermaid code blocks unless the MCP tool is unavailable.

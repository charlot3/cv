# cv

Li Xinang's CV, published as static HTML. No build step, no framework, no client.

The repo is organised the way a small **MCP server** is: one server exposing a few
independent **resources**, each addressed by a stable URI.

| MCP primitive | In this repo |
| --- | --- |
| **Server** | `cv` — this repository |
| **Resources** | `cv://standard`, `cv://architect`, `cv://highlighted`, `cv://pdf` |
| **Transport** | static files over HTTP (GitHub Pages or any static host) |
| **Capabilities** | read-only; no tools, no prompts |

## Resources

| URI | File | What it is |
| --- | --- | --- |
| `cv://standard` | [`index.html`](index.html) | The standard CV — experience, projects, skills. |
| `cv://architect` | [`Li-Xinang-CV-architect.html`](Li-Xinang-CV-architect.html) | Architect-focused CV: roles and projects with dates, then case studies for the Mercari campaign platform and the ROMS Lambda micro-gateway. No hackathon projects. |
| `cv://highlighted` | [`Li-Xinang-CV-highlighted.html`](Li-Xinang-CV-highlighted.html) | Domain-highlighted edition: adds a shaded **Agentic Systems** section and project entries drawn from the 2026 agentic-systems workspace (MCP servers, agent harnesses, skill governance, multi-agent orchestration, Rin design system, hackathon entries). |
| `cv://architect-pdf` | [`Li-Xinang-CV-architect.pdf`](Li-Xinang-CV-architect.pdf) | PDF of the architect CV. |
| `cv://pdf` | [`Li-Xinang-CV.pdf`](Li-Xinang-CV.pdf) | PDF snapshot of the standard CV. |

The architect edition is the one to send for backend/architect roles; the highlighted edition is an AI/agent-focused variant. Highlighted lines in the highlighted edition are marked with a lilac highlighter
(`.hl`) and a one-line legend at the top; the standard edition is unchanged.

## Serve

```sh
python3 -m http.server 8080
# http://localhost:8080/index.html
# http://localhost:8080/Li-Xinang-CV-architect.html
# http://localhost:8080/Li-Xinang-CV-architect.pdf
# http://localhost:8080/Li-Xinang-CV-highlighted.html
```

Or open either file directly in a browser. Print-to-PDF uses the `@media print`
rules; both pages are Letter-sized and single-column.

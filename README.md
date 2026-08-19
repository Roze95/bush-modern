# Bush group — site redesign

A modern static redesign of the [John W. M. Bush group site](https://thales.mit.edu/bush/)
(Department of Mathematics, MIT).

**This is a design proposal, not an official site.** All research content, text,
figures and publications are the work of John W. M. Bush and his collaborators.
The original site remains at <https://thales.mit.edu/bush/>. Full-text PDFs link
back to the original hosts (`thales.mit.edu` and `math.mit.edu`) rather than being
redistributed here.

## What's here

| Page | Contents |
| --- | --- |
| `index.html` | Bio and research-area overview |
| `research.html` + `research-*.html` | Six research areas, 114 studies with figures and PDF links |
| `publications.html` | 164 publications, 1993–2026, with live text filter and year navigation |
| `teaching.html` | Courses |
| `people.html` | Group members and alumni |
| `gallery.html` | Flow visualization from the Applied Math Laboratory |

## Design

Static HTML and one stylesheet — no build step, no framework, no external requests.
Typography is Charter/Georgia with an MIT-red accent; layout is a responsive card
grid over a 1080 px column.

## Rebuilding

The pages are generated from a local mirror of the original site:

```
extract_all.py   # parse the mirror into data.json
generate.py      # render data.json into HTML
```

Both live alongside the local build; this repository holds the rendered output
with PDF links pointed at the live hosts.

# Computer Networking — Independent Study Notes

Original undergraduate computer networking revision material, organized in a top-down progression compatible with the broad topics of *Computer Networking: A Top-Down Approach*, ninth edition, by James F. Kurose and Keith W. Ross (Pearson, 2025; copyright 2026). This is an independent study companion, not an official textbook, reproduction, or substitute for assigned readings. The original project goal is to explore reverse knowledge distillation from LLMs; the notes are independently authored from general networking knowledge and standards.

## Start reading

- [GitHub Pages reader](https://hevangel.github.io/computer_networking_a_top_down_approach/) (available after Pages is enabled and deployed).
- Browse Markdown on GitHub:

- [1. Internet fundamentals](chapter-01.md)
- [2. Applications and network services](chapter-02.md)
- [3. Transport: reliability and rate control](chapter-03.md)
- [4. IP forwarding and programmable data planes](chapter-04.md)
- [5. Routing and network control](chapter-05.md)
- [6. Local networks and link protocols](chapter-06.md)
- [7. Wireless access and mobile systems](chapter-07.md)
- [8. Network security and trust](chapter-08.md)

## How to study

1. Read the concept and **Why**, **When**, and **Trade-off / alternative** paragraphs.
2. Work through the numerical example by hand; check units and assumptions.
3. Run the Python 3 lab, then modify one assumption and predict the result.
4. Answer the original exam questions before looking at the answers.
5. Consult the assigned textbook, lectures, and relevant RFCs for finer protocol details and course-specific requirements.

Examples are educational, intentionally simplified and generally use Python's standard library. Code with assertions is intended to be executable; examples are not production protocol implementations. Only capture traffic or test systems you own or are authorized to inspect.

## Reader and local setup

The static reader loads Markdown on demand, sanitizes rendered HTML, highlights code, supports chapter/section navigation, deep links and searches across chapters. It has no backend. The Markdown renderer, sanitizer and syntax highlighter are loaded from pinned CDN URLs, so the reader requires Internet connectivity to those assets. The Markdown files can always be read directly on GitHub.

```sh
git clone https://github.com/hevangel/computer_networking_a_top_down_approach.git
cd computer_networking_a_top_down_approach
python -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000/ in a browser. Do not open index.html directly using file:// because browsers may block Markdown fetches.

To publish: repository **Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save**. The .nojekyll file serves the static files without a Jekyll build.

## Attribution and standards

- [Authors' companion site](https://gaia.cs.umass.edu/kurose_ross/index.php)
- [Ninth-edition changes](https://www-net.cs.umass.edu/kurose_ross/ninth.php)
- [Publisher's ninth-edition listing and contents](https://www.informit.com/store/computer-networking-a-top-down-approach-book-9780135429334)
- [RFC Editor](https://www.rfc-editor.org/) — protocol specifications linked in each chapter.

No textbook prose, figures, slides, end-of-chapter exercises, or solutions are reproduced. The broad topic order and section-number references are navigation aids. The existing MIT license applies to original repository material, not to the referenced textbook or third-party standards and libraries. The notes have not been independently reviewed by the authors.

## Contributing

Report mistakes through GitHub Issues. Include chapter, section, proposed correction, and a primary reference or reproducible experiment. Keep code examples original, small and runnable; state assumptions and expected results. Save original diagrams under images/ as accessible SVG.

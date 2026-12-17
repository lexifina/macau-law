# Structure

The law of the Macao SAR, laid out by kind.

```
basic-law/                         The Basic Law, one file per article (art-001.md)
annexes/                           Its Annexes (annex-1.md to annex-3.md)
code/<slug>/                       The codes (code/codigo-civil/art-001.md is Article 1 of the Código Civil)
lei/<year>/<number>/               A law of the Legislative Assembly, Lei n.º <number>/<year> (lei/2024/6/texto.md)
lei/<year>/<slug>/                 A law kept under its first folder name: lei/2008/lei-relacoes-trabalho/ (Lei n.º 7/2008,
                                   one file per article), and lei/2026/lei-N-2026/, the README-only folders of laws
                                   not yet in force whose text is not on main
regulamento-administrativo/<year>/<number>/
                                   An administrative regulation
data/                              Tables and paths.json (each act id and its folder)
tools/                             on.py (the law on a day, by act id or folder), check_repo.py, append.py
vulnerabilities/, visualisations/  global-law's detectors and charts
```

## Layout changes

- 10 November 2026: the act folders moved from their ids to `<kind>/<year>/<number>/` (`data/paths.json`).
- 17 December 2026: the eight folders still at the top of the repository moved into `lei/<year>/`, keeping their names:
  `lei/2008/lei-relacoes-trabalho/` and `lei/2026/lei-4-2026/`, `lei-7-2026/`, `lei-8-2026/`, `lei-9-2026/`,
  `lei-10-2026/`, `lei-14-2026/`, `lei-15-2026/`. The move is one commit of pure renames (`Kind: documentation`);
  commits before it hold them at their old paths, and `tools/on.py` reads an act by id or folder across both moves.

# Source QA — jam-al-saadat (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 43 |
| blocks | 6426 |
| source → extracted chars | 1,566,251 → 1,566,596 (0.0% lost) |
| print page markers | 1252 |
| footnote refs / bodies | 1022 / 893 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x3: تعريف مرکز
- duplicate chapter title x4: و منها:
- 38 paragraph(s) shorter than 12 chars — check for fragments
- 3 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 127 footnote reference(s) with no body (first: ch-013: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).

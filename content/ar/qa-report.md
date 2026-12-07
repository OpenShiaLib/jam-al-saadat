# Source QA — jam-al-saadat (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 44 |
| blocks | 10667 |
| source → extracted chars | 1,567,306 → 1,567,309 (-0.0% lost) |
| print page markers | 1252 |
| footnote refs / bodies | 1029 / 1029 |

## Blocking (0)

- none

## Warnings (6)

- duplicate chapter title x9: اشاره
- duplicate chapter title x3: تعريف مرکز
- duplicate chapter title x4: و منها:
- 825 paragraph(s) shorter than 12 chars — check for fragments
- 4 chapter(s) with <=2 blocks
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).

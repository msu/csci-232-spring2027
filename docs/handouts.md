# Editing handouts

1. Put the PDF in `assets/pdfs/` (spelled **assets**, not `assests`). Use
   descriptive filenames, such as `01-review-worksheet.pdf`.
2. Link it from a course page or a schedule module in `_modules/`. For example,
   replace a `[worksheet]` placeholder in `_modules/module-01.md` with:

   ```markdown
   [Review worksheet]({{ '/assets/pdfs/01-review-worksheet.pdf' | relative_url }})
   ```

3. The next site build adds it to **Handouts** automatically. No second list
   needs editing. The `relative_url` filter keeps the link working under the
   repository's GitHub Pages URL.

The list includes only linked PDFs that exist in `assets/pdfs/`, including
subdirectories. Repeated links produce one entry per PDF. Entries are sorted
by file path, so numeric filename prefixes can control the order. Link text
becomes the title, with schedule modules taking precedence over other pages.
Removing all links to a PDF removes its Handouts entry on the next build.

- Edit `handouts.md` to change the Handouts page title or introductory text.
- Edit `_includes/handouts.html` to change how the list is collected or shown.
- Edit `_modules/module-01.md` through `_modules/module-04.md` to add worksheet
  links to the schedule. Links on other course pages are also collected.

The old class's list in `assets/latex/handouts/README.md` has been removed.
The LaTeX source files remain available for reuse.

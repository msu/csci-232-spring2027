# Editing programs

The Programs page (`programs.md`) lists four locally hosted assignments:

| Assignment page | Due date (11:59 p.m.) | Original source |
| --- | --- | --- |
| `programs/program1.html` — Akinator | February 11, 2027 | [Program 1](https://www.cs.montana.edu/pearsall/classes/spring2026/232/programs/program1.html) |
| `programs/program2.html` — Scorigami | March 4, 2027 | [Program 2](https://www.cs.montana.edu/pearsall/classes/spring2026/232/programs/program2.html) |
| `programs/program3.html` — Movie Actors Graph | April 1, 2027 | [Program 3](https://www.cs.montana.edu/pearsall/classes/spring2026/232/programs/program3.html) |
| `programs/program4.html` — Spelling Corrector using Dynamic Programming | April 29, 2027 | [Program 4](https://www.cs.montana.edu/pearsall/classes/spring2026/232/programs/program4.html) |

The HTML bodies were copied from Reese Pearsall's Spring 2026 assignments.
Assignment requirements, rubrics, and the original 11:59 p.m. deadline were
preserved. The due dates and local asset URLs were updated, and each page
includes a source credit. The partnership and submission policy now allows
optional, self-selected pairs to make one Canvas submission with both names
clearly listed. Every student is responsible for knowing the entire program
for the Friday quiz following its deadline. This policy appears in the
syllabus, the Programs overview, and each assignment's submission requirements.

Edit the assignment HTML file to change its content. The `due_date` field at
the top controls the date on both that assignment and the Programs overview.
Keep the corresponding due badge in `_modules/module-01.md` through
`_modules/module-04.md` on the matching calendar date. These badges link
directly to the assignment pages.

Images, input datasets, and sample outputs are stored unchanged in
`assets/programs/program1/` through `assets/programs/program4/`. Preserve
filename capitalization: several original screenshots use `.PNG`.
External reference and video links still point to their original destinations.

Use Jekyll's `relative_url` filter for local links so they work under the
GitHub Pages repository path. The Programs overview is generated from pages
whose front matter has `parent: Programs`; their `nav_order` controls the order.

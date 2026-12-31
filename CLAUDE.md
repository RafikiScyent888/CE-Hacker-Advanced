# CE Hacker Advanced (the tile) — project context

Read with `/root/.claude/CLAUDE.md`, which sets the rules and wins over this file. The site's name is "CE Hacker Advanced": the
repository keeps its hyphens, the website never shows them (the owner, 30 December 2026: "Yes the CE Hacker Advanced is the name").
The whole CEH plan is in the owner's private repo, `ceh/PLAN.md`.

**What it is (31 December 2026):** the tile page for the CEH study resources, under the Supplementary Certs tile (the owner, 30
December 2026: "it lives under the Supplementary Certs tile with its own tile and repos"). Built from the Supplementary Certs page
(RafikiScyent888/Supplementary-Certs 472b0cc): a royal blue page, one tile, its links, the footer. Its tile is deep royal green
`#14532d` (from the royal six; white on it 9.1:1), apart from the page's royal blue and the indigo of the Supplementary Certs tile.
- **Links:** only the CEH sites that are live, in the order of build: Acronyms (CE-Hacker-Advanced-Acronyms, 31 December 2026).
  The quiz bank (CE-Hacker-Advanced-Quizzes), then the sims and the pen-test lab (CE-Hacker-Advanced-Sims-and-Lab) are named in
  plain words under the list until each is live; add each as a link then, to `EXPECT` in `verify/page.mjs`.
- **The footer** carries the owner's CEH wording: "... Not affiliated with, endorsed by, or sponsored by EC-Council. CEH and
  Certified Ethical Hacker are trademarks of EC-Council. All trademarks belong to their respective owners."
- **Keep in step:** the Supplementary Certs page and the hub's Supplementary tile each link to this page ("CE Hacker Advanced").

**Checks:** `bash verify/all.sh` (the program's AAA, footer, covers, overlap, width and outside tools, then `verify/page.mjs`:
links, the deep green tile with light lettering, the CEH footer, the name without hyphens, AAA on painted pixels at desk and phone,
at rest and hovered, no sideways scroll). `node verify/page.mjs --plant`: 14 plants (among them a link to a site not built yet,
the name with hyphens and CompTIA's footer).

# Announcements

Course welcome and announcement pages, hosted with GitHub Pages and embedded in Canvas or D2L via iframe.

| Page | File |
|------|------|
| CHEM301 Biochemistry — welcome page (Unity Environmental University) | `chem301-welcome.html` |
| CHEM302 Biochemistry Laboratory — welcome page (Unity Environmental University) | `chem302-welcome.html` |
| CHEM133 General Chemistry I — 8-week welcome page (APUS, embedded in D2L) | `chem133-welcome.html` |
| CHEM134 General Chemistry II — 8-week welcome page (APUS, embedded in D2L; set `CHAT_URL` in the script for each section) | `chem134-welcome.html` |

Both pages render PDB entry 6B17 with [3Dmol.js](https://3dmol.csb.pitt.edu/) (`vendor/`). They look for `6B17.pdb` next to the page first and otherwise fetches the structure from RCSB.

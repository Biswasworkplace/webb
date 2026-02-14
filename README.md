# Organic Chemistry Notes — MkDocs Site

Exam-ready notes for **CSIR-NET, GATE, GPAT, IIT-JAM, MSc, BSc & Pharma**. Built with MkDocs and Material theme.

---

## Folder structure

```
webb/
├── mkdocs.yml              # MkDocs + Material theme config (MathJax, search, dark/light)
├── requirements.txt        # Python dependencies
├── README.md               # This file
├── WEBSITE-OUTLINE.md      # Content outline (reference)
├── syllabus/
│   └── SYLLABUS-BREAKUP.md # Full syllabus (reference)
├── chapters/               # Source markdown (reference; site uses docs/)
│   └── 09-enols-enolates/
│       └── aldol-condensation.md
└── docs/                   # MkDocs content (this is what gets built)
    ├── index.md            # Homepage
    ├── syllabus.md         # Exam-wise syllabus
    ├── outline.md          # Website outline
    ├── about.md            # About page
    ├── stylesheets/
    │   └── chemistry.css   # Chemistry-friendly CSS
    ├── chapters/
    │   ├── placeholder.md  # More chapters (coming soon)
    │   └── enols-enolates/
    │       └── aldol-condensation.md
    └── mechanisms/
        └── index.md        # Reaction mechanisms index
```

---

## Exact terminal commands (run in Cursor terminal)

**1. Go to project folder**

```powershell
cd "c:\Users\subro\OneDrive\Desktop\webb"
```

**2. Install dependencies**

```powershell
pip install -r requirements.txt
```

**3. Serve the site (live reload)**

```powershell
mkdocs serve
```

Then open **http://127.0.0.1:8000** in your browser.

---

## Build static site (optional)

```powershell
mkdocs build
```

Output is in the `site/` folder. Deploy `site/` to any static host (GitHub Pages, Netlify, etc.).

---

## Features

- **MkDocs** with **Material theme**
- **MathJax** enabled (for equations, e.g. Hückel rule)
- **Search** enabled
- **Dark + light mode** (toggle in header)
- **Mobile responsive**
- **Chemistry-friendly** tables and code blocks; custom CSS in `docs/stylesheets/chemistry.css`

No manual configuration needed after running the commands above.

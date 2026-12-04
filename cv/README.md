# CV Hosting — Luu Minh Nhieu (@So-Much)

Framed PDF viewer for the two published English resumes, paired with the [GitHub profile README](https://github.com/So-Much/So-Much).

> **GitHub README limitation:** Profile README markdown **cannot** embed PDFs (`<iframe>` / `<embed>` are stripped). Use this folder for the framed viewer on **GitHub Pages** plus direct download links in your README.

---

## Folder structure

```
cv/
├── index.html          # Framed PDF viewer (GitHub Pages)
├── README.md           # This file
├── pdf/                # Compiled PDFs go here
│   ├── Experience_en.pdf   # published
│   └── Project_en.pdf      # published
├── preview/            # Thumbnail for profile README
│   └── cv-preview.svg
└── source/             # Pointer to .tex files at repo root
```

LaTeX sources remain at the **repo root**. Only the English PDFs are published.

| Published file | Emphasis |
|----------------|----------|
| `Experience_en.tex` → `Experience_en.pdf` | Professional work, then selected projects |
| `Project_en.tex` → `Project_en.pdf` | TripBlogger and pet_store, then a concise work summary |

Vietnamese sources (`Experience_vi.tex`, `Project_vi.tex`) are kept in the repository for local use and are **not** linked from the profile or the viewer.

`resume.tex` is a generic template and is not published.

---

## 1. Compile `.tex` → PDF

### Option A — Local (`pdflatex`)

From the repository root:

```bash
pdflatex Experience_en.tex
pdflatex Project_en.tex
```

Run `pdflatex` twice if needed. Move outputs into `cv/pdf/` with the exact names above.

**Windows (PowerShell):**

```powershell
pdflatex Experience_en.tex; Move-Item -Force Experience_en.pdf cv\pdf\
pdflatex Project_en.tex;    Move-Item -Force Project_en.pdf cv\pdf\
```

### Option B — Overleaf

1. Upload each `.tex` file (or the whole project).
2. Compile → **Download PDF**.
3. Rename and place in `cv/pdf/`.

---

## 2. Enable GitHub Pages

Deploy from your **profile repo** `So-Much/So-Much`:

1. Push the `cv/` folder to `main`.
2. **Settings → Pages**
3. **Source:** Deploy from branch `main`
4. **Folder:** `/ (root)` *(not `/docs` — the viewer lives at `cv/index.html`)*
5. Save. Site is live in ~1–2 minutes.

### Live URLs

| Resource | URL |
|----------|-----|
| **Framed viewer** | https://so-much.github.io/So-Much/cv/ |
| Experience | https://so-much.github.io/So-Much/cv/pdf/Experience_en.pdf |
| Projects | https://so-much.github.io/So-Much/cv/pdf/Project_en.pdf |

Direct raw downloads (for README badges):

```
https://github.com/So-Much/So-Much/raw/main/cv/pdf/Experience_en.pdf
```

---

## 3. Preview thumbnail (optional)

Replace `cv/preview/cv-preview.svg` with a real screenshot for a richer README card.

**From PDF (Poppler):**

```bash
pdftoppm -png -f 1 -l 1 -r 150 cv/pdf/Experience_en.pdf cv/preview/cv-preview
# rename output to cv-preview.png and update README img src
```

**Or:** open the viewer locally, screenshot the frame, save as `cv/preview/cv-preview.png`.

---

## 4. Push updates

```bash
git add cv/ README.md .github/workflows/validate-cv-pdfs.yml
git commit -m "Update CV PDFs"
git push origin main
```

GitHub Pages redeploys automatically. The optional CI workflow warns if any PDF is missing.

---

## 3-tier approach (how recruiters reach your CV)

| Tier | What | Where |
|------|------|-------|
| **1** | Preview card + download badges | GitHub profile README |
| **2** | Framed in-browser PDF viewer | GitHub Pages `cv/index.html` |
| **3** | Direct PDF file | `cv/pdf/*.pdf` or raw GitHub URLs |

---

## Local preview

Open `cv/index.html` in a browser (or use a simple static server). The viewer checks for PDFs and shows a setup message if files are missing.

```bash
# Python 3
cd cv && python -m http.server 8080
# → http://localhost:8080/
```

---

## Alternative: dedicated `So-Much/cv` repo

You can also host only the `cv/` contents in a separate repo `So-Much/cv` for a shorter URL (`https://so-much.github.io/cv/`). The profile-repo path above keeps everything in one place.

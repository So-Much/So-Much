# CV GitHub Pages Site

A minimal landing page for **Luu Minh Nhieu** (@So-Much) CV PDFs — matches the purple gradient aesthetic of your [GitHub profile README](https://github.com/So-Much/So-Much).

**Live URL (after deploy):** [https://so-much.github.io/cv/](https://so-much.github.io/cv/)

---

## CV variants (LaTeX sources)

Only the **English** resumes are published.

| File | Emphasis |
|------|----------|
| `Experience_en.tex` | Professional work, then selected projects |
| `Project_en.tex` | TripBlogger and pet_store, then a concise work summary |

Vietnamese `.tex` files in the parent folder are local drafts and are not deployed.

> `resume.tex` is a generic template and is not published.

---

## Deploy to GitHub Pages (recommended)

### Step 1 — Compile LaTeX to PDF

Compile each `.tex` file locally or in [Overleaf](https://www.overleaf.com):

```bash
# From d:\Work\Personal_Infomation\
pdflatex Experience_en.tex
pdflatex Project_en.tex
```

Run `pdflatex` twice if references/TOC need a second pass. Overleaf: open each file → Menu → Download PDF.

### Step 2 — Add PDFs to this folder

Copy the published PDFs into `github-pages-cv/pdf/`:

```
github-pages-cv/
├── index.html
├── README.md
└── pdf/
    ├── Experience_en.pdf
    └── Project_en.pdf
```

### Step 3 — Create GitHub repo

**Option A — Dedicated repo (recommended)**

```bash
cd github-pages-cv
git init
git add index.html README.md pdf/
git commit -m "Add CV landing page"
gh repo create So-Much/cv --public --source=. --push
```

**Option B — `gh-pages` branch on an existing repo**

Push only the contents of `github-pages-cv/` to a `gh-pages` branch.

### Step 4 — Enable GitHub Pages

1. Go to **Settings → Pages** on `So-Much/cv`
2. **Source:** Deploy from branch `main` (or `gh-pages`)
3. **Folder:** `/ (root)`
4. Save — site goes live in ~1–2 minutes at **https://so-much.github.io/cv/**

### Step 5 — Link from profile README

Paste the snippet from [`profile-readme-snippet.md`](./profile-readme-snippet.md) into your `So-Much/So-Much` README.

---

## URL structure

| Resource | URL |
|----------|-----|
| Landing page | `https://so-much.github.io/cv/` |
| Experience | `https://so-much.github.io/cv/pdf/Experience_en.pdf` |
| Projects | `https://so-much.github.io/cv/pdf/Project_en.pdf` |

---

## Alternative hosting options

### 1. Direct PDF links in profile README (simplest)

Upload PDFs to a repo (e.g. `So-Much/cv` under `pdf/`) and link directly — no landing page needed:

```markdown
📄 **CV:** [Experience EN](https://github.com/So-Much/cv/raw/main/pdf/Experience_en.pdf) · [Project EN](https://github.com/So-Much/cv/raw/main/pdf/Project_en.pdf)
```

**Pros:** Zero setup beyond uploading files. **Cons:** No polished picker UI; raw GitHub URLs are less friendly on mobile.

### 2. Overleaf shared link

Upload `.tex` files to Overleaf → **Share** → turn on link sharing → add the view link to your README.

**Pros:** Always shows latest compiled version if you edit in Overleaf. **Cons:** Requires Overleaf account; visitors see Overleaf UI, not your brand.

### 3. LinkedIn Featured section

Upload PDF under **Profile → Add profile section → Recommended → Add featured** (media link or document).

**Pros:** Visible to recruiters on LinkedIn. **Cons:** Not linkable from GitHub; one file per slot (pick Experience EN or Project EN).

---

## Updating your CV

1. Edit the `.tex` files in `Personal_Infomation/`
2. Recompile → replace PDFs in `pdf/`
3. Commit and push — GitHub Pages updates automatically

---

## Local preview

Open `index.html` in a browser. PDF buttons will 404 until you add files to `pdf/`.

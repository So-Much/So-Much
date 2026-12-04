# Combined CV (TripBlogger + Experience) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a one-page English LaTeX CV (`Combined_en.tex`) that gives equal weight to Net Viet experience and TripBlogger.

**Architecture:** Copy the Jake’s Resume preamble from `Experience_en.tex`. Replace the short Side Projects blurb with a full Featured Project section for TripBlogger (4 bullets from `Project_en.tex`). Extend Summary and Skills per the approved spec. Do not modify existing Experience/Project TeX files.

**Tech Stack:** LaTeX (`pdflatex` or equivalent), Jake’s Resume macros already in-repo.

**Spec:** `docs/superpowers/specs/2026-09-26-combined-cv-design.md`

## Global Constraints

- English only for this deliverable
- One letter page maximum
- Equal pillars: Experience (5 bullets) + TripBlogger (4 bullets)
- No pet_store on this PDF
- Do not edit `Experience_en.tex`, `Experience_vi.tex`, `Project_en.tex`, or `Project_vi.tex`
- Contact facts must match `Experience_en.tex`
- Overflow: shorten Summary first, then Experience bullet 5 wording — never drop below 4 Experience or 4 TripBlogger bullets without user approval

## File map

| File | Role |
|------|------|
| Create: `Combined_en.tex` | Full combined CV source |
| Optional create/update: `cv/pdf/Combined_en.pdf` | Compiled PDF sibling of existing Experience/Project PDFs |
| Do not touch | `Experience_*.tex`, `Project_*.tex` |

---

### Task 1: Create `Combined_en.tex`

**Files:**
- Create: `Combined_en.tex`
- Reference (read only): `Experience_en.tex`, `Project_en.tex`
- Optional output: `cv/pdf/Combined_en.pdf`

**Interfaces:**
- Consumes: preamble + contact + experience bullets from `Experience_en.tex`; TripBlogger bullets from `Project_en.tex`
- Produces: `Combined_en.tex` that compiles to a one-page PDF

- [ ] **Step 1: Write `Combined_en.tex` with full content below**

Create `D:\Work\Personal_Infomation\Combined_en.tex` with exactly this content (UTF-8):

```latex
\documentclass[letterpaper,11pt]{article}

\usepackage{latexsym}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage{marvosym}
\usepackage[usenames,dvipsnames]{color}
\usepackage{verbatim}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage[english]{babel}
\usepackage{tabularx}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

\addtolength{\oddsidemargin}{-0.5in}
\addtolength{\evensidemargin}{-0.5in}
\addtolength{\textwidth}{1in}
\addtolength{\topmargin}{-.5in}
\addtolength{\textheight}{1.0in}

\urlstyle{same}
\raggedbottom
\raggedright
\setlength{\tabcolsep}{0pt}

\titleformat{\section}{
  \vspace{-4pt}\scshape\raggedright\large
}{}{0em}{}[\color{black}\vline height 1.5pt width \linewidth\vspace{-5pt}]

\newcommand{\resumeItem}[1]{
  \item\small{
    {#1 \vspace{-2pt}}
  }
}

\newcommand{\resumeSubheading}[4]{
  \vspace{-2pt}\item
    \begin{tabular*}{0.97\textwidth}[t]{l@{\extracolsep{\fill}}r}
      \textbf{#1} & #2 \\
      \textit{\small#3} & \textit{\small #4} \\
    \end{tabular*}\vspace{-7pt}
}

\newcommand{\resumeProjectHeading}[2]{
    \item
    \begin{tabular*}{0.97\textwidth}{l@{\extracolsep{\fill}}r}
      \small#1 & #2 \\
    \end{tabular*}\vspace{-7pt}
}

\renewcommand\labelitemii{$\vcenter{\hbox{\tiny$\bullet$}}$}
\newcommand{\resumeSubHeadingListStart}{\begin{itemize}[leftmargin=0.15in, label={}]}
\newcommand{\resumeSubHeadingListEnd}{\end{itemize}}
\newcommand{\resumeItemListStart}{\begin{itemize}}
\newcommand{\resumeItemListEnd}{\end{itemize}\vspace{-5pt}}

\begin{document}

\begin{center}
    \textbf{\Huge \scshape LUU MINH NHIEU} \\ \vspace{4pt}
    \small +84 389 145 080 $|$ \href{mailto:minhnhieu50@gmail.com}{\underline{minhnhieu50@gmail.com}} $|$
    \href{https://www.linkedin.com/in/nhi\%E1\%BB\%81u-minh-135541368/}{\underline{linkedin.com/in/nhieu-minh}} $|$
    \href{https://github.com/So-Much}{\underline{github.com/So-Much}}
\end{center}

\section{Summary}
\begin{itemize}[leftmargin=0.15in, label={}]
  \small{\item{
    Full-stack Software Engineer with \textbf{2 years} shipping production \textbf{web, mobile, and backend} features. Targeting \textbf{NestJS / React / React Native} roles; also ships \textbf{Spring Boot} and \textbf{Android} in production. Flagship side project: \textbf{TripBlogger} (travel platform monorepo).
  }}
\end{itemize}

\section{Technical Skills}
 \begin{itemize}[leftmargin=0.15in, label={}]
    \small{\item{
     \textbf{Languages}{: TypeScript, JavaScript, Java, Python, SQL} \\
     \textbf{Backend}{: NestJS, Spring Boot, Node.js, Express, FastAPI, TypeORM, REST, JWT, OAuth} \\
     \textbf{Frontend \& mobile}{: React, Expo/React Native, Flutter, Android (Java), Tailwind CSS} \\
     \textbf{Data \& tools}{: SQL Server, MongoDB, Redis, Socket.IO, Docker, Git, GitLab CI, Jest}
    }}
 \end{itemize}

\section{Experience}
  \resumeSubHeadingListStart
    \resumeSubheading
      {Software Engineer}{Oct 2024 -- Present}
      {Net Viet Software Solutions}{HCMC, Vietnam}
      \resumeItemListStart
        \resumeItem{Own factory-floor features end-to-end --- BA clarification, implementation, QA, and sprint release --- across \textbf{Android}, \textbf{Flutter}, \textbf{React}, and \textbf{Spring Boot}.}
        \resumeItem{Built warehouse and quality-control flows: export/receipt/delivery slips, packing confirmation, and inspection wizards at \textbf{3} checkpoints with \textbf{AQL} grading, defect photos, and digital signatures.}
        \resumeItem{Hardened concurrent barcode scanning: moved inline SQL to \textbf{stored procedures}, added \textbf{connection pooling}, removed \textbf{N+1} queries, and used queues plus uniqueness constraints to stop race conditions and duplicate records.}
        \resumeItem{Sole developer of a \textbf{7}-dashboard executive \textbf{BI} platform (\textbf{React}/\textbf{TypeScript} + \textbf{Spring Boot}/\textbf{JPA}): \textbf{JWT} auth, hexagonal/feature-based layout, and \textbf{Docker} deployment.}
        \resumeItem{Shipped \textbf{RFID}-to-order mapping (\textbf{Flutter} + \textbf{Spring Boot}) with quantity validation, instant alerts, and \textbf{GitLab CI}; automated \textbf{SQL Server} $\rightarrow$ \textbf{Google Sheets} reporting so ops no longer export by hand.}
      \resumeItemListEnd
  \resumeSubHeadingListEnd

\section{Featured Project}
  \resumeSubHeadingListStart
    \resumeProjectHeading
        {\textbf{TripBlogger} $|$ \emph{NestJS, Expo/React Native, TypeScript, TypeORM, Redis, Socket.IO} $|$ \href{https://github.com/So-Much/tripblogger}{\underline{GitHub}}}{Personal, 2026}
        \resumeItemListStart
          \resumeItem{Built a travel platform as an \textbf{npm-workspaces} monorepo (\textbf{NestJS} API, \textbf{Expo} app, shared TypeScript package) so the same itinerary engine runs on server and client --- optimistic UI cannot drift from the API.}
          \resumeItem{Implemented production-style auth: \textbf{JWT} access/refresh rotation with device-scoped, bcrypt-hashed tokens, \textbf{Google} sign-in, guest sessions, role/status \textbf{guards}, and tiered rate limiting.}
          \resumeItem{Integrated four map providers (OSRM, Overpass, Photon, Nominatim) behind \textbf{Redis} caches keyed by geohash, plus a day scheduler that reports opening-hours and travel conflicts instead of guessing.}
          \resumeItem{Shipped a \textbf{JWT}-authenticated \textbf{Socket.IO} feed that patches \textbf{TanStack Query} in place, and commerce (cart, guest checkout, COD, coupons) with atomic stock updates; covered by \textbf{Jest} unit tests.}
        \resumeItemListEnd
  \resumeSubHeadingListEnd

\section{Education}
  \resumeSubHeadingListStart
    \resumeSubheading
      {Ton Duc Thang University}{HCMC, Vietnam}
      {Bachelor --- Computer Networks and Data Communications}{2021 -- 2025}
  \resumeSubHeadingListEnd

\section{Languages}
\begin{itemize}[leftmargin=0.15in, label={}]
  \small{\item{
    \textbf{Vietnamese}{: Native} $|$ \textbf{English}{: CEFR B1 --- Aptis, British Council (Oct 2024)}
  }}
\end{itemize}

\end{document}
```

- [ ] **Step 2: Verify sibling TeX files were not modified**

Run (PowerShell, from `D:\Work\Personal_Infomation`):

```powershell
git status -- Experience_en.tex Experience_vi.tex Project_en.tex Project_vi.tex
```

Expected: no modifications to those four files (they may still be untracked if never committed — that is fine; they must not show as modified by this task).

- [ ] **Step 3: Compile to PDF**

Run:

```powershell
pdflatex -interaction=nonstopmode Combined_en.tex
```

If `pdflatex` is missing, try:

```powershell
latexmk -pdf -interaction=nonstopmode Combined_en.tex
```

Expected: exit code 0; produces `Combined_en.pdf` in the repo root. Fix any TeX errors before continuing.

- [ ] **Step 4: Verify exactly one page**

Run:

```powershell
# Prefer pdfinfo if available
pdfinfo Combined_en.pdf | Select-String "Pages"
```

If `pdfinfo` is unavailable:

```powershell
# PowerShell + .NET (works without Poppler)
Add-Type -AssemblyName System.IO.Compression.FileSystem
# Fallback: open PDF and confirm visually, or use:
python -c "import sys; print('install pypdf or use pdfinfo')"
```

Or with Python if `pypdf` is installed:

```powershell
python -c "from pypdf import PdfReader; r=PdfReader('Combined_en.pdf'); print(len(r.pages)); assert len(r.pages)==1"
```

Expected: `Pages: 1` (or assert passes).

If more than one page, apply overflow rule in order:
1. Shorten Summary to a single sentence (drop the TripBlogger clause from Summary; keep the Featured Project section).
2. Shorten Experience bullet 5 wording only.
3. Stop and ask the user if still overflowing.

- [ ] **Step 5: Copy PDF next to siblings (optional but preferred)**

```powershell
Copy-Item -Force Combined_en.pdf cv\pdf\Combined_en.pdf
```

Expected: `cv\pdf\Combined_en.pdf` exists alongside `Experience_en.pdf` and `Project_en.pdf`.

- [ ] **Step 6: Content checklist (manual)**

Confirm by reading the PDF or TeX:
- Header contact matches `Experience_en.tex`
- Summary mentions 2 years + TripBlogger
- Skills include Socket.IO
- Experience has 5 bullets; Featured Project / TripBlogger has 4 bullets
- No pet_store anywhere
- Education + Languages present as one-liners

- [ ] **Step 7: Commit (only if user asks to commit)**

Do **not** commit unless the user explicitly requests a commit. If they do:

```powershell
git add Combined_en.tex cv/pdf/Combined_en.pdf
git commit -m "Add combined English CV highlighting TripBlogger and Net Viet experience."
```

Clean aux files optionally (do not commit):

```powershell
Remove-Item -ErrorAction SilentlyContinue Combined_en.aux, Combined_en.log, Combined_en.out
```

---

## Spec coverage (self-review)

| Spec requirement | Task |
|------------------|------|
| New `Combined_en.tex` | Task 1 Step 1 |
| Dual-pillar layout | Task 1 Step 1 sections |
| Summary / Skills / Experience / TripBlogger / Education / Languages | Task 1 Step 1 |
| No pet_store; siblings untouched | Task 1 Steps 1–2, 6 |
| One letter page + overflow rule | Task 1 Steps 3–4 |
| Optional `cv/pdf/Combined_en.pdf` | Task 1 Step 5 |
| Contact facts match Experience | Task 1 Steps 1, 6 |

No placeholders remaining. Single subsystem — no plan split needed.

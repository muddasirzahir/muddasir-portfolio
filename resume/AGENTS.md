# Resume Management

`resume.docx` is the editable master. `resume.pdf` is generated from it — never edit the PDF directly.

## Update workflow

1. Edit `resume/resume.docx` with python-docx (do NOT rebuild the document — load and edit in place to preserve layout):
   - `pip install python-docx`
   - Replace text across paragraphs AND table cells (headers contain the contact block). Handle text split across runs: keep the first run, blank the rest.
2. Convert to PDF:
   ```bash
   soffice --headless --convert-to pdf --outdir resume resume/resume.docx
   ```
3. Copy the PDF to `public/resume.pdf` so the site can serve it:
   ```bash
   cp resume/resume.pdf public/resume.pdf
   ```
4. Commit and push — Vercel auto-deploys.

## Notes

- Site "Get Resume" button links to `/resume.pdf` (see `utils/data/personal-data.js` → `resume`).
- LibreOffice is installed on the VPS for conversion (`soffice`).
- Keep it to ~1 page; verify pagination after each edit.

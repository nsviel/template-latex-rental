# French rental application template

A LaTeX template for assembling a French rental application with a cover page, a table of contents, and sections for the tenant and guarantors. See [dossier.pdf](dossier.pdf) for a compiled example.

Edit `src/cover_page.tex` and adapt the document lists in `src/doc_*.tex`. Work in a private copy when replacing the sample files under `doc/` with your own documents. Keep the referenced filenames and page selections in sync with your files.

From the repository root, run pdfLaTeX twice to update the table of contents.

```sh
pdflatex dossier.tex
pdflatex dossier.tex
```

See [LICENSE](LICENSE).

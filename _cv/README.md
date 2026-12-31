# Resume and CV Sources

| Source | Document |
|---|---|
| `Wanglong_Lu_Resume.tex` | Applied Scientist resume |
| `Wanglong_Lu_ML_Engineer_Resume.tex` | Machine Learning Engineer resume |
| `Wanglong_Lu_CV.tex` | Full CV |
| `Wanglong_Lu_Chinese_Resume.json` | Chinese resume |

## Build

Run from the repository root:

```sh
ruby _cv/build.rb                  # all documents
ruby _cv/build.rb --resumes-only   # resumes only
```

Requirements: `pdflatex` with Latin Modern, Poppler (`pdfinfo`, `pdftoppm`), and Python with ReportLab. Set `CV_PYTHON` to choose the Python executable, and `CV_CJK_FONT` / `CV_CJK_BOLD_FONT` to choose the Chinese TrueType fonts.

The build writes the PDFs to `files/cv/`, refreshes the page previews, and updates `_data/cv_documents.yml`. The bibliography and patent sections of the full CV are generated from `_publications/` and `_data/patents.yml`. Commit the generated files together with the sources; GitHub Pages does not compile LaTeX.

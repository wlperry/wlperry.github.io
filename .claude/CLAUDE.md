# Project instructions for Claude

## Environment
- This is a Docker sandbox with R, Quarto, pandoc, and poppler-utils installed.
- Core packages: tidyverse, here, janitor, afex, lme4, lmerTest, glmmTMB, DHARMa,
  emmeans, multcomp, car, performance, vegan, FactoMineR, factoextra, broom,
  broom.mixed, ggeffects, patchwork, rmarkdown, knitr, quarto.
- Run R with `Rscript file.R` or `Rscript -e '...'`. Render with `quarto render`.
- If a package is missing, install it with `install.packages()` and tell me which
  one so I can add it to setup_env.R.

## Reference library (if mounted)
- Read-only reference material is in `/references` (textbooks, papers, course notes).
- Check `/references` before guessing at methods, notation, or course conventions.
- For long PDFs, extract text first instead of reading the whole PDF:
  `pdftotext -layout /references/book.pdf /tmp/book.txt`, then search it with `grep -n`.
- Cite the file and page/section you relied on.

## Coding conventions (edit to taste)
- Tidyverse style, `%>%` pipe, explicit pipelines rather than loops.
- Object suffixes: `_df` data frames, `_plot` plots, `_model` models.
- Name every Quarto/R Markdown chunk.
- Check model assumptions (DHARMa residuals) before reporting results.

## This project
- What it is:
- Data lives in:
- Outputs go to:

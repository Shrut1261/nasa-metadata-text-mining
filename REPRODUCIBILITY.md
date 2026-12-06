# Reproduce and validate this project

Run `python scripts/check_source.py` from the repository root. CI validates Python syntax, XML structure, committed input headers, and R syntax where applicable. These checks do not certify analytical results, fit models, or call paid APIs.

## R dependencies

In R, run:

```r
install.packages(c("ggraph", "igraph", "jsonlite", "tidytext", "tidyverse", "topicmodels", "widyr"))
```

Run the analysis with `Rscript "<script-name>.R"` from any directory. In an interactive R session, set the working directory to the repository root first.


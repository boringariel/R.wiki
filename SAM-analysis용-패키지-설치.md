### siggenes 설치

```{.R}
if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install("siggenes", version = "3.8")
```

---
### samr 설치

```{.R}
source("http://bioconductor.org/biocLite.R")
biocLite("samr")
```
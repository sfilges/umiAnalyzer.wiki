## Installation instructions

umiAnalyzer has been developed and tested using R 4.1. Using other versions of R may cause errors or unwanted functionality.

Install from CRAN
------------

Once available on [CRAN](https://cran.r-project.org/):

```r
install.packages("umiAnalyzer")
```

Using [devtools](https://www.rdocumentation.org/packages/devtools/versions/2.4.2)
------------

In the R studio console, type:

```r
devtools::install_github("sfilges/umiAnalyzer")
```
to get the current stable version or use the following for the latest development version:

```r
devtools::install_github("sfilges/umiAnalyzer", ref = "devel")
```

Clone from GitHub
------------

```
git clone https://github.com/sfilges/umiAnalyzer
```

```
cd umiAnalyzer/
R CMD INSTALL --no-multiarch --with-keep.source --resave-data umiAnalyzer
```



# phenoloom <picture class="cttir-readme-logo"><source class="cttir-logo-dark-source" media="(prefers-color-scheme: dark)" srcset="man/figures/logo-with-name-dark.png" /><img src="man/figures/logo-with-name.png" align="right" alt="phenoloom logo" width="120" height="139" /></picture>

Package maintainer R. Heller ([ORCID 0000-0001-8006-9742](https://orcid.org/0000-0001-8006-9742))


Zenodo DOI reserved for the release: `10.5281/zenodo.24426401` (not yet published).


**CTTIR Spatial Biology Suite**

An installation framework that brings together these four packages and their
required R dependencies:

| Package | Role |
|:--|:--|
| [segmantR](https://github.com/CTTIR/segmantR) | Cell segmentation |
| [cellspecR](https://github.com/CTTIR/cellspecR) | Validated cell tables |
| [gatekeepR](https://github.com/CTTIR/gatekeepR) | Marker gating and phenotyping |
| [phenoscapR](https://github.com/CTTIR/phenoscapR) | Spatial analysis and visualisation |

## Install

The package declares R 4.1 or later. Current member packages and their own
dependencies must also support the R version in use. The documented source
installation was exercised with R 4.6.1 on ARM64 macOS; this does not qualify
every older R or native-library combination.

```r
install.packages(
  "phenoloom",
  repos = c("https://cttir.r-universe.dev", getOption("repos"))
)
```

The member packages are declared in `Imports` and are distributed through the
[CTTIR R-universe](https://cttir.r-universe.dev), which the package declares in
`Additional_repositories`; their other required dependencies come from CRAN and
Bioconductor. The installation includes required dependencies recursively but
not optional packages in `Suggests`. R-universe builds follow the members'
current GitHub default branches. A fresh R library keeps an analysis
environment separate from other projects.

Required geospatial packages include `sf` and `stars`. Prefer compatible CRAN
binaries where available. Source builds require the compiler and GDAL, GEOS,
PROJ and other system libraries described in the
[official sf installation instructions](https://r-spatial.github.io/sf/#installing).
On Windows, source compilation requires Rtools matching R. On macOS, source
compilation requires the Xcode Command Line Tools; CRAN binaries and Homebrew
source installations have different native-library layouts.

`imager` is optional in the currently tested `segmantR` 0.3.0. If you choose a
workflow that needs it, follow its
[platform prerequisites](https://dahtah.github.io/imager/#dependencies), including
XQuartz for the documented macOS installation. Optional segmentation engines
such as Cellpose, StarDist, and Mesmer require separate setup through `segmantR`;
this metapackage does not install their environments or model weights.

## Verify and start

Load the member namespaces and exercise the documented synthetic cell table:

```r
members <- c("segmantR", "cellspecR", "gatekeepR", "phenoscapR")
invisible(lapply(members, loadNamespace))
x <- cellspecR::cs_example()
cellspecR::cs_assert_valid(x)
x
```

This checks an installed software path using fictional data. It does not
validate a segmentation model or establish biological or clinical performance.
There is no need to call `library(phenoloom)`: it exports no functions and does
not attach the member packages.

For canonical cell-table storage, choose a new output directory:

```r
folder <- tempfile("cellspec-example-")
cellspecR::cs_write(x, folder)
restored <- cellspecR::cs_read_cellspec(folder)
cellspecR::cs_assert_valid(restored)
```

Consult each member's documentation for its analysis workflows. Installing the
suite does not by itself qualify every combination of those workflows.

## Check suite interoperability

From a GitHub checkout, run the installed member packages through a small
synthetic acceptance test:

```sh
Rscript --vanilla tools/check-suite.R
```

The script checks canonical Parquet and TSV round trips (including text with
double quotes), preservation of cell and image identities, explicit-threshold
gating against a direct calculation, within-image spatial counts, and
segmentation features with known physical coordinates and areas. It uses
temporary files and prints installed versions, available source revisions and
session information. Run it in the library used for your analysis. A missing
revision is reported as unknown.

The suite-integration workflow runs these checks on Linux, macOS and Windows
against recorded checkouts of the members' default branches. It also runs
weekly to detect changes in member packages between metapackage updates. This
qualifies the stated synthetic software contracts; external segmentation
engines, scientific validity and all possible workflows require separate tests.

## Record an analysis environment

Default-branch installation is a moving target. Keep the installed versions and
GitHub revisions with the analysis, alongside inputs, configuration and results:

```r
packages <- c("phenoloom", members)
versions <- do.call(rbind, lapply(packages, function(package) {
  d <- utils::packageDescription(package)
  sha <- d[["RemoteSha"]]
  if (is.null(sha)) sha <- NA_character_
  data.frame(package = package, version = d[["Version"]], revision = sha)
}))
versions
sessionInfo()
```

A missing revision means the installation did not record a GitHub SHA; it does
not identify a particular source commit. Preserve a project library or lockfile
when exact reinstallation matters. Pinning only `phenoloom` does not pin its
floating member sources or their transitive dependencies.

## Distribution status

The CTTIR R-universe is the installation path. It builds packages separately
and asynchronously; a registry entry does not prove that every suite binary is
already available. phenoloom cannot be submitted to CRAN until its four member
packages are available from CRAN, because CRAN requires strong dependencies to
be in mainstream repositories. See the
[maintenance record](https://github.com/CTTIR/phenoloom/blob/main/planning/maintenance-2026-11-03.md)
for exact observed versions, checks and outstanding distribution gates.

## Licence

[MIT](https://github.com/CTTIR/phenoloom/blob/main/LICENSE.md). Member packages and external engines retain their own
licences. Development orchestration remains excluded from Git and R builds.

## Branding

Editable R sources and regeneration instructions are in
[tools/branding](https://github.com/CTTIR/phenoloom/tree/main/tools/branding).

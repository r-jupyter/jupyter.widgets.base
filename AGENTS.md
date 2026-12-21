# AGENTS.md

Instructions for coding agents and contributors.

## What this is

Building blocks for [Jupyter widgets](https://ipywidgets.readthedocs.io/)
in R, in the xeus-r kernel: the R6 classes `Widget`, `DOMWidget`,
`Layout` and `Style` (`R/`), widget factories, and `mime_bundle()`
methods that display widgets.

Related packages: [jupyter.widgets.generate](https://github.com/r-jupyter/jupyter.widgets.generate)
generates control classes from the widget model specification;
[jupyter.widgets.controls](https://github.com/r-jupyter/jupyter.widgets.controls)
holds them and builds on the classes here.

## Build and check

```r
devtools::document()   # roxygen2: NAMESPACE and man/
devtools::check()
```

Edit `README.Rmd`, then knit `README.md`. CI runs R CMD check on
Linux and Windows, macOS on `main` only, and R 4.5.0, the minimum
(`.github/workflows/R-CMD-check.yaml`).

There are no automated tests yet. Add testthat (3rd edition) tests
with new behaviour.

## Invariants

- The comm target `jupyter.widget` and the messages follow the Jupyter
  widgets protocol (ipywidgets `packages/schema/messages.md`): the
  front end relies on them.
- Generated code in jupyter.widgets.controls uses the classes here.
  When their interface changes, regenerate controls and check it.

## Dependency on hera and xeus-r

hera is the R package of the [xeus-r](https://github.com/jupyter-xeus/xeus-r)
kernel. This package needs hera 1.0.0 or later, the first release for
xeus-r 1.0.0: CRAN's hera 0.1.1 is an older, incompatible version. Until
hera 1.0.0 is on CRAN, `Remotes` installs it from
[r-jupyter/hera](https://github.com/r-jupyter/hera).

- Use the kernel only through hera's API. Today: `CommManager`,
  `mime_bundle()`, `mime_types()`, `is_xeusr()`. hera 1.0.0 also has
  `comm_new()` and `comm_register_target()`; prefer them.
- The package must load outside a kernel. Guard kernel-only setup with
  `is_xeusr()`.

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
Linux, macOS and Windows (`.github/workflows/R-CMD-check.yaml`).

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
kernel. It is not on CRAN. CI installs it with
`github::jupyter-xeus/xeus-r/hera`; this changes when hera moves to
[r-jupyter/hera](https://github.com/r-jupyter/hera)
(jupyter-xeus/xeus-r#314).

- Use the kernel only through hera's API. Today: `CommManager`,
  `mime_bundle()`, `mime_types()`, `is_xeusr()`. hera's next API adds
  `new_comm()` and `register_comm_target()`; prefer them once released.
- The package must load outside a kernel. Guard kernel-only setup with
  `is_xeusr()`.

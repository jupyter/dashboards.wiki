# DRAFT

This page documents:

1. The fields written to notebook documents (`.ipynb` files) by the `jupyter-incubator/dashboards` extension as of version 0.4.0
2. The interpretation of these fields to render a notebook as a dashboard used in `jupyter-incubator/dashboards`, `jupyter-incubator/dashboards_bundlers`, and `jupyter-incubator/dashboards_server`

[This format will almost certainly change](https://github.com/jupyter/roadmap/pull/8/files#diff-04c6e90faac2675aa89e2176d2eec7d8R220) ahead of the 1.0 release of the dashboard layout extension.

## Notebook Fields

The following snippet of JSON shows the fields read and written by the dashboard projects. The more formal JSON Schema appears at the bottom of this post.

```
{
  "metadata": {
    "urth": {                                // original project codename
      "dashboard": {                         // dashboard tool metadata section
        "layout": "grid|report",             // algorithm to use for layout, grid if unspecified
        "cellMargin": <int:10>,              // in grid layout, vertical margin between cells in pixels
        "defaultCellHeight": <int:20>,       // in grid layout, height in pixels of a logical row
        "maxColumns": <int:12>               // in grid layout, total number of logical columns
      }
    }
  },
  "cells": [
    {
      "metadata": {
        "urth": {
          "dashboard": {
            "hidden": <bool:false>,          // if the cell output+widget area are visible in the layout
            "row": <int:0>,                  // in grid layout, logical row position
            "col": <int:0>,                  // in grid layout, logical column position
            "width": <int:6>,                // in grid layout, logical width
            "height": <int:2>                // in grid layout, logical height
          }
        }
      }
    }
  ]
}
```

## Rendering

A dashboard renderer is responsible for reading the notebook document, executing cell inputs, and placing *cell outputs* in a *dashboard layout*. *Cell outputs* include anything that Jupyter Notebook 4.x renders in the cell output subarea or cell widget subarea in response to kernel messages or client-side events. A *dashboard layout* defines how cell outputs are positioned and sized with respect to one another.

There are two defined layout types, report and grid. The notebook can have one and only one layout associated with it indicated in the `metadata.urth.dashboard.layout` field. A renderer must read this field and then adhere to these constraints in order to render a conforming layout.

### Report Layout

* All cell inputs execute in the order defined by the notebook `cells` array.
* Cell outputs appear on the screen arranged top-to-bottom in order of execution.
* Cell outputs are spaced vertically so that no two cell outputs overlap on initial render, and so that there is a renderer determined amount of whitespace between cell outputs.
* Cell outputs that have variable width (e.g., text) are constrained (or not) according to the whims of the renderer.
* Cells that have a true value in the field `urth.dashboard.hidden` do not appear in the layout and reserve no space in the layout.

#### Grid Layout

TODO:
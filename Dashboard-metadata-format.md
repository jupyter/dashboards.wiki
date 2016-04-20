# DRAFT

This page documents the format of the metadata the Jupyter dashboards incubator extensions currently read/write as of version 0.4.0 of `jupyter-incubator/dashboards`. [This format will change](https://github.com/jupyter/roadmap/pull/8/files#diff-04c6e90faac2675aa89e2176d2eec7d8R220) ahead of the 1.0 release of the dashboard layout extension.

## TODO

* layout mode descriptions of coordinates and viewport
* real JSON schema

## Critical Fields

```
{
  "metadata": {
    "urth": {                                         // original project codename
      "dashboard": {                                  // dashboard tool metadata section
        "layout": "grid|report",                      // algorithm to use for layout, grid if unspecified
        "cellMargin": <int:10>,                       // in grid layout, vertical margin between cells in pixels
        "defaultCellHeight": <int:20>,                // in grid layout, height in pixels of a logical row
        "maxColumns": <int:12>                        // in grid layout, total number of logical columns
      }
    }
  },
  "cells": [
    {
      "metadata": {
        "urth": {
          "dashboard": {
            "hidden": <bool:false>,                   // if the cell output+widget area are visible in the layout
            "row": <int:0>,                           // in grid layout, logical row position
            "col": <int:0>,                           // in grid layout, logical column position
            "width": <int:6>,                         // in grid layout, logical width
            "height": <int:2>                         // in grid layout, logical height
          }
        }
      }
    }
  ]
}
```

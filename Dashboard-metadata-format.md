# DRAFT

This page documents the format of the metadata the Jupyter dashboards incubator extensions currently read/write as of version 0.4.0 of `jupyter-incubator/dashboards`. [This format will change](https://github.com/jupyter/roadmap/pull/8/files#diff-04c6e90faac2675aa89e2176d2eec7d8R220) ahead of the 1.0 release of the dashboard layout extension.

## TODO

* layout mode descriptions of coordinates and viewport
* real JSON schema

## Critical Fields

```
{
  "metadata": {
    "urth": {                                                          // original project codename
      "dashboard": {                                                   // dashboard tool in the project
        "layout": "grid|report",                                       // see grid and report layout sections
        "cellMargin": <int:10>,                                        // 
        "defaultCellHeight": <int:20>,                                 //
        "maxColumns": <int:12>                                         // total number of logical columns
      }
    }
  },
  "cells": [
    {
      "metadata": {
        "urth": {
          "dashboard": {
            "hidden": <bool:false>,                                    // if the output/widget area is visible in the layout
            "row": <int:0>,                                            // logical row position
            "col": <int:0>,                                            // logical column position
            "width": <int:6>,                                          // logical width
            "height": <int:2>                                          // logical height
          }
        }
      }
    }
  ]
}
```

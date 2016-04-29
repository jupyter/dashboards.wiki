```
[ANN] jupyter_dashboards v0.5.0 and jupyter_dashboards_bundlers v0.7.0
```

```
Hi all,

We recently released jupyter_dashboards v0.5.0 and jupyter_dashboards_bundlers v0.7.0.

What are they?
--------------

jupyter_dashboards is an extension to Jupyter Notebook 4.x. With it, you can arrange your notebook outputs in a grid or report layout. 

jupyter_dashboards_bundlers is also an extension to Jupyter Notebook 4.x. It lets you download or deploy notebooks with dashboard layouts as standalone web apps.

Both are part of the larger dashboards effort in jupyter-incubator which covers:

* Arranging notebook outputs in a grid or report layout (jupyter-incubator/dashboards)
* Bundling notebooks and associated assets for deployment as dashboards (jupyter-incubator/dashboards_bundlers)
* Serving notebook-defined dashboards as standalone web apps (jupyter-incubator/dashboards_server)

These components also have close ties to jupyter-incubator/declarativewidgets which provides one way (but not the only way) of enabling rich interactivity in notebook-defined dashboards.

jupyter_dashboards changes
--------------------------

* Add report layout for simple top-to-bottom, full-width dashboards
* Add buttons to move a cell to the top, bottom, or notebook order in layout mode
* Fix bokeh example race condition
* Fix browser scrolling when dragging cells in layout view
* Document the extension notebook metadata and rendering format on the wiki
* Make compatible with Jupyter Notebook 4.0.x to 4.2.x

jupyter_dashboards_bundlers changes
-----------------------------------

* Fix dashboard server bundle compatibility with jupyter-incubator/declarativewidgets>=0.5.0
* Add support for report layout in Thebe-based deployments
* Add bundler to download a zip for deployment on jupyter-incubator/dashboards_server
* Improve documentation about bundling associated assets
* Deprecate Thebe-based bundlers
* Make compatible with Jupyter Notebook 4.0.x to 4.2.x

Getting Started
---------------

Try the demos on our tmpnb site at http://jupyter.cloudet.xyz or in a Binder at http://mybinder.org/repo/jupyter-incubator/showcase. See the README in each repository for information on how to install the extensions yourself.

* https://github.com/jupyter-incubator/dashboards
* https://github.com/jupyter-incubator/dashboards_bundlers
* https://github.com/jupyter-incubator/dashboards_server

Please don't hesitate to report issues in our GitHub issue trackers.

Cheers!
```
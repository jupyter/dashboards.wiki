```
[ANN] jupyter-dashboards-server v0.5.0
```

```
Hi all,

We recently released jupyter-dashboards-server v0.5.0.

What is it?
-----------

jupyter-dashboards-server is a web application that can display notebooks as dynamic dashboards outside of the Jupyter Notebook server.

It is part of the larger dashboards effort in jupyter-incubator which covers:

* Arranging notebook outputs in a grid or report layout (jupyter-incubator/dashboards)
* Bundling notebooks and associated assets for deployment as dashboards (jupyter-incubator/dashboards_bundlers)
* Serving notebook-defined dashboards as standalone web apps (jupyter-incubator/dashboards_server)

These components also have close ties to jupyter-incubator/declarativewidgets which provides one way (but not the only way) of enabling rich interactivity in notebook-defined dashboards.

jupyter-dashboards-server changes
---------------------------------

* Use cookies for session storage
* Support install using npm
* Fix image style to better match render in Jupyter Notebook
* Fix websocket disconnections due to improper proxying
* Fix premature kernel ready event
* Add support for report layout
* Render notebooks with no layout metadata as reports
* Load `index` bundles in place of directory listings
* Fix cell styling to better match rendering in Jupyter Notebook
* Improve support for deployment on Cloud Foundry
* Add option to pass user authentication to kernel
* Fix redirect after login to exclude favicon
* Update `ipywidgets` support to 5.x, `jupyter-js-widgets` support to 1.x, and `jupyter_declarativewidgets` to 0.5.x

Getting Started
---------------

See the README in the project repository or on npmjs.org:

* https://www.npmjs.com/package/jupyter-dashboards-server
* https://github.com/jupyter-incubator/dashboards_server

Please don't hesitate to report issues in our GitHub issue tracker.

Cheers!
```
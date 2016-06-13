# Jupyter Dashboards

![](https://github.com/jupyter-incubator/dashboards/raw/master/etc/dashboards_intro.png)

The jupyter-incubator dashboards effort covers:

* Arranging notebook outputs in a grid- or report-like layout (https://github.com/jupyter-incubator/dashboards)
* Bundling notebooks and associated assets for deployment as dashboards https://github.com/jupyter-incubator/dashboards_bundlers)
* Serving notebook-defined dashboards as standalone web apps (https://github.com/jupyter-incubator/dashboards_server)

It is also has close ties to [jupyter-incubator/declarativewidgets](https://github.com/jupyter-incubator/declarativewidgets) which provides one way (but not the only way) of enabling rich interactivity in notebook-defined dashboards.

Taken together, these components are designed to facilitate the following use case:

* Alice authors a notebook document using Jupyter Notebook.
* Alice adds a dashboard layout to her notebook using the jupyter_dashboards extension.
* Alice associates required frontend assets with her notebook.
* Alice one-click deploys her notebook and associated assets to a jupyter_dashboards_server using jupyter_dashboards_bundlers.
* Bob visits the dashboards server.
* Bob interacts with Alice's notebook as a dashboard.
* Alice updates her notebook and redeploys it to the dashboards server.

This animation demonstrates the desired end-to-end workflow:

![](https://ibm.box.com/shared/static/t9zfbloipanirdm8u0vg3ggbmp5c1q8p.gif)

This workflow requires multiple Jupyter components working in concert. The [jupyter-incubator/dashboards_setup](https://github.com/jupyter-incubator/dashboards_setup) repository has a variety of starter recipes for deploying these components using Docker, Cloud Foundry, tmpnb, etc.

![](https://github.com/jupyter-incubator/dashboards_server/blob/master/etc/simple_deploy.png)
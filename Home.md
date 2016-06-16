# Jupyter Dashboards

## Problem

Alice is a Jupyter Notebook user. Alice prototypes data access, modeling, plotting, interactivity, etc. in a notebook. Now Alice needs to deliver a dynamic dashboard for non-notebook users. Today, Alice must step outside Jupyter Notebook and build a separate web application. Alice cannot simply transform her notebook into a secure, standalone dashboard application.

## Solution

The Jupyter dashboards effort covers:

* Arranging notebook outputs in a grid- or report-like layout (https://github.com/jupyter-incubator/dashboards)
* Bundling notebooks and associated assets for deployment as dashboards https://github.com/jupyter-incubator/dashboards_bundlers)
* Serving notebook-defined dashboards as standalone web apps (https://github.com/jupyter-incubator/dashboards_server)

It is also has close ties to [jupyter-incubator/declarativewidgets](https://github.com/jupyter-incubator/declarativewidgets) which provides one way (but not the only way) of enabling rich interactivity in notebook-defined dashboards.

Taken together, these components enable the following workflow:

![Jupyter dashboards workflow](https://raw.githubusercontent.com/wiki/jupyter-incubator/dashboards/images/workflow.png)

1. Alice authors a notebook document using Jupyter Notebook. She adds visualizations and interactive widgets.
2. Alice arranges her notebook cells in a grid- or report-like dashboard layout.
3. Alice one-click deploys her notebook and associated assets to a Jupyter Dashboards server.
4. Bob visits the dashboards server and interacts with Alice's notebook-turned-dashboard application.
5. Alice updates her notebook with new features and redeploys it to the dashboards server.

[Click here to see an animation](https://ibm.box.com/shared/static/t9zfbloipanirdm8u0vg3ggbmp5c1q8p.gif) showing this workflow in action using one of the [many example notebook-dashboards](https://github.com/jupyter-incubator/dashboards/tree/master/etc/notebooks) available in the project.

## Value

Jupyter Dashboards facilitate the transition from research and exploration in notebooks to the deployment of just-good-enough web applications for non-notebook users.

![CRISP-DM with respect to notebooks](https://raw.githubusercontent.com/wiki/jupyter-incubator/dashboards/images/methodology.png)

## Get Started

* Try the demo notebooks on a public tmpnb instance at  http://jupyter.cloudet.xyz
* See the  [jupyter-incubator/dashboards_setup](https://github.com/jupyter-incubator/dashboards_setup) repository for starter recipes to help you deploy the necssary components yourself using Docker, Cloud Foundry, tmpnb, etc.

![Jupyter dashboards components](https://github.com/jupyter-incubator/dashboards_server/blob/master/etc/simple_deploy.png)

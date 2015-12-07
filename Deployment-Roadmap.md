## Goals

1. Get to a stable set of PyPI releases that implement the initial countermeasures described in the [Deployed Dashboard Threat Analysis](Deployed Dashboard Threat Analysis) in support of the user stories below on Jupyter Notebook 4.x.
2. Take stock of where the Jupyter Workbench (5.0+) implementation stands and synchronize future plans for dashboards with that work.

## Definitions

First, some lingo:

* Web app frontend - The HTML/CSS/JavaScript that runs in the dashboard user's web browser .
* Web app backend - The web server that returns the dashboard frontend assets.
* Kernel cluster - The web service that provides an API for requesting a kernel gateway.
* Kernel gateway - The web service that provides an API for requesting a kernel and communicating with it.
* Kernel - The compute engine that executes dashboard backend code and publishes responses to listeners.

## User Stories

### Ability to Deploy Dashboards within Jupyter Notebook

Alice installs the `jupyter_dashboards`, `jupyter_contentmanagement`, and `jupyter_dashboards_bundlers` extensions for Jupyter Notebook 4.x. She then creates a new notebook. She includes various interactive widgets based on ipywidgets in the notebook. She gives the notebook a dashboard layout. She clicks *File &rarr; Deploy as &rarr; Local Dashboard in Jupyter*. A new browser tab opens and redirects to a `/files/local_dashboards` URL of her Jupyter server. She sees her notebook as a standalone dashboard application. She can share the URL of the dashboard with anyone that has access to her Jupyter instance. She can see and manage running instances of kernels associated with the dashboard in the *Running* tab on the Jupyter Notebook main page.

### Ability to Download a Dashboard Node App Bundle

Bob installs the `jupyter_dashboards`, `jupyter_contentmanagement`, and `jupyter_dashboards_bundlers`. He then creates a new notebook. He includes various interactive widgets based on ipywidgets in the notebook. He gives the notebook a dashboard layout. He clicks *File &rarr; Download as &rarr; Dashboard Node App (.zip)*. A new browser tab opens and a zip download commences. Bob opens the zip file and sees a README, Dockerfile, Makefile, and other assets needed to build, configure, and deploy a NodeJS dashboard backend. Bob uses any nconf supported mechanism to configure the app options such as:

* HTTPS or HTTP
* Require login to dashboard backend
	* If so, single, shared username/password credentials to require
* URL of the kernel cluster API and/or kernel gateway API (if not relying on a cluster)
* API key to send with all requests to a kernel provider (e.g., tmpnb)
* API key to send with all requests to a kernel gateway

### Ability to Write a Bundler that Deploys Dashboard Node Apps to Cloud Host Foo.com

TODO: write

## Work for Goal #1

TODO: work in progress, links coming

Roughly sequenced by dependencies, with some activities happening in parallel:

* Implement a new dashboard backend based on NodeJS (`jupyter-incubator/dashboards_nodejs_app`)
	* Use jupyter-js-services, jupyter-js-output-area instead of Thebe
	* Support ipywidget based interactive elements
		* Dependency: ipywidgets 5.0+ (TODO: link)
	* Keep code hidden from the dashboard user in the app backend, not frontend
	* Filter all but widget comm messages from the frontend
	* Support HTTP or HTTPS
	* Support (optionally) shared username/password login form
* Implement a new static web app for deployment within Jupyter
	* Remove thebe in favor of jupyter-js-services
* Make app conversion, bundling, and deployment pluggable separate from dashboard extension
	* Define bundler framework in jupyter-incubator/contentmangagement
	* Implement local deploy option in jupyter-incubator/dashboards_bundlers
	* Implement node app download in jupyter-incubator/dashboards_bundlers
		* Ensure it packages / references declarative widgets properly
* Remove old bundling code from jupyter-incubator/dashboards once all the pluggable versions are released
* Make tmpnb a minimally secured open source reference implementation for the kernel cluster role
	* Add token auth option to tmpnb (https://github.com/jupyter/tmpnb/issues/189)
	* Have tmpnb generate and return unique 

## Work for Goal #2

Largely unknown, but definitely predicated on:

* Agreement with the community on what "dashboards" mean within the grander workbench context.
* Exploration of how to port relevant features from the current implementations to Phosphor plugins.
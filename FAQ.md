**WARNING**: This page is very out of date. Start at the top of this wiki to get a better sense of what's supported today.

# FAQ

### When will be the first release (supporting minimally [secure external dashboard deployment](Deployed Dashboard Threat Analysis))?

We don't really have a timeframe of when all this will land, especially since there are dependencies on other Jupyter projects (e.g., ipywidgets has to adopt jupyter-js-services for us to replace Thebe). But we do have a sense, now, of the work that needs to get done and a rough idea of the dependencies. 

See the [Deployment Roadmap](Deployment Roadmap) page for more detail.

### How to configure the kernel docker image, for instance to add credentials to connect to Spark?

This mainly falls under the infrastructure aspect, so it is out-of-scope for now. For example, to setup Spark credentials, you could deploy a tmpnb instance with a child image of jupyter/all-spark-notebook that runs kernel gateway, uses Docker host networking, and has the Spark credentials in a well known environment variable that notebook / dashboard code can access when it executes on the kernel.


### Will there be a "dashboard manager" that lists running kernels, for instance to kill resource hogs?

No plan yet because this depends heavily on the architecture choice for the kernel cluster. That said, because we plan to keep the somewhat hacky "deploy dashboard locally" option for that uses the Jupyter Notebook tornado server to both host the dashboard web assets and provision kernels, we do plan to at least have the kernels show up under the Running tab in the Notebook UI so a user can shut down stray kernels.


### Do you support HTTP/HTTPS for deployed dashboards?

The NodeJS app that is underway will support HTTPS or HTTP, login or no login. The current PHP we generate also has no built-in login or HTTPS support so you can already use that as-is.


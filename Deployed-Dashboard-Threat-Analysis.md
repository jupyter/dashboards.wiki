This document analyzes the threats against dashboards deployed using the 0.1.0.dev version of the `jupyter_dashboards` extension from https://github.com/jupyter-incubator/dashboards. This early version of the project is built atop components designed to allow anonymous, public access to interactive dashboards. As such, numerous threats and vulnerabilities are to be expected. The goal is to document these in order to properly design and implementation the first security mechanisms for private dashboards.

## System overview

### Application Version

0.1.x.x

### Application Description

A deployed Jupyter dashboard is the result of converting a Jupyter Notebook into a form that can be accessed as a standalone interactive web application. Every deployed dashboard consists of at least the following components: 

* web app frontend
* web app backend
* kernel cluster
* kernel gateway
* kernel

In addition to these components, a deployed dashboard may touch arbitrary APIs, data, libraries, etc. This is a consequence of the flexibility of the notebooks from which they originate, and probably the biggest challenge for securing deployed dashboards.

### Additional Info

None.

## Implementation Overview

### Major Components

* Web app frontend - The HTML/CSS/JavaScript that runs in the dashboard user's web browser and contains the coode from the original notebook in &lt;pre&gt; elements.
* Web app backend - The web server that returns the dashboard HTML containing the notebook code along with configuration information about the kernel cluster and/or kernel gateway. 
* Kernel cluster - The web service that provides an API for requesting a kernel gateway.
* Kernel gateway - The web service that provides an API for requesting a kernel and communicating with it.
* Kernel - The compute engine that executes dashboard backend code and publishes responses to listeners.

### Dependent Components

* Web app frontend - Thebe, Gridstack, jQuery, lodash
* Web app backend - Web server capable of executing PHP and/or serving static web assets
* Kernel cluster - tmpnb or another component implementing its API
* Kernel gateway - jupyter/notebook or jupyter-incubator/kernel_gateway
* Kernel - Python, Scala, Julia, or any other Jupyter language kernel

## System Assumptions / External Dependencies

* The web app backend runs on a web server capable of serving the content over SSL. The web server runs on a secure cloud host.
* The kernel cluster manager runs on one or more secure cloud hosts. Its API is accessible over SSL as are the APIs of the kernel gateways it spawns.
* The kernel executes in an environment having all of the necessary libraries for a particular dashboard.

## Security Objectives

* Only authorized users should be allowed to load and interact with the dashboard UX.
* Authorized users should be able to use any interactive widgets the dashboard exposes.
* Only code from the original notebook should be allowed to execute on the kernel. The dashboard user cannot send arbitrary additional code to the kernel.
* Only authorized dashboard applications should be allowed to request and communicate with kernels on a given cluster.
* Only users who have access to the original notebook and the source of the deployed dashboard backend can see the notebook / dashboard code.

## Data Flow

![](./images/countermeasures.png)

1. An anonymous user visits the URL of a deployed dashboard.
2. The dashboard backend responds with the dashboard frontend HTML containing configuration, code, and pointers to CSS/JS.
3. The user's browser loades the frontend CSS/JS.
4. The JS sends a HTTP POST to the configured kernel cluster API.
5. The kernel cluster launches a kernel gateway and responds with a URL refering to it.
6. The JS sends a HTTP POST to the kernel gateway API.
7. The kernel gateway launches a kernel and responds with metadata about it.
8. The JS establishes a Websocket connection to kernel gateway resource respresenting the communication channel with the launched kernel.

## Entry Points

* Web server hosting the dashboard backend
* REST API of the kernel cluster
* REST API of the kernel gateway
* Websocket connection between the dashboard frontend and the kernel gateway
* ZeroMQ connections between the kernel gateway and kernel
* SSH daemons and other administrator access points on the dashboard backend and kernel cluster

## Assets

* The dashboard UX
* Credentials for requesting a kernel gateway from a kernel cluster
* Credentials for requesting a kernel from a kernel gateway
* Access to a running kernel
* Any algorithms expressed in or used by the notebook code
* Any data accessed by the notebook code
* Any secrets used by the notebook code

## Threats

* A user gains unauthorized access to the dashboard frontend by visiting its URL
* A user requests a kernel gateway from the kernel cluster for arbitrary use
* A user requests a kernel from a kernel gateway for arbitrary use
* A user sends malicious code to the kernel to delete data, to steal data, to hijack other kernels, to use up cluster resources, etc.
* A user discovers and connects to a running kernel to views and/or changes messages going to/from it
* A user requests kernel gateways and/or kernels until cluster resources are exhausted

## Current Vulnerabilities

* Any user can load the dashboard frontend
* Any user can request a kernel gateway
* Any user can request a kernel
* Any user can send commands to any kernel
* Any user can retrieve code and secrets from the dashboard HTML
* Any user can send arbitrary code to a kernel
* Any user can query the kernel cluster for running kernel gateway URLs
* Any user can query a kernel gateway for running kernel IDs
* Any user can request an unlimited number of kernel gateways or kernels

## Desired Trust levels

* Anonymous user
* Authenticated dashboard user
* Developer with kernel cluster / kernel gateway API keys
* Administrator of the dashboard web host
* Administrator of the kernel cluster

## Initial Planned Countermeasures

![](./images/countermeasures.png)

* The dashboard backend requires user authentication before it responds to any other browser request. The dashboard backend uses a session cookie to track authentication.
* The dashboard frontend does not contain the code from the notebook. Rather, the dashboard backend holds the code and acts as a proxy between the frontend and a kernel.
* The dashboard backend requests a kernel gateway from a kernel cluster using an API key configured by the developer at deployment time.
* The dashboard backend requests a kernel from a kernel gateway using an API key configured by the developer at deployment time.
* Each kernel gateway and kernel has a unique URL that is not easily guessed by other cluster / gateway users.
* Neither the kernel cluster nor a kernel gateway exposes a list of all running gateway or kernel instances to any user.
* The dashboard backend only allows widget comm messages on the shell channel from the frontend to the kernel (e.g., from widgets to their backend counterparts).
* All services have the ability to run with HTTPS enabled to account for situations when they are not on a secure network or not running behind a proxy with SSL termination.

## Remaining Vulnerabilities

* Unauthorized users can guess weak dashboard credentials, API keys, administrator credentials, etc.
* Developers with API keys can spawn and use kernels for any purpose, even beyond the original notebook code.
* Notebook code may grant unintentional permissions to dashboard users (e.g., write access to data stores).
* Kernel-side processing of widget comm channel messages may have unknown vulnerabilities.
* Kernels running within a shared cluster may execute code that discovers other kernels and snoops on their ZeroMQ traffic.
* Administrator access is virtually unlimited.

## References

* https://github.com/shohel02/OpenStack_Threat_Modelling/blob/master/Keystone/Keystone_ThreatAnalysis_HighLevel.md
* https://www.owasp.org/index.php/Application_Threat_Modeling
* http://www.slideshare.net/starbuck3000/threat-modeling-web-application-a-case-study
* https://raw.githubusercontent.com/jupyter-incubator/kernel_gateway/master/etc/tmpnb_kernel_gateway.png
* https://wiki.openstack.org/w/images/0/0d/Threat_analysis_Example.pdf

This document models the threats against dashboards deployed *using the 0.1.0.dev version of the Jupyter incubator dashboard extensions*. Almost no mind has been paid to the security of deployed dashboards so far, and so this analysis is meant to inform the design and implementation of the first security mechanisms.

## System overview

### Application version

0.1.0.dev

### Application description

A deployed Jupyter dashboard is the result of converting a Jupyter Notebook into a form that can be accessed as a standlone interactive web application. Every deployed dashboard consists of at least the following components: 

* web app frontend 
* web app backend
* kernel provider
* kernel gateway
* kernel

In addition to these components, a deployed dashboard may touch arbitrary APIs, data, libraries, etc. This is a consequence of the flexibility of the notebooks from which they originate, and probably the biggest challenge for securing deployed dashboards.

### Additional info

None.

## Implementation Overview

### Major Components

* Web app frontend - The HTML/CSS/JavaScript that runs in the dashboard user's web browser.
* Web app backend - The logic that serves up the frontend web assets.
* Kernel cluster - The web service that provides an API for requesting a kernel gateway.
* Kernel gateway - The web service that provides an API for requesting a kernel and communicating with it.
* Kernel - The compute engine that executes dashboard backend code and publishes responses to listeners.

### Dependent components

* Web app frontend - Thebe, Gridstack, jQuery, lodash
* Web app backend - PHP web server container
* Kernel cluster - tmpnb
* Kernel gateway - Jupyter Notebook
* Kernel - Python, Scala, Julia, or any other Jupyter language kernel

### Description

    A short description about implementation e.g., language, constraints

## System assumptions (external dependencies)

* The web app backend runs on a web server capable of serving the content over SSL. The web server runs on a secure cloud host.
* The kernel cluster manager runs on one or more secure cloud hosts. Its API is accessible over SSL as are the APIs of the kernel gateways it spawns.
* The kernel executes in an environment having all of the necessary libraries for a particular dashboard.

## Security objectives

* Only authorized users should be allowed to load and interact with the dashboard UX.
* Authorized users should be able to use any interactive widgets the dashboard exposes.
* Only code from the original notebook should be allowed to execute on the kernel. The dashboard user cannot send arbitrary additional code to the kernel.
* Only authorized dashboard applications should be allowed to request and communicate with kernels.
* Only users who have access to the original notebook and the source of the deployed dashboard backend can see the notebook / dashboard code.

## Data flow

## Entry points

### Name - Description
    Data entry and exit points of the target system.

##Assets
    Assets list of the target system

## Trust Levels

* Anonymous user
* Authenticated dashboard user
* Developer with kernel provider API key
* Administrator of the dashboard host
* Administrator of the kernel provider

## Threats

    Description, agent, consequence, probability, damage

## Vulnerabilities

    Threats that have no countermeasures

## Planned Countermeasures

## References

* https://github.com/shohel02/OpenStack_Threat_Modelling/blob/master/Keystone/Keystone_ThreatAnalysis_HighLevel.md
* https://www.owasp.org/index.php/Application_Threat_Modeling
* http://www.slideshare.net/starbuck3000/threat-modeling-web-application-a-case-study
* https://raw.githubusercontent.com/jupyter-incubator/kernel_gateway/master/etc/tmpnb_kernel_gateway.png
* https://wiki.openstack.org/w/images/0/0d/Threat_analysis_Example.pdf

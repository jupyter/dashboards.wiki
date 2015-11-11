This document models the threats against dashboards deployed using the 0.1.0.dev version of the Jupyter incubator dashboard extensions. Almost no mind has been paid to the security of deployed dashboards so far, and so this analysis is meant to inform the design and implementation of the first security mechanisms.

## System overview

### Application version

0.1.0.dev

### Application description
    A short description of target application/component

### Additional info
    Any additional info

## Implementation Overview

### Major Components
    Internal major components of the target system

### Dependent components
    Dependent components of the target system

### Description
    A short description about implementation e.g., language, constraints

## System assumptions (external dependencies)
    Any explicit or implicit assumptions

##Security objective
    Security objectives of the target system

## Data flow

##Entry points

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
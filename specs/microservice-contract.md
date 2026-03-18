# Microservice contract

This file specifies requirements for compliance with a microservice
contract much must be obeyed by any software developed.

## Status endpoints

The service MUST expose the following HTTP endpoints. Access to those endpoints MUST NOT be restricted inside the internal network. Those well-known endpoints are not exposed to the outside world.

### /status/info (REQUIRED)

This endpoint exposes basic information about a running instance of an application. It MUST return data in application/json format and set the appropriate Content-Type header.

The following fields are REQUIRED:
- scId - service scId (env SC_ID)
- name - service artifactId (env SERVICE_NAME)
- version - deployed service version (env SERVICE_VERSION)

We acknowledge additional OPTIONAL fields:
- environment - dev/test/prod (env ENVIRONMENT)
- variant - variant of the service (env VARIANT_NAME)
- isCanary - true if this is a canary instance (env IS_CANARY)
- scmCommit - full SHA of the commit from which the artifact has been built
- scmBranch - git branch from which the artifact has been built
- scmRepository - address to git repository with service source code
- runtimeJvm - information about the JVM used to run the application
- version - version string, for example 17.0.5
- vendor - vendor name, for example Eclipse Adoptium

### Liveness probe (REQUIRED)

The liveness state of an application tells whether the internal state is valid. If liveness is broken, the application is in a failed state and cannot recover.

Kubernetes will restart instances that failed the liveness check.

The endpoint MUST return:
- 200 when the internal state is valid
- 503 otherwise

The RECOMMENDED path of this endpoint is /status/health/liveness.

### Readiness probe (RECOMMENDED)

The readiness state tells whether the application is ready to accept client requests. A typical example is loading a cache on startup - the application should not handle any requests until the cache is loaded.

Service Mesh Proxy and load balancers MUST not route traffic to instances that failed the readiness check. This probe is also used to control the progress of rolling updates.

The endpoint MUST return:
- 200 when the instance is ready to handle requests
- 503 otherwise

The RECOMMENDED path of this endpoint is /status/health/readinessand it SHOULD be different from the path of livenessProbe.

## Metrics

Application metrics MUST be exposed under the endpoint specified in tycho. The RECOMMENDED path of this endpoint is /status/prometheus.

The response of this endpoint MUST match the Prometheus Notation, and the metric names SHOULD follow the naming guidelines.

Output from a single instance MUST NOT be larger than 8MB and MUST NOT exceed 32k lines. The endpoint response time MUST NOT exceed 5 seconds.

Additional dimensions MUST be provided in labels (using tags) rather than in metric names.

## Logging

All logs MUST be printed to the standard output (stdout) and match the Logstash JSON format.

REQUIRED fields:
- @timestamp- current date time formatted in ISO format: yyyy-MM-dd'T'HH:mm:ss.SSS'Z'
- message - logged message
- level - case-insensitive logging level (TRACE, DEBUG, INFO, WARN, ERROR)

## API Documentation

If a service provides HTTP endpoints, it MUST serve documentation for those endpoints in the form of an OpenAPI Description (OAD) file.
- It MUST be served under /status/openapi path
- The response of this endpoint MUST be compliant with OpenAPI Specification v3.1.0 or newer
- The RECOMMENDED format is JSON. The endpoint MAY handle “accept” header and return the document in the requested format (JSON or YAML)

## Technical Documentation Standards

- The component must have a valid README.md in the main Git repository
- The README.md must follow the official template specific to the type of the component (e.g. service, library..)
- The README.md must contain at least "Purpose" section filled with the actual content.
- The README.md may optionally contain additional H2 sections allowed by the template.
- Dummy placeholder content in any of the sections is disallowed.
- Sections other than "Purpose" and "Features" may contain additional H3-H6 custom subsections.


## README.md template

---

component-name
==============

Purpose
-------

Please always fill in, 2-3 sentences.

Features
--------

Please expand or remove this section:

* **Feature 1**: description, purpose, motivation
* **Feature 2**: description, purpose, motivation

Setup and run instructions
--------------------------

Describe any extra, non-standard build/run steps or remove this section.

Contribution
------------

Please describe your custom contribution policy or remove this section.

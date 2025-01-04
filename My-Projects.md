# Summary

* This repository contains code artefacts that I have created as part of personal learning based projects
* The goal is to use this as a experimental test bed to try out new features, design and integration patterns and to create innovative proof of concept (boilerplate framework code) to gain better understanding of how features can be used in real world problems

# Project List

`## PythonTrials`

* Pyhton functions that talk to external public API and parse and filter data
* Python functions that talk to APIs hosted on the cloud
* Test Client that can be used for unit testing before deploying to cloud
* GCP Could Run deployment settings for functions

`## demo - Sample OAuth2 integrated CRUD UI embedded into Spring-Boot to demonstrate JPA, Caching and Event Publishing/Subscribing using Websocket`

### Technologies used:

* Java
* Spring Boot Core, MVC
* Spring Data JPA
* OAuth2 with GITHUB
* Thymeleaf with Bootstrap CSS
* Websocket JS
* Spring Event
* EhCache

`## reportgen - Data Collection from SEC EDGAR API, Alpha Vantage API, Computation and Sample Report UI View`

* A Java, Spring Boot Application has been deployed to GCP Cloud using the GCP Cloud App Engine
and is available for TEST purpose
* Python functions are deployed to GCP Cloud using GCP Cloud Run feature and they are integrated
to accept calls from the Spring Boot Application
* MongoDB database cluster has been created on Atlas wired to GCP Cloud will serve as the JSON
based database that will accumulate extracted and computed data
* A simple embedded Thymeleaf front end has been provided within the Spring Boot application to
have a dashboard view of the backend system

### This sample implementation flow currently has the following:

* Triggering Report Generation
* Data Extraction from SEC EDGAR API and Alpha Vantage API data sources for custom filters
* Storing filtered data in Mongo DB for computation
* Sample basic computation done on few data and chart visualization of summary using JFreeChart
* Customization of filters possible to support extensions in data collection without code change
* Ability to view audit trail of activities that have happened per report

### Technologies used:

* Java
* Spring Boot Core, MVC
* Spring Data JPA
* Integration to MongoDB on Atlas (GCP)
* Thymeleaf with Bootstrap CSS
* Integration to Python Cloud Run Functions (GCP)
* JFreeChart
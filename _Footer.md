## Github
Each team member works on a separate branch during the implementation of individual microservices. We should merge each branch into the master branch during the weekly team meetings and test that the functionality works as intended.

## Application Architecture
Microservice with REST API in JSON format. 

## Cloud platform
AWS, deployed on a Linux computer as an EC2 instance of type t3.micro.

## CI/CD tool and containerization 
Each service is wrapped in a docker image and deployed with the Github Actions pipeline.

## Authentication and Authorization method
JSON Web Token

## Frontend

### Summary
The frontend application utilizes Vite and Vue.js to enable the user to interact with the web application. The frontend application utilizes a model-view-presenter (MVP) architectural pattern. 

### Naming convention
The naming convention used for all JavaScript code is Camel case: https://developer.mozilla.org/en-US/docs/Glossary/Camel_case

### Documentation
The documentation for the JavaScript consists of JSDoc comments that explain each public function and definition of variables.

### Supported browsers
**Chrome**, Version 133.0.6943.55 <br> 
**Safari**, Version 17.6 <br> 
**Edge**, Version 133.0.3065.69 <br> 
**Firefox**, Version 129.0.1 <br> 

### Procedure for testing browser support
Each browser should be tested when merging a branch into the main branch, as well as when deploying the web application.


### Proposed solution for restoring missing data in the database

When a user with missing data tries to log in with their username and password, they will be redirected to a page with a “registration form”, enabling them to enter the missing data. If a user has a registered email-address in the database, they can reset their username and password through email, by first pressing a “reset user credentials/forgotten password” button on the login-page. This will allow them to access a page where they can submit their new user credentials.

### Project Technologies and Conventions

Backend Language: Java v.17

Frontend Language: Javascript

Build Tool: Maven

Java management framework: Spring Boot

Javascript management Framework: Vue.js 3

JS Package Management: Node.js

JS Build Tool: Vite

Database: PostgreSQL

Project Architecture: Microservices REST API

Backend Architecture: Layered architecture (SoC)

Frontend Architecture: Model-View-Presenter

Branch naming convention: Functionality based

Backend layer naming convention: Lower case

Backend class naming convention: Start with uppercase + camelcase

Backend comment convention: Java doc for all public methods

Frontend comment convention: Doc comments for exported functions 

Logging convention: uses Slf4j for logging in controller

***

## API-Gateway Service: [port 8081]

### Spring depencencies:
 
- Spring Cloud Starter Gateway
- Spring Cloud Depenecies
- Spring Boot Starter Parent

***

## Advertisement Service: [port 8082]

### Spring depencencies:
 
- Spring Boot Starter Parent
- Spring Boot Starter
- Spring Boot Starter Test
- Spring Boot Starter Web
- Spring Boot Starter Data JPA

***

## Identification Service: [port 8083]

### Spring depencencies:
 
- Spring Boot Starter Parent
- Spring Boot Starter Security
- Spring Boot Starter Test
- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- Spring Boot Starter Validation
- Spring Security Test

***

## Candidate Application Service: [port 8084]

### Spring depencencies:
 
- Spring Boot Starter Parent
- Spring Boot Starter 
- Spring Boot Starter Test

***

## Frontend Service: [port 5173]

### Developer depencencies:
 
- vue
- vuex
- axios
- bootstrap
- jquery
- popper.js
- vee-validate
- vue-router
- yup
- babel


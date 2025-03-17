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

## Frontend service [port 5173]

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

## Proposed solution for restoring missing data in the database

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

### Summary
The main purpose is rerouting all traffic to relevant backend service by its endpoint specification. Incoming traffic from the frontend is sent back in its filter chain. Is a spring boot application using Maven. For local development, the service is processed on port 8081. Uses basic spring cloud dependencies for CORS configuration. Is wrapped in a docker image where specifications of the container are in its docker file. 

### Naming conventions
Layers naming conventions start with lowercase and underscore for multiple word names. Classes start with uppercase and use camel case convention. Variable names start with lower case and use camel case.

### Documentation
Includes Java doc comments for all public definitions.

### Spring depencencies:
 
- Spring Cloud Starter Gateway
- Spring Cloud Depenecies
- Spring Boot Starter Parent

***

## Advertisement Service: [port 8082]

### Summary
The Advertisement Application service is responsible for the administration of applications. It is a Spring Boot application built with Maven and runs on port 8082. The service is wrapped in a Docker image, and the container specifications are defined in the Dockerfile.

### Layer specification
The advertisement service consists of the following layers: controller, DAO, DTO, exception, model, repository, security, and service. The controller handles HTTP requests, while the DAO abstracts and encapsulates all interactions with the database. The DTO facilitates data transfer between different layers. The exception layer handles errors, and the model represents the entities in the database. The repository abstracts database interactions, and the security layer manages authentication and authorization based on JWT tokens. Finally, the service layer handles the business logic.

### Naming convention

The project follows a consistent naming convention. Layer names start with lowercase and use underscores for multiple-word names. Class names start with uppercase and follow the camelCase convention. Method names start with lowercase and follow the camelCase convention. Variable names also start with lowercase and use camelCase. 

### Documentation

Includes JavaDoc comments for all public definitions to enhance code documentation and readability.

### Spring depencencies:
 
- Spring Boot Starter Parent
- Spring Boot Starter
- Spring Boot Starter Test
- Spring Boot Starter Web
- Spring Boot Starter Data JPA

***

## Identification Service: [port 8083]

### Summary
Main purpose for the service is to handle JWT implementation. Is a spring boot application using Maven. Uses layered architecture in Spring boot application and built with Maven. For local development, the service is processed on port 8083. Uses jwtSecret as key for decryption of passwords, specified in application.properties. Uses HMAC-SHA256 algorithm for encryption. Is wrapped in a docker image where specifications of the container are in its docker file. Beans are created according to the Singleton Pattern.

### Layer specification
Consists of layers controller, exception, model, payload, repository and security. The security layer consists of sub layers jwt and services, handling business logic for creating, handling and validating tokens.  The controller handles http requests. The payload classes define request and response bodies for incoming and outcoming traffic. The model consists of classes to define entities in the database. Exception is for exception handling.

### Naming convention
Layers naming conventions start with lowercase and underscore for multiple word names. Classes start with uppercase and use camel case convention. Variable names start with lower case and use camel case.

### Documentation
Includes Java doc comments for all public definitions.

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

### Summary
The Candidate Application Service manages job applications, allowing candidates to apply for positions. It is a Spring Boot application built with Maven and runs on port 8084 during local development. The service receives requests through the API Gateway and processes them using a REST controller, service layer, and a PostgreSQL database. It is packaged as a Docker image, with container settings specified in its Dockerfile.


### Layer specification
The Controller Layer handles API requests, such as submitting new applications through the POST /applications/apply endpoint. It communicates with the Service Layer, which processes application data, validates inputs to the user. The DAO (Data Access Object) Layer is responsible for interacting with the database, storing and managing candidate-related data. The DTO (Data Transfer Object) Layer ensures structured data exchange between the frontend and backend, preventing direct database exposure.

### Naming convention
In this service, we follow clear and consistent naming rules to keep the code easy to read and maintain. We use lowercase names with dots for packages (e.g., com.candidate.controller), capitalized words (PascalCase) for class names (e.g., CandidateApplicationService), and camelCase for method and variable names (e.g., applyForPosition). Database tables and columns use underscores (snake_case) (e.g., candidate_application). 

### Documentation
Includes Java doc comments for all public definitions. 

### Spring depencencies:
 
- Spring Boot Starter Parent
- Spring Boot Starter 
- Spring Boot Starter Test

***



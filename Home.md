Welcome to the AdvancedProject wiki!
our project is:
# Job Board Platform API Documentation

This documentation provides an overview of the Job Board Platform API, its architecture, and how to use it. 
The API serves as the backend for a job board platform and offers various features for employers and job seekers.
--> It is built using the Nodejs framework and utilizes external APIs for additional functionality.

## Table of Contents

1. [Introduction](#introduction)
2. [Architecture](#architecture)
3. [API Endpoints](#api-endpoints)
   - [Job Listings](#job-listings)
   - [Job Search Functionality](#job-search-functionality)
   - [Application Submission](#application-submission)
4. [External API Integration](#external-api-integration)
5. [Testing](#testing)

## Introduction <a name="introduction"></a>

The Job Board Platform API serves as the backend for a job board platform. It offers a collection of RESTful endpoints that enable job seekers to submit applications, job seekers to search for jobs, and employers to post job listings. To increase its functionality, the API also integrates with other external APIs.

## Architecture <a name="architecture"></a>

The API is built using Node.js, a popular JavaScript runtime environment for building scalable and efficient web applications. Node.js offers event-driven, non-blocking I/O model, making it well-suited for handling concurrent requests.

The API follows a layered architecture, consisting of the following components:

1. **Routes**: Handles incoming HTTP requests, processes the data, and interacts with the appropriate controller.
2. **Controllers**: Implements the business logic and performs the necessary operations, such as CRUD operations on the database and integration with external APIs.
3. **Services**: Provides the core business logic and acts as an intermediary between the controllers and the data access layer.
4. **Data Access Layer**: Responsible for interacting with the database, storing and retrieving data.
5. **External API Integration**: Manages the platform's integration with external APIs to improve platform functionality.
6. **Database**: Stores the job listings, job applications, and other relevant data. MySQL is used as the underlying database system.

## API Endpoints <a name="api-endpoints"></a>

The API provides the following endpoints to interact with the job board platform.

### Sign up and Log in <a name="Sign up and Log in"></a>
- **POST /sign/employer**: Sign-up employer.
- **POST /login/employer**: Login employer.
- **POST /sign/seeker**: Sign-up seeker.
- **POST /login/seeker**: Login seeker.

### Job Listings <a name="job-listings"></a>

- **GET /joblistings**: Retrieves a list of all job listings.
- **GET /job-listings/{id}**: Retrieves a specific job listing by its ID.
- **POST /job-listings**: Creates a new job listing.
- **PUT /job-listings/{id}**: Updates an existing job listing.
- **DELETE /job-listings/{id}**: Deletes a job listing.

### Job Search Functionality <a name="job-search-functionality"></a>

- **GET /jobs/{:title}/{:location}**: Searches for job listings based on specified filters, such as job title, location.

### Application Submission <a name="application-submission"></a>

- **POST /applications**: Submits a job application with details.
- **GET /applications**: Retrieves a list of job applications.
- **GET /applications/{id}**: Retrieves a specific job application by its ID.
- **PUT /applications/{id}**: Updates the status or other details of a job application.
- **DELETE /applications/{id}**: Deletes a job application.

## External API Integration <a name="external-api-integration"></a>

The API integrates with external APIs to provide additional features and enhance the functionality of the job board platform. we used the OpenWeatherMap API. It is used to retrieve weather information for job listings based on their location. By integrating with the OpenWeatherMap API, job seekers can get real-time weather details for a specific job location.


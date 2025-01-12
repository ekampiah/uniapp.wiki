# Welcome to the UniApp wiki!

The first version of the app will be a simple intake form for prospective university applicant enquiries. 

## Functional requirements 
The main part of the application is the enquiry form.
* The enquiry form will collect information about name, phone, email and desired program.

There will also be an Admin portal which allows authorized users to:
* View form submissions
* Change status of submission from New to Contacted. Other status types can be added later
* Add/remove possible programs

## Non-functional requirements
* The system should be able to handle 50 writes a day and up to 10 writes per second (wps)
* Each page in the system should load in order of milliseconds
* Form should take less than a minute to complete submission

## Tech stack
The application will be built using
* React frontend
* ASP.NET middleware
* SQL database with EntityFramework

The following Azure resources will be deployed to support the application:
* App service to host the website
* SQL database
* Key vault for sensitive data such as connection strings
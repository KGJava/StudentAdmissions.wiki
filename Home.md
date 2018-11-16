1. Download this as zip file and unzip into a directory.
2. From command prompt go the extracted directory.
3. Run the following command to start the application.
> mvn spring-boot:run 

The application gets started on localhost:8080.

Current services:
> http://localhost:8080/applications/{applicationStatus}> 
Examples:  
* http://localhost:8080/applications/new
* http://localhost:8080/applications/rejected
* http://localhost:8080/applications/approved

Post:
http://localhost:8080/applications
> Json: 
  {
    "studentFirstName": "gfdgg",
    "studentLastName": "fdgfdg",
    "stduentDateOfBirth": null,
    "degree": "MSIT",
    "semester": "Spring 2019",
    "status": "new"
  }



 


## Timelines

This table is the tasks for the Sprint 2 that are needed to be done

| Task| Amount of time|
| ------------- | ------------- |
| Implement bcrypt for password hashing  | This is a crucial security feature and might take a few days to implement this task properly. (October 1st to October 4) |
| Designing the login page  | It will take one day (October 1) |
| Frontend features of the login page and register page  | Designing and implementing frontend features should take about a week(October 1st to october 8th) |
| Account schema for backend   | The foundational task of setting up the backend schema should be finished in a few days (October 1st to October 4th) |
| Setup PrismaDB and MongoDB  | Setting up the database can vary in complexity but should be achievable within a week (October 1st to October 8th) |
| ------------- | ------------- |
## Objectives
We are expected to have the login and register model ready, and It should be connected to the backend database (MongoDB). We are also expected to have some Front-end features done. By next week before October, we are expected to have the login and register functionality working. By October 10th, we are expected to have some Main page front-end features done, like listing creation. The rest of the time we are not sure yet, we need to see how the project goes
## Dependencies
## Search for Properties  
A search page is created where users can enter criteria detailing their desired property. This information is sent through a form to the server endpoint where the database is queried based on location, price range, property type, size and status, and amenities. This filtered selection is then returned to the frontend where, through the use of React components, listing cards are displayed and customized through Tailwind CSS.  
> ❕**NOTE**  
> The backend database must be completed prior to implementing a search feature for properties.  
## Requests for visits to properties
A viewing page is created where users can make property viewing requests. Relevant information for the viewing/visit such as date and time is collected through a form and sent to the server endpoint. Booking information is stored in the user account schema, whenever the user requests a new booking. This booking information is used to determine booking conflicts and for cancellation requests. A notification is sent to the viewing page to confirm successful or unsuccessful booking.  
> ❕**NOTE**  
> The backend database must be completed prior to implementing requests visits for properties.  
## CRUD operations on properties
## CRUD operations on brokers 

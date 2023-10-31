## Timelines

This table is the tasks for the Sprint 2 that are needed to be done

| Task| Amount of time|
| ------------- | ------------- |
| Implement bcrypt for password hashing  | This is a crucial security feature and might take a few days to implement this task properly. (October 1st to October 4) |
| Designing the login page  | It will take one day (October 1) |
| Frontend features of the login page and register page  | Designing and implementing frontend features should take about a week(October 1st to october 8th) |
| Account schema for backend   | The foundational task of setting up the backend schema should be finished in a few days (October 1st to October 4th) |
| Setup PrismaDB and MongoDB  | Setting up the database can vary in complexity but should be achievable within a week (October 1st to October 8th) |
| Use React filters for search categories | This can be a moderately difficult task that takes two weeks to complete (October 4th to October 11th) |
| Frontend features modification using Tailwind CSS | Although it should be a continuous process, the frontend can initially be changed in a week  (October 4th to October 11th) |
| Setup backend schema | Can be done in a week (October 4th to October 11th) |
| Create React components for listing cards | Developing these components might take about a week  (October 6th to October 13th) |
| Frontend features modification using Tailwind CSS | Ongoing frontend work, but initial implementation can be completed in a week (October 11th to October 18th)|
| Create like or dislike functionalities | This might take a week (October 11th to October 18th)  |
| Create favorite page and endpoint for users | Developing these features can take approximately 2 weeks (October 11th to October 25th) |
| Frontend features for the favorite page using Tailwind CSS | Ongoing front-end work, with a week for initial deployment (October 18th to October 25th) |

## Objectives
We are expected to have the login and register model ready, and It should be connected to the backend database (MongoDB). We are also expected to have some Front-end features done. By next week before October, we are expected to have the login and register functionality working. By October 10th, we are expected to have some Main page front-end features done, like listing creation. The rest of the time we are not sure yet, we need to see how the project goes.

## Dependencies
Due to the sequential nature of development, there are interdependencies between the jobs within the project. Task 1 establishes the foundation for user interaction and data storage by addressing user registration and authentication. Because it relies on user profiles and preferences, it's a requirement for many upcoming activities, such as Task 2 (Property Search and Filtering) and Task 4 (Save Favourites). In order to retrieve property data from the backend for Task 3 (Property Listings Display), Task 1 is necessary. User profiles from Task 1 and prospective input from Task 2 are dependencies for Task 4. It is essential to handle tasks effectively and carry out multiple tasks at once to maximize project schedules and guarantee smooth progress.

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

> ## Sprint Planning for Sprint 3

## User Stories
1. As a homebuyer, I want to be able to search for brokers present on the platform.
2. As a homebuyer, I want to be able to submit an offer to buy a property listed on the website.
3. As a broker, I want to be able to manage offers so that I can view, accept or reject an offer.
4. As a property owner, I want to be able to view any offers.

## Task Breakdown
>  As a homebuyer, I want to be able to search for brokers present on the platform.
 Broker Search Functionality: (3)

* Implement a search bar for brokers.
* Backend setup for broker search.
* Frontend features modification using Tailwind CSS.

> As a homebuyer, I want to be able to submit an offer to buy a property listed on the website.
Offer Submission: (4)
 * Create an offer submission form.
*  Backend setup for offer submission.
*  Frontend features modification using Tailwind CSS.
*  Implement validation for offer submission.

> As a broker, I want to be able to manage offers so that I can view, accept or reject an offer.
Offer Management: (5)
 * Create a dashboard for managing offers.
*  Backend setup for offer management.
*  Frontend features modification using Tailwind CSS.
*  Implement validation for offer management.
*  Implement email notifications for offer status changes.

> As a property owner, I want to be able to view any offers.
Offer Viewing: (3)
*  Create a dashboard for viewing offers.
*  Backend setup for offer viewing.
*  Frontend features modification using Tailwind CSS.

--Tasks assigned in Issues--

## Peer Evaluation
| NAME | GRADE |
| ------------- | ------------- |
| Zhuohong Yang  | 0.5 |
| Alimurat Dinchdonmez  | 0.5 |
| Assane Dieng  | 0.5 |
| Mann Patel   |0.5 |
| Alex Tong  | Dropped the class |

## Detailed Log:
Sprint 2 Contributions:

| NAME | TASK |
| ------------- | ------------- |
| Zhuohong Yang  | FullStack, MongoDB, FrontPage |
| Alimurat Dinchdonmez  | BackEnd, Wikis setting, meeting minutes, front end for login/register pages |
| Assane Dieng  | Read Property implementation: get the data from the backend and display it to the frontend |
| Mann Patel   | Planning for Sprint 3, Back-End and Front-End Update, Delete Operations |
| Alex Tong  | FrontEnd (dropped the class) |


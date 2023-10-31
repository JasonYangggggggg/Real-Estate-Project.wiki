# Sprint 1
## User Stories:
1) Homebuyer: As a homebuyer, I want to efficiently search for properties based on specific criteria, such as location, price range, number of bedrooms, and amenities. Additionally, I want the ability to save my favourite listings for future reference and comparison. To enhance my property search experience, I would like to view property locations on a map, making it easier to assess their proximity to important landmarks and neighbourhoods. Lastly, I need the convenience of requesting property viewings through the system.

2) Property Renter: As a property renter, I need a user-friendly platform that allows me to search for rental properties efficiently. I want to be able to specify my rental criteria, such as location, rental price range, number of bedrooms, and amenities, in order to find suitable rental options. Additionally, I need the ability to save rental listings I'm interested in a list of favourites for easy reference and comparison. To make informed decisions about potential rental properties, I would also like to see the location of each property on a map, helping me understand their proximity to important amenities and areas of interest. Lastly, I need the convenience of contacting property owners or managers through the system to inquire about rental details or schedule property viewings.

3) Broker: As a real estate broker, I require a safe and effective method to make property purchase offers on my customers' behalf and monitor their progress. I want to securely log in, and submit offers that include pricing and property information. Moreover, I need to browse a list of submitted offers with clear statuses and get instant alerts when an offer changes. I'd also like to be able to organize property visits, manage property listings, find properties that meet client preferences, examine and manage homebuyer offers, and manage property visit schedules. My workflow will be streamlined, and clients will be happier.

4) System Administrator: As a System Administrator, I need a comprehensive CRUD (Create, Read, Update, Delete) functionality for managing broker profiles efficiently. Therefore, to ensure accurate data entry, secure the login page, view and change broker data, inactive marking of brokers and deletion of broker profiles all should be included with careful validation. Furthermore, I need to be able to generate administrative reports, maintain data integrity, search, filter, and track changes to broker profiles.


## Plan for Sprint 2:
In [Sprint 2](https://github.com/JasonYangggggggg/FK-X-Green-SOEN341-ProjectF2023/wiki/Sprint-2) Wikis.

## Task Break Down:

We’re going to classify the tasks from a range of 1 to 5 determining the amount of effort that it required. With 5 as tasks that takes more effort and time

Zhuohong Yang & Assane → For Homebuyer and Property Renter (Parent Task):

1. User Registration and Authentication (Parent task for the whole application): (3) 	 
   
	- [ ] Implement bcrypt for hashing.
	- [ ] Frontend features of the login page and register page.
	- [ ] Account schema for the backend.
	- [ ] Setup PrismaDB and MongoDB.

2. Property Search and Filtering (Child task for listing creation/display): (4)
   
	- [ ] Use React filters for search categories.
	- [ ] Frontend features modification using Tailwind CSS.
 
3. Property Listings Display (parent task): (3)
   
	- [ ] Setup backend schema.
	- [ ] Create React components for listing cards.
	- [ ] Frontend features modification using Tailwind CSS.
   
4. Save Favourites (child task for listing creation/display): (2)
   
	- [ ] Need to be previously set up in the account schema for the backend. (check 1-3)
	- [ ] Frontend features modification using Tailwind CSS.
	- [ ] Create like or dislike functionalities.
	- [ ] Create favourite page and endpoint for the user.
	- [ ] Frontend features for the favourite page using Tailwind CSS.
   
5. Property Viewing Requests (child class for listing creation/display): (4)
   
	- [ ] Need to be previously set up in the account schema for the backend. (check 1-3)
	- [ ] Create reservation page and endpoint for user.
	- [ ] Create booking functionality and cancelling functionality.
	- [ ] Frontend features for reservation requests using Tailwind CSS.
   
6. Contact Property Owners/Managers (child class for listing creation/display): (3)
   
	- [ ] Create contact info in the property viewing page.
	- [ ] Frontend feature modification using Tailwind CSS.

Mann Patel & Alimurat Dinchdonmez & Alex Tong  → For Broker:

1. Broker Authentication and Profile Management: (3) (parent task)

	- [ ] This will be similar to part 1 of Homeowner & Property Renter
	 
2. Property Pricing: (4) (child task for property management)

	- [ ] Create pricing information in the property viewing page.
	- [ ] Frontend feature modification using Tailwind CSS.
   
3. Property Management: (3) (parent task)
   
	- [ ] Backend needs to be setup in the beginning.
	- [ ] Display in frontend.
   
4. Client Preferences and Matching: (3) (child task for property management)
   
	- [ ] Use React filters.
	- [ ] Create a matching model which takes preference information to implement React filters.
   
Together → For System Administrator:

1.  Broker Profile CRUD: (2)
   
	- [ ] Backend setup & frontend setup.
    
2. Security and User Access Management: (4)
   
	- [ ] This was set up during login page creation for the broker’s account.
   	- [ ] For security. Bcrypt hashing.

## Detailed Log:
Sprint 1 Contributions:

| NAME | TASK |
| ------------- | ------------- |
| Zhuohong Yang  | Project approach and technology, task breakdown correction |
| Alimurat Dinchdonmez  | User Stories, Wikis setting, meeting minutes |
| Assane Dieng  | Task breakdown, plan for next sprint, meeting minutes |
| Mann Patel   | User Stories |
| Alex Tong  | Comparative analysis, GitHub formatting |

# Sprint 3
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

## Meeting minutes
In the [meeting minutes](https://github.com/JasonYangggggggg/FK-X-Green-SOEN341-ProjectF2023/tree/main/FK-X%20green_Sprint-1) folder.

## Rules and Management  
  Zhuohong Yang & Mann Patel → Code Viewer (Manager & Developer)  
  Alex Tong & Alimurat Dinchdonmez & Assane Dieng (Developer)  
  Rules: When finished with a task, check with the Manager to review the thought process before creating the pull request. Do not try to merge the code without approval.  
  Feature and bug labels will be modified when the project starts.


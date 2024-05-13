# Endpoints for Users:
* **`/users/token/`**  
**POST** - generate a pair of access and refresh tokens.

* **`/users/token/refresh/`**  
**POST** - generate a new pair of access and refresh tokens by using refresh token.

* **`/users/register/`**  
**POST** - create a new User and send verification email.

* **`/users/email-verify/<token>/`**  
**POST** - verification link to activate a user.

* **`/users/password-recovery/`**  
**POST** - send an email to the user to reset the password.

* **`/users/password-reset/<token>/`**  
**POST** - reset the password using a token received via email by using new password and confirm it.
* **`/users/logout/`**  
**POST** - sign out user from the Platform.  

***

# Endpoints for Investors:
* **`/investors/`**  
**GET** - view all Investors add a new Investor.  
  
* **`/investors/<investor_id>`**  
**GET**, **PUT**, **DELETE** - view / modify selected InvestCo data, or delete it.  

* **`/investors/add`**  
**POST** - add a new Investor. 
 
* **`/investors/notifications`**  
**GET** - view notifications (that the startup you are subscribed to has changed the information in the profile)  

***

# Endpoints for Startups:
* **`/startups/`**   
    **GET** only - Display the list of all startups.  
    Perform filter startups based on the following criteria: Startup Name, Industry, Country   
    **Example** -  **`/startups/?startup_name=St&startup_industry=IT&project_status=open&startup_country=UA`**
* **`/startups/<startup_id>/`**   
    **GET** - View the data of the selected startup.   
    **PUT** - Modify the data of the selected startup.   
    **DELETE**: Delete the selected startup.
* **`/startups/add/`**   
    **POST** only - Create a new startup.   
    **Action point**: This endpoint allows users(startup representatives) to create a new startup by sending a POST request with the necessary data. Ensure that only startup representatives have access to the endpoint for adding new startups, and investors cannot perform this action.   
    
* **`/startups/my/`**   
    **GET** - Display the list of startups created by the current user.
* **`/startups/search/`**   
    **GET** - Perform a search for startups by name, industry, or country.   
    **Example** - **`/startups/search/?search=IT`**

***
  
# Endpoints for Projects:
* **`/projects/`**  
**GET** - view Projects. Returns either (i) all Projects (if the User has Investor role in the current session), or (ii) Projects owned by a particular Startup if the User acts for that Startup in the current session.  
**POST** - create a new Project. Available only for User acting for a specific Sartup company in the current session.  
Attaching Project's files is not possible at this endpoint - this is implemented at a separate one (see below).  

* **`/projects/<project_id>/`**  
**GET**, **PUT**, **DELETE** - view, update or delete selected Project.  
**GET** is available for Users with Investor role and for Users who act for a Startup which owns Project in question.  
**PUT** and **DELETE** re available only for Users who act for a Startup which owns that Project.  

* **`/projects/<project_id>/files/`**  
**GET** - view info about all files of selected Project.  
**POST** - attach a file of the Project.  
**DELETE** - delete **all** files of selected Project.  
Available only for Users who act for a Startup which owns that Project. TODO - FOR **GET** METHOD, USERS WHO ACT FOR AN INVESTOR COMPANY SHOULD BE ABLE TO ACCESS  

* **`/projects/<project_id>/file/<projectfile_id>/`**  
**GET** - return url of the Project's file.
**DELETE** - delete selected file of selected Project.  
Available only for Users who act for a Startup which owns that Project. TODO - FOR **GET** METHOD, USERS WHO ACT FOR AN INVESTOR COMPANY SHOULD BE ABLE TO ACCESS  
  
* **`/projects/followed/`**  
**GET** only. If the User acts for an Investor in current session, returns Projects followed by that Investor. If the User acts for a Startup, returns that Startup's Projects followed by Investor(s).  
Available for Users who act for an Investor Company or for the Startup which owns respective Project.  
  
* **`/projects/follow/<project_id>/`**  
**POST** only. Add selected Project to the list of Projects followed by the selected Investor. Investor's share in the Project gets set to 0 (zero).  
Available for Users who act for an Investor company in the current session.  
  
* **`/projects/subscription/<project_id>/<share>/`**  
**POST** only. Assign a share (0 <= share <= 100) of the selected Project's budget for which the Investor wishes to commit.  
Available for Users who act for an Investor company in the current session.  
  
* **`/projects/stop-follow/<project_id>/`**  
**POST** only. Remove selected Project from the selected Investor's shortlist.  
Available for Users who act for an Investor company in the current session.  
  
* **`/projects/logs/<project_id>/`**  
**GET** only. View logs for a Project.  
Available for Users who act for the Startup company which owns relevant Project.  


***
# Endpoints for Subscriptions:
   _User with an investor profile can subscribe to startup profiles_
* **`/subscriptions/add`**  
**GET** - view all Startup profiles.  
**POST** - add a new subscription(choosing from the proposed options).  
  
* **`/subscriptions/my`**  
**GET** - view all subscriptions made by the investor.  

* **`/subscriptions/my/<subscription_id>`**  
**GET** - view selected by id subscription.  
**DELETE** - delete selected subscription. 

***

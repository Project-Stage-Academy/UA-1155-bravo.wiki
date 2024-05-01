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
**GET**, **POST** - view all Investors, add a new Investor.  
  
* **`/investors/<investor_id>`**  
**GET**, **PUT**, **DELETE** - view / modify selected InvestCo data, or delete it.

***

# Endpoints for Startups:
* **`/startups/`**   
    **GET** only - Display the list of all startups.  
    Perform filter startups based on the following criteria: Startup Name, Industry, Country   
    **Example** -  **`/startups/?startup_name=St&startup_industry=IT&project_status=open&startup_country=UA`**
* **`/startups/<int:pk>/`**   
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
**GET** - view Projects.  
**POST** - create a new Project (currently client can select which Startup should the Project be associated with - this will be removed once Dual Role Functionality is introduced, such that a new Project was automatically associated with the Startup which the User represents in current session).  
Attaching Project's files is not possible at this endpoint - this is implemented at a separate one (see below).  

* **`/projects/<project_id>/`**  
**GET**, **PUT**, **DELETE** - view, update or delete selected Project.  

* **`/projects/files-of-project/<project_id>/`**  
**GET** - view info about all files of selected Project (viewing info about all files of all existing Projects serves no purpose and is not implemented).  
**POST** - attach a file of the Project.  
**DELETE** - delete **all** files of selected Project.  

* **`/projects/delete-file/<projectfiles_id>/of-project/<project>/`**  
**DELETE** only. Delete selected file of selected Project.  
  
* **`/projects/shortlisted-projects-of-startup/<startup_id>/`**  
**GET** only. View Projects owned by selected Startup and which are shortlisted by Investor(s).  
  
* **`/projects/shortlisted-projects-of-investor/<investor_id>/`**  
**GET** only. View Projects shortlisted by selected Investor.  
  
* **`/projects/shortlist-project/<project_id>/by-investor/<investor_id>/`**  
**POST** only. Add selected Project to the list of Projects shortlisted by the selected Investor. Investor's share in the shortlisted Project gets set to 0 (zero).  
  
* **`/projects/subscribe-for-project/<project_id>/by-investor/<investor_id>/for-share/<share>/`**  
**POST** only. Assign a share (0 < share <= 100) of the selected Project's budget for which selected Investor wishes to commit.  
  
* **`/projects/delist-project/<project_id>/by-investor/<investor_id>/`**  
**POST** only. Remove selected Project from the selected Investor's shortlist.  

***

# Endpoints for SignOut:
* **Endpoint Documentation: Logout**
**URL Pattern:**
**POST** /api/logout/
**Purpose:**
This endpoint is used to log out a user by blacklisting their refresh token, ensuring that the user cannot access protected resources without re-authenticating.

* **HTTP Method:**
**POST:** Logs out the user by invalidating the refresh token.
* **Request Format:**
**Content-Type:** application/json
* **Body Parameters:**
**refresh_token** (string, required): The refresh token of the user to be logged out.
* **Sample Request Body:**
{
  "refresh_token": "user_refresh_token_here"
}
* **Response Format:**
* **Success Response:**
**Status Code:** 200 OK
* **Content:**
{
  "message": "User successfully logged out."
}
* **Error Responses:**
* **Status Code:** 400 Bad Request
* **Content:** { "error": "Invalid token." }
* **Description:** Indicates that the provided refresh token is invalid.
* **Status Code:** 400 Bad Request
* **Content:** { "error": "Refresh token not provided." }
* **Description:** Indicates that the refresh token was not provided in the request body.
* **Status Code:** 500 Internal Server Error
* **Content:** { "error": "An unexpected error occurred." }
* **Description:** Indicates an unexpected server error occurred. The server logs the error for further investigation.


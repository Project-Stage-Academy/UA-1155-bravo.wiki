# Endpoints for Startups:
* **`/startups/`**  
**GET**, **POST** - view all Startups, add a new Startup.  
Action point - create separate endpoints for viewing Startups and creation of a new one, as with implementation of Dual Role Functionality these two features will have to be accessible by the Investor only / Startup only representatives, respectively (or at least new Startup creation functionality should not be permitted to a user with the Investor role).  
  
* **`/startups/<startup_id>`**  
**GET**, **PUT**, **DELETE** - view / modify selected Startup data, or delete it.

***
  
# Endpoints for Projects:
* **`/projects/`**  
**GET** - View Projects.  
**POST** - create a new Project (currently client can select which Startup should the Project be associated with - this will be removed once Dual Role Functionality is introduced, such that a new Project was automatically associated with the Startup which the User represents in current session).  
Attaching Project's files is not possible at this endpoint - this is introduced at a separate endpoint (see below)).  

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

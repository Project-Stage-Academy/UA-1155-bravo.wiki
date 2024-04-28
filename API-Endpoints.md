# Endpoints for Projects:
* `/projects/`  
**GET** - View Projects.  
**POST** - create a new Project (currently client can select which Startup should the Project be associated with - this will be removed once Dual Role Functionality is introduced, such that a new Project was automatically associated with the Startup which the User represents in current session).  
Attaching Project's files is not possible at this endpoint - this is introduced at a separate endpoint (see below)).  

* `/projects/<project_id>/`  
**GET**, **PUT**, **DELETE** - view, update or delete selected Project.  

* `/projects/files-of-project/<project_id>/`  
**GET** - view info about all files of selected Project (viewing info about all files of all existing Projects serves no purpose and is not implemented).  
**POST** - attach a file of the Project.  
**DELETE** - delete **all** files of selected Project.  

* `/projects/delete-file/<projectfiles_id>/of-project/<project>/`  
**DELETE** only. Delete selected file of selected Project.

***
# API Endpoints


***
## Projects:
* `/projects/` - GET, POST only. View Projects, add new Project. Attaching a file / files is not possible - this is introduced at a separate endpoint (see below) 
* `/projects/<project_id>/` - GET, PUT, DELETE. View, update or delete selected Project.
* `/projects/files-of-project/<project_id>/` - GET, DELETE. View info about all files of selected Project (Viewing info about all files of all existing Projects serves no purpose and is not implemented). Delete all files of selected Project.
* `/projects/delete-file/<projectfiles_id>/of-project/<project>/` - DELETE only. Deletes selected file of selected Project
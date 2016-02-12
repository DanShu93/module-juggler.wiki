All data is send and received in JSON format.

 URI|Method|Description|Response
----|-----|----|----
/mj/api/modules| POST | creates a new module | the created module
/mj/api/modules| GET | returns all modules that match the filters given by the URL parameters | see description 
/mj/api/modules/{id}| PUT| updates a module completely | the module after manipulation
/mj/api/modules/{id}| PATCH| updates only the fields of a module which are present in the request body| the module after manipulation
/mj/api/modules/{id}| DELETE| deletes a module | Status 200 if a module was deleted or Status 400 if the module depends another module 
/mj/api/modules/{module}/can-depend-on/{dependency}| GET| checks if {module} can depend on {dependency}| Status 200 if no circular dependency would be created, Status 400 otherwise
/mj/api/modules/import| POST| imports all modules as default modules from the module-juggler/modules directory | the imported modules
/mj/api/modules/juggle| GET| returns the module IDs given as URL parameter "ids" in an correct order (dependencies needs to be there before a module can be there) | see description
/mj/api/bootstraps| POST| creates a bootstrap file and saves it under module-juggler/bootstraps | the created bootstrap

### Student routes - Routes relating to student management.
##### Required fields are set in bold.
##### When a sub route is denoted with a colon followed by the route, as an example: "/:subroute" it is to be treated as a placeholder.
   - ### Get All Students
	   #### This route does not literally provide all students registered. This route requires a user to be authenticated. If the user is not authenticated it returns "Unauthorized". Authorization is used to see what students a specific user can access. Which users can get what will be specified below:
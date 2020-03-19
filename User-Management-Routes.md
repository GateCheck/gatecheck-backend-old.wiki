
### User routes - Routes relating to user management.
##### Required fields are set in bold.
##### When a sub route is denoted with a colon followed by the route, as an example: "/:subroute" it is to be treated as a placeholder.
   - ### Signup Route
        #### To send a signup request you need to send a request of type POST to the route of "/api/user/signup" with the following parameters:
	 -    **loginUsername** - The username that the user will use when logging in. This can be changed by the user. When first setting this (on signup) the email will also be set as this! It is important that this field will also be a valid email!
	 - **password** - The password of the user.
	 - phone - The user's phone number.
	 - fullName - The user's full name.
	 - idNumber - The user's real life ID.
	 - instructorIDs - The database ID's of the user's instructors, sent as a string array.
	 - parentIDs - The database ID's of the user's parents, sent as a string array.
	 - profilePicture - A link to an image where the user's profile picture is stored.
	 - school - The user's school.
		#### This route returns  JSON with a success parameter of either true or false, a message with the reason of why it failed if it failed. If not the response will be success: true the user's JWT token for authentication and the user's data of how it looks in the MongoDB.
- ### Login Route
	#### To send a login request you need to send a request of type POST to the route of "/api/user/login" with the following parameters:
	- **loginUsername** - The username used to login. On signup this username is an email.
	- **password** - The password of the user.
	#### This route will return JSON with a success parameter of either true or false. If authentication failed, the message will be set to "Unauthorized" otherwise it will be "Logged in". The will also be a token field if successful containing to JWT Token.

- ### Delete User Route
	#### This request type requires either the user sending to be the same ID entered in the :userId subroute or the user to be an admin of level 2 or higher.
	#### This route requires an authenticated user. to send a delete user request you need to send a request of type DELETE to the route of "/api/user/delete/:userId"
	#### This route will return a JSON with the success status of your request. If the user is not authenticated appropriately the message will be set to "Unauthorized". If the userId supplied doesn't match an existing user the message well be set to "Invalid ID". Finally, if the request is successful the message will set to "User {user.loginUsername} has been deleted!" along with a field of deletedUser containing the sanitized of password, user document from the database. The document is afterwords deleted.

- ### Change User Kind Route
	#### Since the user kind is set to Student by default on signup, this route allows an admin of level two and above to change the user kind.
	#### In order to perform this request you need to send a PATCH request to the following route: "/api/user/changekind/:userId" with the following request body JSON data:
	- **toKind** the type to convert to. Please see [user kinds specification]().
	- instructorIDs - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to Student kind.
	- parentIDs - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to Student kind.
	- childrenIDs - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to Parent kind.
	- partnerIDs - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to parent kind.
	- studentIDs - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to Instructor kind.
	- school - since the user kind is being changed you can fill in the necessary fields the user might need. For changing to Student or Instructor kinds.

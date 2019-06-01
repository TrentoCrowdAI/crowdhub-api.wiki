The authentication is implemented using the Google OAuth.

In the db there is a table for the users where the info of the users are stored and its Google ID are even the table primary key.

There is a middleware which sits on top of the authenticated routes which try to authenticate the user by Google.

In particular it takes the `Bearer` token from the header of the request and retrieves info about user by Google. If a user is not present in the db table it will be registered otherwise the user object is passed to the next express router in order to make authorization at the delegates level.
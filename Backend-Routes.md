# API Endpoints
## users
* GET api/users
> * Returns all users.
* GET api/users/:userId
> * Returns a user based on wildcard id.
* POST api/users
> * Sign-up for an account

## session
* POST api/session
> * Log-in to your account
* DELETE api/session
> * Log-out of your account

## boards
* GET api/boards/:userId
> * Returns boards filtered by user Id.
* GET api/boards/:userId/:boardId
> * Returns a board filtered by board Id
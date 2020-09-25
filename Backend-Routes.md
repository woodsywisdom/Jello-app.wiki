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
* GET api/:userId/boards
> * Returns boards filtered by user Id.
* GET api/:userId/boards/:boardId
> * Returns a board filtered by board Id
* POST api/:userId/boards
> * Create a board with a user Id attached

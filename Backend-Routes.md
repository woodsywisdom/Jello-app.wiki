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

## lists
* GET api/lists/:listid
> * Returns a list with basic info on all associated cards
* POST api/lists
> * Creates a new list associated to the current board
* DELETE api/lists/:listid
> * Removes a list from the current board and database

## cards
* GET api/cards/:cardid
> * Returns detailed information on a single card
* POST api/cards
> * Creates a new card in the associated list/board
* DELETE api/cards/:cardid
> * Removes the specified card from the current list and database
* PUT api/cards/:cardid
> * Edits details on a specific card
# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users - returns the user information of displayed tickers
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### tickers
* GET /api/tickers/:id - return assets' ticker symbol
### transactions
* GET /api/user/:user_id/transactions - shows all transactions made by the user
* POST /api/user/:user_id/transactions - creates transactions under the users history
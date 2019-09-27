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
* GET /api/tickers - returns relevant tickers (filtered by data/params)
* GET /api/tickers/:id - return ticker
* POST /api/tickers - creates a ticker
* PATCH /api/tickers/:id - edit a ticker
* DELETE /api/tickers/:id
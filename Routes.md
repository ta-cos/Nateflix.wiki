## Splash
### This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

GET /
Auth/Users
Users can sign up, log in, or log in as demo user.

GET /signup <br>
POST /signup <br>
GET /login <br>
POST /login <br>

## Profiles
GET /profiles : get a list of all profiles under the account <br>
GET /profiles/:profileId: login under the profile specified by click <br>
POST /profiles: add a new profile, within the limit of 5 per account <br>
PUT /profiles/:profileId: edit details of a profile i.e. img, name <br>
DELETE /profiles/:profileId: delete a profile, including all info <br>

## Reviews
GET /reviews/:reviewId: get details about a specific review <br>
POST /reviews: add a new review <br>
PUT /reviews/:reviewId: edit details of a review <br>
DELETE /reviews/:reviewId: delete a review <br>

## Search

GET /search: will return the information matching your input value

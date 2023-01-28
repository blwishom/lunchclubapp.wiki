# HTML
* `GET /` - `StaticPagesController#root`
# API Endpoints
## `session`
* `POST /api/session` - login
* `GET /api/session` - Get current user if someone is logged in
* `DELETE /api/session` - logout

## `members`
* `POST /api/members/` - sign up
* `GET /api/members/<int: member_id>` - get user's information
* `PATCH /api/members/<int: member_id>` - update user's information
* `GET /api/members/club/<int: club_id>` - get members of specific club

## `restaurants`
* `POST /api/restaurants/` - create restaurant
* `GET /api/restaurants/<int: restaurant_id>` - get restaurant's information
* `PATCH /api/restaurants/<int: restaurant_id>` - update restaurant's information
* `GET /api/restaurants/` - list all restaurants (deprecate once too many restaurants are around)
* `GET /api/restaurants/search` - query for specific restaurants

## `clubs`
* `POST /api/clubs/` - create club
* `GET /api/clubs/<int: club_id>` - get club's information
* `PATCH /api/clubs/<int: club_id>` - update club's information
* `GET /api/clubs/search` - query for specific clubs

## `lunches`
* `POST /api/lunches/` - create lunch
* `GET /api/lunches/<int: lunch_id>` - get specific lunch information
* `PATCH /api/lunches/<int: lunch_id>` - update specific lunch
* `DELETE /api/lunches/<int: lunch_id>` - delete specific lunch
* `GET /api/lunches/clubs/<int: club_id>` - get lunches for specific club

## `poll_options`
* `POST /api/poll_options/` - create poll option
* `PATCH /api/poll_options/<int: poll_option_id>` - edit poll option
* `DELETE /api/poll_options/<int: poll_option_id>` - delete poll option
* `GET /api/poll_options/lunch/<int: lunch_id>` - view all poll options for a lunch

## `votes`
* `POST /api/votes/` - create a vote
* `GET /api/votes/<int: vote_id>` - get info for specific vote, say person wants to view what they voted for
* `PATCH /api/votes/<int: vote_id>` - edit vote
* `DELETE /api/votes/<int: vote_id>` - delete vote, say user wants to retract vote
* `GET /api/votes/poll_option/<int: poll_option_id>` - view votes for specific poll option
* `GET /api/votes/lunch/<int: lunch_id>` - view votes for a specific lunch grouped by poll option.

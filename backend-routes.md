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
* `POST /api/restaurants/` - sign up
* `GET /api/restaurants/<int: restaurant_id>` - get restaurant's information
* `PATCH /api/restaurants/<int: restaurant_id>` - update restaurant's information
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

## `deals`
* `POST /api/deals/` - create deal
* `GET /api/deals/<int: deal_id>` - get specific deal info
* `PATCH /api/deals/<int: deal_id>` - update deal info
* `DELETE /api/deals/<int: deal_id>` - delete a deal ???what to do with a deal that is deleted though how does it affect lunch ???


Frontend:
lunchclub.com/login
lunchclub.com/logout
lunchclub.com/club/17/members
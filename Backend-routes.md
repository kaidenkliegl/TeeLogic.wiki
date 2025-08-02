## Authentication 
Method | Route | Description
-- | -- | --
POST | /auth/register | Register a new user
POST | /auth/login | Log in an existing user
POST | /auth/logout | Log out the current user
GET | /auth/me | Get current authenticated user


## Golfer 

Method | Route | Description
-- | -- | --
GET | /golfers | Get all golfers
POST | /golfers | Add a new golfer
GET | /golfers/:id | Get golfer details
PUT | /golfers/:id | Update golfer information
DELETE | /golfers/:id | Delete a golfer



## Tee Time


Method | Route | Description
-- | -- | --
GET | /tee-times | List all tee times (filterable by date)
POST | /tee-times | Create a new tee time slot 
GET | /tee-times/:id | Get details of a specific tee time
PUT | /tee-times/:id | Edit an existing tee time slot
DELETE | /tee-times/:id | Delete a tee time slot


## Reservation

Method | Route | Description
-- | -- | --
GET | /reservations | List all reservations (filterable by user/admin)
POST | /reservations | Create a reservation (connect user/golfer/tee time)
GET | /reservations/:id | Get a specific reservation
PUT | /reservations/:id | Update a reservation
DELETE | /reservations/:id | Cancel a reservation



## Notes
Method | Route | Description
-- | -- | --
GET | /reservations/:id/notes | Get notes for a reservation
POST | /reservations/:id/notes | Add a note to a reservation
PUT | /notes/:noteId | Edit a reservation note
DELETE | /notes/:noteId | Delete a reservatio


## Pricing
Method | Route | Description
-- | -- | --
GET | /pricing | Get all pricing rules
POST | /pricing | Add a new pricing rule (admin only)
GET | /pricing/:id | Get specific pricing rule
PUT | /pricing/:id | Update pricing rule
DELETE | /pricing/:id | Delete pricing rule



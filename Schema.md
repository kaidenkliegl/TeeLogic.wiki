## User
Column | Type | Description
-- | -- | --
id | UUID | Primary key
name | String | Full name
email | String | Unique email address
phone | String | Phone number (optional)
role | Enum | 'admin' or 'golfer'
created_at | DateTime | Timestamp of account creation


## Course
Column | Type | Description
-- | -- | --
id | UUID | Primary key
name | String | Course name
location | String | Address or general location
number_of_holes | Integer | Usually 9 or 18
par | Integer | Total par of the course
created_at | DateTime | Timestamp of creation

## Tee Time
Column | Type | Description
-- | -- | --
id | UUID | Primary key
course_id | UUID | Foreign key → Course
start_time | DateTime | Start time for the round
max_players | Integer | Max players (usually 4)
created_at | DateTime | Timestamp of creation


## Bookings
Column | Type | Description
-- | -- | --
id | UUID | Primary key
user_id | UUID | Foreign key → User
tee_time_id | UUID | Foreign key → TeeTime
status | Enum | 'booked' or 'cancelled'
created_at | DateTime | Timestamp of booking


## Tee Sheet Note
Column | Type | Description
-- | -- | --
id | UUID | Primary key
tee_time_id | UUID | Foreign key → TeeTime
user_id | UUID | Foreign key → User (must be admin)
note | Text | Free-form internal note
created_at | DateTime | Timestamp of creation



## Role | Description
-- | --
admin | Can manage tee times, courses, users, notes
golfer | Can book and cancel tee times


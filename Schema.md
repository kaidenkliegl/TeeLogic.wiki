## User
Field | Type | Description
-- | -- | --
id | integer | Primary key
full_name | string | Name of the staff member
email | string | Unique login email
password | string | Hashed password
role | string | e.g., "admin" or "staff"
created_at | datetime | Timestamp of account creation


## Golfer

Field | Type | Description
-- | -- | --
id | integer | Primary key
full_name | string | Golfer's name
email | string | Golfer's email address
phone_number | string | Contact number
member_status | string | "member" or "guest"
created_at | datetime | When the profile was added

## Tee Time 

Field | Type | Description
-- | -- | --
id | integer | Primary key
start_time | datetime | Time tee time begins
interval | integer | Minutes between groups (e.g., 10 mins)
holes | integer | 9 or 18
price | decimal | Default price if no override
max_players | integer | Max number of golfers per slot
created_at | datetime | Created timestamp

## Reservation




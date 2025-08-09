
<img width="1906" height="900" alt="Untitled" src="https://github.com/user-attachments/assets/fce48d08-9cf3-406c-b7a3-173ffbe544d3" />


## User
Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | User ID
username | STRING(40) | UNIQUE, NOT NULL | Login username
email | STRING(255) | UNIQUE, NOT NULL | Email
role | STRING(20) | NOT NULL | Role (admin, staff, etc.)
hashed_password | STRING(255) | NOT NULL | Hashed login password
course_id | INTEGER | FK to courses.id, NOT NULL | Linked course
created_at | DATETIME | DEFAULT datetime.utcnow | Account creation date

### Relationships

* FK course_id. One to one. One staff user can only belong to one course.


## Courses
Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Unique course ID
name | STRING(100) | UNIQUE, NOT NULL | Course name
total_holes | INTEGER | NOT NULL | Number of holes on the course
description | TEXT |   | Course description
address | STRING(255) |   | Physical address
phone | STRING(20) |   | Contact phone
email | STRING(100) |   | Contact email
created_at | DATETIME | | When the course record was created




## Golfer

Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Unique golfer ID
fullname | STRING(100) | NOT NULL | Golfer full name
phone_number | STRING(20) |   | Phone contact
email | STRING(255) |   | Email contact
member_status | STRING(20) | NOT NULL | Member type/status
course_id | INTEGER | FK to courses.id, NOT NULL | Linked course
created_at | DATETIME |  | When golfer was added


### relationships
* FK course_I. One to One. One Golfer can only belong to one course for querying purposes.

## Tee Time Settings
Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Unique setting ID
start_time | TIME | NOT NULL | First tee time of the day
interval_minutes | INTEGER | NOT NULL | Time interval between tee times
end_time | TIME | NOT NULL | Last tee time of the day
course_id | INTEGER | FK to courses.id, NOT NULL | Linked course
created_at | DATETIME | | When settings were created

* FK course_Id. One to One. One course can have one settings.

## Tee Time
Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Unique tee time ID
start_time | DATETIME | NOT NULL | Tee time start
course_id | INTEGER | FK to courses.id, NOT NULL | Linked course
interval | INTEGER | NOT NULL | Length of play in minutes
holes | INTEGER | NOT NULL | Number of holes for this tee time
max_players | INTEGER | NOT NULL | Max players allowed
available_spots | INTEGER | NOT NULL | Remaining available spots
status | available, blocked, split, event | NOT NULL | Status of the tee time
event_name | STRING(255) |   | 
created_at | DATETIME |  | When created

### Relationships
* FK course_id. Many to one. Many Tee times belong to one course.


## Pricing Rules

Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Pricing rule ID
title | STRING | NOT NULL | Rule name/title
day_of_week | STRING | NOT NULL | Applicable day(s)
time_range | STRING |   | Time range for rule
user_type | STRING | NOT NULL | Member/guest/etc.
rate | NUMERIC(5,2) | NOT NULL | Price rate
created_at | DATETIME |  | Rule creation date
course_id | INTEGER | FK to courses.id, NOT NULL | Linked course
created_by | INTEGER | FK to users.id | Created by user

### Relationships
* FK course_id. Many to one. Multiple pricings can belong to one course.
* FK created_by. Many to one. Many pricings can be created by to one user

## Reservation

Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Reservation ID
tee_time_id | INTEGER | FK to tee_times.id, NOT NULL | Linked tee time
total_price | NUMERIC(10,2) | NOT NULL | Total price
created_at | DATETIME |  | Reservation date

### Relationships
* FK tee_time_id. Many to one. One tee time can have many reservations.


## Notes

Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Note ID
content | STRING(300) |   | Note content
author_id | INTEGER | FK to users.id, NOT NULL | Author user ID
reservation_id | INTEGER | FK to reservations.id, NOT NULL | Linked reservation
created_at | DATETIME | | When note was added

### Relationships
* FK author_id. Many to one. many notes can belong to one User.
*FK reservation_id. One to One. One reservations has one note section.

## Reservation Golfers

Column | Type | Constraints | Description
-- | -- | -- | --
id | INTEGER | PK, AUTOINCREMENT | Unique ID
reservation_id | INTEGER | FK → reservations.id, NOT NULL | Linked reservation
golfer_id | INTEGER | FK to golfers.id, NOT NULL | Linked golfer
price | NUMERIC(10,2) | NOT NULL | Price per golfer
payment_group | INTEGER |   | Group payment identifier
payment_status | STRING(20) | NOT NULL | Payment status



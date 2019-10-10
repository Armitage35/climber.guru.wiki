# Models

> This document aims at planning our SQL model.

## Tables

List of tables:

- User
- Climb
- Session
- Places

### User table

List of fields to include in the user table:

- ID
- First name
- Last name
- City
- Country
- Nickname
- Cover
- Profile picture (link)
- Auth0
- Preffered climb type
- Favorite gyms
- Created on

### Climb table

List of fields to include in the Climb table:

- Climb ID
- User ID
- Session ID
- Grade
- Quality
- Created on

### Session

List of fields to include in the Session table:

- Session ID
- User ID
- Date
- Climb type
- Photo
- Tags
- Grading system
- Created on

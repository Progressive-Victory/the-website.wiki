# mySQL Database Structure Overview

Full schemas can be found in the-api repo [HERE: /the-api/tree/main/database](https://github.com/Progressive-Victory/the-api/tree/main/database).

## Tables:
### ActBlue Related
These tables hold information given to us by the actblue webhook
- act_blue_contribution_custom_fields
- act_blue_contributions
- act_blue_donors - has FK `user_id` related to `users.id`
- act_blue_donors_history
- act_blue_forms
- act_blue_lineitems

### Discord Related
These hold information about users in our discord server
- discord_event_attendance
- discord_events
- discord_state_roles
- discord_warns
- discord_users - has FK `userId` related to `users.id`

### User Related
These tables store our system's version of the user
- user_aliases
- user_roles
- users - has PK `users.id`
- users_history

### For Location Parsing
These tables contain every US zip code, and locations has the primary city and state related to each zip code
- locations
- zip_area_codes

### Misc Tables
- permissions - possible permissions that a role can have
- role_permissions - relations of what roles have what permissions
- roles - possible roles a user can have
- schema_history - history of ran schema names and execution times
- settings - discord server settings
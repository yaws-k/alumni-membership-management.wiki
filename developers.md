# Additinal explanation

## ERD

ERD only with keys.

Field (column) definitions are written on the files in [app/models](https://github.com/yaws-k/alumni-membership-management/tree/main/app/models). There is no schema.rb file like other Rails app because it uses Mongoid instead of ActiveRecord.

![ERD](developers/erd.svg)

The top entity is Years. There are 0 or more members belonging to each year, and each member has users (email) or addresses.  
Events manage both events and payments. Attendances manage which member participates which events (in another words, which member paid for which payments).

## Field explanations

Most fields should be easy to understand from their names. Here are some explanations that may confuse you.

TBD

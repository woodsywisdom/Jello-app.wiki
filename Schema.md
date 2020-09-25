# USERS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| email | string | not null, unique |
| fullname | string | not null |
| hashedpassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* User has many Boards
* Email is unique for every user

# Boards
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| title | string | not null |
| description | text |not null |
| userId | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* Boards has many Users

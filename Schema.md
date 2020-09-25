# USERS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| email | string | not null, unique |
| fullname | string | not null |
| hashedpassword | string | not null |
| boardId | integer | foreign key |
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
* Boards has many Lists

# Lists
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| title | string | not null |
| description | text |not null |
| boardId | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* Lists has many Cards
* List belongs to a Board

# Cards
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| title | string | not null |
| description | text |not null |
| listId | integer | not null, foreign key |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* a Card belongs to a List
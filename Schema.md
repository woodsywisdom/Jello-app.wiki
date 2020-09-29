# USERS
| **column name** | **Data Type** | **Constraints** |
| :------------- | :-------- | :---------- |
| id             | integer   | not null, primary key|
| email | string | not null, unique |
| fullname | string | not null |
| hashedpassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

* Users have many Boards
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

* Boards have many Users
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

* Lists have many Cards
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
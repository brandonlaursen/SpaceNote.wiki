## `Users`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
username      | varchar(25)   | not null, unique |
email         | varchar(100)  | not null, unique |
hashedPassword| varchar       | not null      |
profilPicUrl  | varchar       | not null      |

## `NoteBooks`
Column Type   | Data type     | Details       |
------------- | ------------- | ------------- |
id            | integer       | not null, primary key |
title         | varchar(25)   | not null,     |
userID        | integer       | not null, foreign Key |
bannerPicUrl  | varchar       | not null      |
* ### userId references Users Table
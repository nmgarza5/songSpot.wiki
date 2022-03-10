![image](https://user-images.githubusercontent.com/90273783/157757606-e7d51909-a491-44ec-b38f-26c52c27cfbe.png)

# Users
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| username| varchar| not null, unique|
| email| varchar| not null, unique|
| hashPassword| varchar| not null|
| profilePicture| text| not null|
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|

# Songs
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| userId| integer| not null, foreign key |
| genre| varchar| not null |
| title| varchar| not null|
| imageUrl| text| not null|
| audioUrl| text| not null|
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|

# Playlists
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| name| varchar| not null|
| userId| integer| not null, foreign key |
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|

# JoinSP
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| playlistId| integer| not null, foreign key |
| songId| integer| not null, foreign key |
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|

# Comments
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| content| text| not null|
| userId| integer| not null, foreign key |
| songId| integer| not null, foreign key |
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|


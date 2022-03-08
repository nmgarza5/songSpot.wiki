![image](https://user-images.githubusercontent.com/90273783/157274776-9401a091-8528-46b1-bc53-607667d51a7c.png)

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


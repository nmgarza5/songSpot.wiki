![image](https://user-images.githubusercontent.com/90273783/156940175-e9c301ae-10d0-4550-81a4-355df28cbfd6.png)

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
| title| varchar| not null|
| userId| integer| foreign key |
| artistsId| integer| foreign key |
| genreId| integer| not null, foreign key |
| imageUrl| text| not null|
| audioUrl| text| not null|
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|
- a song can have either a userId or an artistsId

# Playlists
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| title| varchar| not null|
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

# Artists
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| title| varchar| not null|
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|

# Genres
| column name | data type   | details|
|-------------|-------------|--------|
| id| integer| not null, primary key |
| title| varchar| not null|
| createdAt| timestamp| not null|
| updatedAt| timestamp| not null|
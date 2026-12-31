create database SPOTIFY;

show TABLES;

CREATE TABLE Users (
  user_id INT PRIMARY KEY,
  username VARCHAR(50),
  email VARCHAR(100),
  password VARCHAR(100),
  registration_date DATE
);

INSERT INTO Users (user_id, username, email, password, registration_date)
VALUES
  (1, 'Riyan', 'Riyan@gmail.com', 'password123', '2022-01-10'),
  (2, 'Sanjay', 'Sanjay@yahoo.com', 'password456', '2022-02-15'),
  (3, 'Amit', 'Amit@gmail.com', 'password789', '2022-03-20'),
  (4, 'Sheetal', 'Sheetal@yahoo.com', 'password12', '2022-04-25'),
  (5, 'Maahir', 'Maahir@gmail.com', 'password34', '2022-05-30'),
  (6, 'Prayan', 'Prayan@gmail.com', 'password56', '2022-06-05'),
  (7, 'Samarth', 'Samarth@yahoo.com', 'password78', '2022-07-10'),
  (8, 'Briti', 'Briti@yahoo.com', 'password90', '2022-08-15'),
  (9, 'Aabheri', 'Aabheri@gmail.com', 'password123', '2022-09-20'),
  (10, 'Anvika', 'Anvika@yahoo.com', 'password12', '2022-10-25');


CREATE TABLE Playlists (
  playlist_id INT PRIMARY KEY,
  playlist_name VARCHAR(100),
  user_id INT,
  created_at DATE,
  FOREIGN KEY (user_id) REFERENCES Users(user_id)
);

INSERT INTO Playlists (playlist_id, playlist_name, user_id, created_at)
VALUES
  (1, 'My Favorites', 1, '2022-01-15'),
  (2, 'Road Trip Mix', 2, '2022-02-20'),
  (3, 'Party Hits', 3, '2022-03-25'),
  (4, 'Relaxing Melodies', 4, '2022-04-30'),
  (5, 'Late Night Vibes', 5, '2022-05-05'),
  (6, 'Workout Pump', 6, '2022-06-10'),
  (7, 'Chill Beats', 7, '2022-07-15'),
  (8, 'Study Jams', 8, '2022-08-20'),
  (9, 'Throwback Tunes', 9, '2022-09-25'),
  (10, 'Weekend Grooves', 10, '2022-10-30');


CREATE TABLE Tracks (
  track_id INT PRIMARY KEY,
  track_name VARCHAR(100),
  artist_name VARCHAR(100),
  album_name VARCHAR(100),
  duration INT,
  release_date DATE
);

INSERT INTO Tracks (track_id, track_name, artist_name, album_name, duration, release_date)
VALUES
  (1, 'Shape of You', 'Ed Sheeran', 'Ã· (Divide)', 233, '2017-01-06'),
  (2, 'Blinding Lights', 'The Weeknd', 'After Hours', 200, '2019-11-29'),
  (3, 'Dance Monkey', 'Tones and I', 'The Kids Are Coming', 209, '2019-08-29'),
  (4, 'Bad Guy', 'Billie Eilish', 'When We All Fall Asleep, Where Do We Go?', 194, '2019-03-29'),
  (5, 'Rockstar', 'Post Malone ft. 21 Savage', 'Beerbongs & Bentleys', 218, '2017-09-15'),
  (6, 'Happier', 'Ed Sheeran', 'Ã· (Divide)', 207, '2017-01-06'),
  (7, 'Save Your Tears', 'The Weeknd', 'After Hours', 223, '2019-11-29'),
  (8, 'Never Seen the Rain', 'Tones and I', 'The Kids Are Coming', 186, '2019-08-29'),
  (9, "When the Party's Over", 'Billie Eilish', 'When We All Fall Asleep', 194, '2019-03-29'),
  (10, 'Circles', 'Post Malone', "Hollywood's Bleeding", 215, '2019-09-03'),
  (11, 'Thinking Out Loud', 'Ed Sheeran', 'x', 281, '2014-06-20'),
  (12, "Can't Feel My Fac", 'The Weeknd', 'Beauty Behind the Madness', 213, '2015-06-08'),
  (13, 'Dance Monkey', 'Tones and I', 'The Kids Are Coming', 209, '2019-08-29'),
  (14, 'Ocean Eyes', 'Billie Eilish', "Don't Smile at Me", 180, '2016-11-18'),
  (15, 'Sunflower', 'Post Malone ft. Swae Lee', 'Spider-Man: Into the Spider-Verse', 158, '2018-10-18'),
  (16, 'Photograph', 'Ed Sheeran', 'x', 258, '2014-06-20'),
  (17, 'Starboy', 'The Weeknd ft. Daft Punk', 'Starboy', 230, '2016-11-24'),
  (18, 'Dance Monkey', 'Tones and I', 'The Kids Are Coming', 209, '2019-08-29'),
  (19, 'Lovely', 'Billie Eilish ft. Khalid', '13 Reasons Why (Season 2)', 200, '2018-04-19'),
  (20, 'Better Now', 'Post Malone', 'Beerbongs & Bentleys', 231, '2018-04-27');


CREATE TABLE PlaylistTracks (
  playlist_id INT,
  track_id INT,
  position INT,
  FOREIGN KEY (playlist_id) REFERENCES Playlists(playlist_id),
  FOREIGN KEY (track_id) REFERENCES Tracks(track_id)
);

INSERT INTO PlaylistTracks (playlist_id, track_id, position)
VALUES
  (1, 1, 1),
  (1, 2, 2),
  (1, 3, 3),
  (1, 11, 4),
  (1, 13, 5),
  (2, 4, 1),
  (2, 5, 2),
  (2, 12, 3),
  (2, 14, 4),
  (3, 1, 1),
  (3, 3, 2),
  (3, 5, 3),
  (4, 2, 1),
  (4, 4, 2),
  (5, 1, 1),
  (5, 3, 2),
  (5, 5, 3),
  (5, 15, 4),
  (5, 16, 5),
  (5, 17, 6),
  (6, 2, 1),
  (6, 4, 2),
  (7, 1, 1),
  (7, 5, 2),
  (7, 18, 3),
  (8, 3, 1),
  (8, 4, 2),
  (9, 1, 1),
  (9, 2, 2),
  (9, 3, 3),
  (9, 4, 4),
  (9, 5, 5),
  (9, 19, 6),
  (9, 20, 7),
  (10, 1, 1),
  (10, 3, 2),
  (10, 5, 3);

select * from users;
select * from Playlists;
select * from Tracks;
select * from PlaylistTracks;


# Basic level:

#1.Find all the distinct album names.

select distinct ALBUM_NAME from TRACKS;

#2.Who is the artist of song 'Never Seen the Rain'?

select ARTIST_NAME,TRACK_NAME from TRACKS where TRACK_NAME = 'Never Seen the Rain'; 

#3.Name all the user & email, who have registered with gmail id.

select username,email as registered_gmail from users;

#4.List the name of users along with registration dates, who have registered after April-22.

select username,registration_date from users where registration_date > '2022-04-25';  

#5.Extract the name of tracks, artists, albums and release dates for tracks released in year 2017.

select track_name,artist_name,album_name,release_date from tracks where year(release_date) = 2017;

#6.Find the details of the users who have registed in between may and august.

select * from users where month(registration_date) between 5 and 8;

#7.Count the number of playlists created by each user.

select user_id, count(*) as number_of_playlist from playlists group by user_id;

#8.Find the track names and their durations for a specific album in the Tracks table.

select track_name,duration from tracks where album_name = 'your_album_name';

#9.Calculate the average duration of tracks in the Tracks table.

select round(avg(duration)) from tracks;

#10.How many users have registered with yahoo.com id?

select count(*) as total_users from users where email like '%@yahoo.com';


# Intermediate level:

select * from users;
select * from Playlists;
select * from Tracks;
select * from PlaylistTracks;


#11.Find the playlist names and the number of tracks in each playlist created by users 
#whose email addresses end with '@gmail.com'.

select playlists.playlist_id,playlists.playlist_name,count(playlistTracks.track_id) as 'No.of tracks'
from playlistTracks inner join playlists on playlistTracks.playlist_id = playlists.playlist_id inner 
join users on playlists.user_id = users.user_id where email like '%@gmail.com' group by 
playlists.playlist_id;

#12.Write a query to retrieve the usernames and email addresses of users who have created 
#playlists with more than 5 tracks and an average track duration greater than 200 seconds.

select users.username,users.email, avg(duration),playlisttracks.track_id from users inner join 
playlists on users.user_id = playlists.user_id inner join playlisttracks on playlists.playlist_id =
playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id group by 
users.username,users.email,playlisttracks.track_id having playlisttracks.track_id > 5 and 
avg(duration) > 200; 

#13.Find the track and artist names of the tracks that have a duration greater than the 
#average duration of all tracks in the 'Tracks' table.

select avg(duration) from tracks;
select * from tracks where duration > (select avg(duration) from tracks);

#14.Find the users who have created playlists with tracks from all albums released in a specific year.

select users.username,playlist_name,album_name, year(release_date) from users inner join 
playlists on users.user_id = playlists.user_id inner join playlisttracks on 
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id order by year(release_date) asc;

#15.Name of playlist and their total durations, sorted by the number of tracks in descending order.

select playlist_name,sum(duration),tracks.track_id from playlists inner join playlisttracks on 
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id group by playlist_name,track_id order by track_id desc;

#16.Find the playlists that have tracks with a duration longer than the average duration 
#of all tracks.

select playlist_name,playlisttracks.track_id,duration from tracks inner join playlisttracks on 
playlisttracks.track_id = tracks.track_id inner join playlists on playlists.playlist_id =  
playlisttracks.playlist_id where duration > (select avg(duration) from tracks) order by 
track_id desc;

#17.Find the top 3 playlists with the most tracks.

select playlist_name,count(track_name) as 'most track'from playlists inner join playlisttracks on
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id group by playlist_name order by count(track_name) desc limit 3;

#18.Calculate the average track duration for each user and display the results in descending order.

select username, round(avg(duration)) as 'average_track_duration' from users inner join playlists on 
playlists.user_id = users.user_id inner join playlisttracks on playlists.playlist_id = 
playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id group by 
username order by round(avg(duration)) desc;

#19.Find the track names and artist names of the tracks that are included in at least 
#two different playlists.

select track_name,artist_name,count(distinct playlists.playlist_id) as 'playlists' from playlists 
inner join playlisttracks on playlisttracks.playlist_id = playlists.playlist_id inner join tracks on 
playlisttracks.track_id = tracks.track_id group by track_name,artist_name order by 
count(distinct playlists.playlist_id) >= 2;

#20.Find the playlist names and the total duration of each playlist. Include only the 
#playlists created by users who registered in the year 2022.

select playlist_name,sum(duration) as 'total duration',username,year(release_date) from users inner 
join playlists on users.user_id = playlists.user_id inner join playlisttracks on playlists.playlist_id
= playlisttracks.playlist_id inner join tracks on tracks.track_id = playlisttracks.track_id where 
year(release_date) = 2022 group by username,playlist_name, year(release_date);


# Advanced level:

select * from users;
select * from Playlists;
select * from Tracks;
select * from PlaylistTracks;


#21.Find the track names and artist names of the tracks that are included in playlists 
#created by users who registered before the average registration date of all users.

select track_name,artist_name,username,registration_date from users inner join playlists on 
users.user_id = playlists.user_id inner join playlisttracks on playlisttracks.playlist_id = 
playlists.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id where 
registration_date < (select avg(registration_date) from users);

#22.Use subquery to retrieve the names of users who have created playlists containing tracks from both 
#the album 'After Hours' by The Weeknd and the album 'When We All Fall Asleep, Where Do We Go?' 
#by Billie Eilish.

select distinct username,playlist_name,track_name,album_name,artist_name from users inner join 
playlists on users.user_id = playlists.user_id inner join playlisttracks on playlists.playlist_id = 
playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id where 
artist_name = "billie eilish" or album_name = "after hours";

#23.Write a SQL query to extract the name of top 3 users with the highest average track duration 
#for their playlists.

select username, avg(duration) as 'average track duration'from users inner join playlists on 
users.user_id = playlists.user_id inner join playlisttracks on playlisttracks.playlist_id = 
playlists.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id group by username 
order by avg(duration) desc limit 3;

#24.Find the tracks that have a duration greater than the average duration of all tracks and 
#rank them within their respective albums.

select track_name,duration,album_name,rank()over(order by album_name asc) as 'rank by album' from 
users inner join playlists on users.user_id = playlists.user_id inner join playlisttracks on 
playlisttracks.playlist_id = playlists.playlist_id inner join  tracks on playlisttracks.track_id = 
tracks.track_id where duration > (select avg(duration) from tracks);

#25.Name the playlists along with the total number of tracks and the rank of the playlist based on 
#the number of tracks.

select playlist_name,sum(distinct tracks.track_id) as ' total No.of tracks',
rank()over(order by sum(playlisttracks.track_id)) as 'No.of tracks' from users inner join playlists on 
users.user_id = playlists.user_id inner join playlisttracks on playlisttracks.playlist_id = playlists.
playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id group by playlist_name;

#26.Find the users who have created playlists with the highest number of tracks from a specific artist.

select username,playlist_name,count(playlisttracks.track_id) as 'No.of tracks',artist_name from users 
inner join playlists on users.user_id = playlists.user_id inner join playlisttracks on 
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id group by artist_name,username,playlist_name order by count(playlisttracks.track_id) 
desc limit 1;

#27.Write a SQL query to retrieve the top most users who have created playlists with the highest 
#number of unique tracks from a specific artist.

select username,playlist_name,artist_name,count( distinct playlisttracks.track_id) as 'no. of tracks' 
from users inner join playlists on users.user_id = playlists.user_id inner join playlisttracks on 
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id group by username,playlist_name,artist_name order by 
count(distinct playlisttracks.track_id) desc limit 1;

#28.Find the tracks that have a duration greater than the average duration of all tracks 
#in their respective albums.

select * from tracks where duration > (select avg(duration) from tracks) 
order by duration asc;

#29.Find name of the playlists along with the user who created them, sorted by the number of 
#tracks in descending order and the username in ascending order.

select playlist_name,username,count(playlisttracks.track_id) as 'No.of track' from users inner join 
playlists on users.user_id = playlists.user_id inner join playlisttracks on 
playlists.playlist_id = playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = 
tracks.track_id group by playlist_name,username order by username asc,count(playlisttracks.track_id)
desc;

#30.Write a SQL query to retrieve the playlists along with the user who created them, and 
#the position of the track with the longest duration within each playlist.

select playlist_name,username,max(duration),tracks.track_id from users inner join playlists on 
users.user_id = playlists.user_id inner join playlisttracks on playlists.playlist_id =
playlisttracks.playlist_id inner join tracks on playlisttracks.track_id = tracks.track_id group by 
username,playlist_name,tracks.track_id having max(duration) = (select max(duration) from playlists 
inner join playlisttracks on playlists.playlist_id = playlisttracks.playlist_id inner join tracks on 
playlisttracks.track_id = tracks.track_id);







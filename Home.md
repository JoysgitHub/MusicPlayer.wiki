# CW1 Assessment: Testing by Student Name

## Introduction
This is a command line app written in java. It has various features that mimic apps like spotify and amazon music. Some of its features include adding a song, deleting a song, printing all the stored song.  
  
## Main Features
The application has the following features:
1. Add a new song to the list of songs
2. Remove a song from the list of songs
3. Print a list of all the songs stored
4. Print a list of songs over a given number of plays
5. Print top songs based on number of plays.

## Testing
Screenshots of my app features.

### Main Menu
![Main Menu Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/mainMenu.PNG)

This screenshot shows the menu and the choices the user gets.

### Print All Songs
![Print All Songs Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/printAllSongs.PNG)

This feature prints all the songs to the screen.

### Add Song
![Add Song Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/addSong.PNG)

This feature adds a new song to the list.

### Add Song 2
![Add Song Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/addSong2.PNG)

This screenshot shows the new added song.

### Delete Song
![Delete Song Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/deleteSong.PNG)

This screenshot shows the delete feature.

### Delete Song 2
![Delete Song Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/removeSong2.PNG)

This screenshot shows the deleted song.

### Print All Songs
![Print Top Songs Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/printAllSongs.PNG)

This feature prints all the stored songs.

### Print Top Song List
![Print Top Songs Screenshot](https://github.com/JoysgitHub/MusicPlayer/blob/main/images/printTopSongList.PNG)

This feature allows the user to print all the stored songs in descending order.

### Black Box Tests on Menu Choice

You need to test all the valid choices in the menu such as 1 to 5 and a values < 1 and > 5, and
a value that is not a valid integer.

| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Menu Choice | choice = 1 | Add Song Called | Add Song called | ok |
| Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok |
| Menu Choice | choice = 3 | Print All Songs Called | Print All Songs called | ok |
| Menu Choice | choice = 4 | Print Minimum Plays Called | Print Minimum Plays Called| ok |
| Menu Choice | choice = 5 | Print Top Songs List Called| Print Top Songs List Called | ok |
| Menu Choice | choice = 6 | Quit App | Quit App | ok |
| Menu Choice | choice = 0 | Error Message | Error Message | and try again |
| Menu Choice | choice = "one" | Error Message | Error Message | and try again |
| Menu Choice | choice = "//" | Error Message | Error Message | and try again |

### Black Box Tests on Add Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=99999 | Song added | Song added  | ok |
| Add Song | title="Title"<br/>artist="Artist"<br/>plays=ASDF |Error Message  |Error Message   |and try again|

### Black Box Tests on Remove Song
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Remove Song | id = 3 | Song 3 removed |Song 3 removed  |ok  |
| Remove Song | id = 33 | Error Message |Error Message  |and try again|
| Remove Song | id = // | Error Message |Error Message  |and try again|


### Black Box Tests on Print All Songs
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=3 | 8 Songs Printed | 8 Songs Printed  | ok|


### Black Box Tests on Print Top Song List
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=5 | 8 Songs in Descending order| 8 Songs in Descending order  |  ok |


### Black Box Tests on Minimum Plays
| Test  | Data  | Expected Result | Actual Result | Comment |
|-------|-------|-----------------|---------------|---------|
| Print All | choice=4 | 8 Songs Printed | 8 Songs Printed  | ok  |
| Print Top Songs | plays = 1,000,000 | 5 Songs Printed | 5 Songs Printed   | ok  |
| Print Top Songs | plays = 0 | 8 Songs Printed |  8 Songs Printed |ok   |
| Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |0 Songs Printed   | ok  |
| Print Top Songs | plays = ASDF | Error Message |Error Message   | and try again|
| Print Top Songs | plays = ///| Error Message |Error Message   | and try again|

## Evaluation
limitations or useful extensions that could be added to the application

1. Add more spotify like features for example recomending songs to users based on popularity.
2. Add a graphical interface to make the app more user friendly.
3. Group the song list according to the artist instead of the grouping everyone together, to make the list more organised. 
4. Improve the readability of the output e.g the list that is printed could be in a table with lines to appear more organised.
5. Add more detail about the songs e.g. The album name, The Year it was Published and Parental warning or age rating of the album.

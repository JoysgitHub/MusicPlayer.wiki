Welcome to the MusicPlayer wiki!
<html><body>
<!--StartFragment--><h1>CW1 Assessment: Testing by Joyson Cardoso</h1>
<h2><a id="user-content-introduction" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#introduction"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Introduction</h2>
<p>This wiki page can be copied and used as a template for the testing 
evidence required for the first CO452 Assessment 2022.
Please make sure it has your name at the top, and alter any of the 
content below.
Please remember if you do not show evidence of testing in this page then
 you will not get marks for any code that has not been tested.</p>
<h2><a id="user-content-song-list-app" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#song-list-app"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Song List App</h2>
<p>This is a basic console application that will emulate the main 
features of a music streaming service such as Spotify or Apple Music. 
The basic application is able to store a list of song objects. Each song
 object can store the artist’s name, the song title and the current 
number of times the song has been played.</p>
<h2><a id="user-content-main-features" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#main-features"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Main Features</h2>
<p>The application has the following features:</p>
<ol>
<li>Add a new song to the list of songs</li>
<li>Remove a new song from the list of songs</li>
<li>Print a list of all the songs stored</li>
<li>Print a list of songs over a given number of plays</li>
<li>Print a list of all the songs from most to least played</li>
</ol>
<h2><a id="user-content-testing" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#testing"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Testing</h2>
<p>Screenshots of console app</p>

<h3><a id="user-content-main-menu" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#main-menu"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Main Menu</h3>
<p><img src="https://github.com/DerekPeacock/Friday03/raw/main/images/MainMenu.png" alt="Main Menu Screenshot"></p>

<h3><a id="user-content-main-menu-print-all-songs" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#main-menu-print-all-songs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Main Menu Print All Songs</h3>

<p><img src="https://github.com/DerekPeacock/Friday03/raw/main/images/PrintAllSongs.png" alt="Print All Songs Screenshot"></p>
<h3><a id="user-content-add-song" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#add-song"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Add Song</h3>
<p><img src="https://github.com/DerekPeacock/Friday03/raw/main/images/AddSong.png" alt="Add Song Screenshot"></p>
<h3><a id="user-content-delete-song" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#delete-song"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Delete Song</h3>
<p><img src="https://github.com/DerekPeacock/Friday03/raw/main/images/DeleteSong.png" alt="Delete Song Screenshot"></p>
<h3><a id="user-content-print-top-songs" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#print-top-songs"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Print Top Songs</h3>
<p><img src="https://github.com/DerekPeacock/Friday03/raw/main/images/PrintTopSongs.png" alt="Print Top Songs Screenshot"></p>
<h3><a id="user-content-black-box-tests-on-menu-choice" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#black-box-tests-on-menu-choice"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Black Box Tests on Menu Choice</h3>
<p>You need to test all the valid choices in the menu such as 1 to 5 and a values &lt; 1 and &gt; 5, and
a value that is not a valid integer.</p>


Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Menu Choice | choice = 1 | Add Song Called | Add Song called | ok
Menu Choice | choice = 2 | Delete Song Called | Delete Song called | ok
Menu Choice | choice = 3 | Print All Song Called | Print All called | ok
Menu Choice | choice = 4 | Print Pops Called | Print Pops called | ok
Menu Choice | choice = 5 | Quit App | Quit App | ok
Menu Choice | choice = 0 | Error Message | Error Message | and try again
Menu Choice | choice = 6 | Error Message | Error Message | and try again
Menu Choice | choice = "one" | Error Message | Error Message | and try again

<html><body>
<!--StartFragment--><h3>Black Box Tests on Add Song</h3>


Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Add Song | title="Title"artist="Artist"plays=99999 | Song added |   |  

<!--EndFragment-->
</body>
</html>
<html><body>
<!--StartFragment--><h3>Black Box Tests on Remove Song</h3>


Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Remove Song | id = 3 | Song 3 removed |   |  
Remove Song | id = 33 | Error Message |   |  

<html><body>
<!--StartFragment--><h3>Black Box Tests on Print Songs</h3>


Test | Data | Expected Result | Actual Result | Comment
-- | -- | -- | -- | --
Print All | choice=3 | 10 Songs Printed |   |  
Print Top Songs | plays = 1,000,000 | 2 Songs Printed |   |  
Print Top Songs | plays = 0 | 10 Songs Printed |   |  
Print Top Songs | plays = 1,000,000,000 | 0 Songs Printed |   |  

<!--EndFragment-->
</body>
</html>
<h2><a id="user-content-evaluation" class="anchor" aria-hidden="true" href="https://github.com/DerekPeacock/Friday03/wiki/Testing#evaluation"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h2><h2>Evaluation</h2>
<p>The student should add five limitations or useful extensions that could be added to the application</p>
<ol>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
<li>Improvement, Extension or limitation</li>
</ol><!--EndFragment-->
</body>
</html>
## Use Case 1: Connecting with Spotify

"As a user who has the Spotify account and wants to connect to the application MoodMatch using my Spotify acoount, I click on the "connect with spotify" button located on the top right corner of the main/home page of the app and it will direct to Authorize-Spotify page. I click "LOG IN TO SPOTIFY" button(green rectangular button with circular ends) below the description (Connect Test_upliftme to your Spotify account) and it directs to the Spotify log-in page. If I created the Spotify account with Facebook then I click "LOG IN WITH FACEBOOK" button below the Spotify header on the top, but if I created the account with Email address then I type my email address in the bar below the "lOG IN WITH FACEBOOK" button and type the password below the bar you typed email address and click the "LOG IN" button below the password bar on the right."   

### Testing Procedure for Use Case1:

**Target**: 
* The target is to test the process of connecting the application with the Spotify using the account that the person wanting to listen to music using the MoodMatch application, already has.

**Testing Procedure**:
* On the main/home page (https://upliftme.herokuapp.com/) locate the Spotify button on the top right corner. Click the button which appears as a white Spotify icon on the left and a text, which reads "Connect with Spotify," on the right in the white rectangle 
* On the authorize-page, click the button, which apppear as a description that is "LOG IN TO SPOTIFY" in the green rectangle with fully rounded corner, is located below the description (Connect Test_upliftme to your Spotify account) and it directs to the Spotify log-in page and above the a description that is "SIGN UP FOR SPOTIFY" in the green rectangle with fully rounded corner
* On the log-in page: 

1. The account is created with facebook : Click the button, which appears as description that is "LOG IN WITH FACEBOOK" in the blue rectangle with fully rouned corder, is located below the Spotify icon with a description that is "Spotify" on the top of the page

2. The account is created with E-mail : Type the e-mail in the white rectangle bar below the a description that is "LOG IN WITH FACEBOOK" in the blue rectangle with fully rounded corner and type the password in the white rectangle bar below the e-mail bar. click log-in button which appears as a description that is "LOG IN" in green rectangle with fully rounded corner below the password bar. 

**Expected Outcome**: 
* After following the testing procedure, the following should happen - I clicked the 'Connect with Spotify' button after filling my login credentials, I should be redirected to the main/home page I started from. It did not change anything for main/home page, but the application is connected with the Spotify.


## Use Case 2: testing similarity of songs to selected mood

“As a person who wants to listen to music, I am on the homepage of the application MoodMatch. At this point I am already logged in using Connect with Spotify button on the top right corner of the page. I see a large text saying “MoodMatch” and a description about how I can get the music I want to listen to. I see a video of something like a concert in the background, and I see four moods Happy, Angry, Sad and Chill 😃 😠 😞 😎  in that order. I click a mood of my choice say for example “HAPPY” 😃 and wait for about 2 seconds when a page with a playlist of songs is displayed. I click the play button located in a player with a song name. This button is red in color and upon clicking it I hear a song that is HAPPY, either in terms of the lyrics of the song or the beat of the song.”

### Testing Procedure for Use Case2:

**Target**:

The target is to test that clicking a Mood button renders a playlist based on the Mood selected. The songs that are in the playlist are pertinent to the mood selected.

**Testing Procedure**:

On the homepage of the application I have verified that I am logged into Spotify using Connect with Spotify button. I now see a video of a concert playing in the background, and I see four mood buttons Happy, Angry, Sad and Chill 😃 😠 😞 😎 on the page. I also see a large text called “MoodMatch” and a description below it which says “Choose a mood and we will create a playlist that matches your mood.” Upon selecting the mood “HAPPY” I wait for two seconds and I am redirected to a page.

**Expected Outcome**:

I followed the testing procedure and chose a 'Happy' emoticon 😃 and waited for two seconds and a new page is displayed. I see a playlist with about 10 songs and a logout button on the top left corner of the page. I choose a track on the playlist and I see a red play button. I click this button and the song, which I selected, starts playing. This song is a 'Happy' song which falls under the mood category that I selected originally. 


## Use Case 3: Testing the play button in the player

"As a person who wants to play music, I followed the correct login procedures and selected a mood, lets say happy. At this point I see a playlist of about ten songs, I see a song at the top of the playlist. This song is inside a player and in the player I see a red color play button. I will click the play button, which is a triangle with the pointy side facing right. I click on the play button, and I verifiy that the I want to play is playing." 


## Use Case 4: Redirecting to home/main page of the Application.

"As a person who wants to go back the web application's home/main page, I am currectly in the webapge with about ten songs in a playlist, I see a back button, which appears as a arrow pointing to the left, at the top left corner of the page. I click the back button and wait for about 2 second. I am taken back to the homepage of the Web Application."

# Jazz | What is Jazz?

Jazz is a music application that lets the user choose how he/she is feeling (a mood) as soon as they enter the website, 
and based on the mood selection a song playlist is generated. Using Spotify Developer API call the user will get 
songs based off the selected Mood. The Application is writen in Express and React.

## Use of two repositories | Two applications

For this project, we have two applications which interact with each other. One repository is beautifulSoup, the current repository which has the front-end application codebase. For it to be easier to do user authentication using a click of a button, we have a separate backend-server which is required for the front end to render the playlists. The front end requests for an API which the backend listens to and responds to. Please see the backend repository for setup instructions at https://github.com/kishanankara/beautifulSoup-backend.

## Front End | React Application

### Implementation and Descrpiton of Compoments

#### Components 

Components let you split the UI into independent, reusable pieces, and think about each piece in isolation.
**Here is the official [React page](https://reactjs.org) for more information.**

#### App

  * This is the main component in the front end application. The App component renders other tags and components that are used in the App.
  * The constructor initializes the state of the component. Whenever the state changes the component re renders and the change is in effect immediately.
  * [State](https://reactjs.org/docs/state-and-lifecycle.html) - React's way of defining what happens when a component changes its View
  * [Props](https://reactjs.org/docs/components-and-props.html) - Useful in Playlist and SpotifyIcon components.


#### Header

  The Main Page basically, contains the background video, the four moods
  and the description.
  

#### LogoIcon

 Contains components for the Jazz Logo. Redirects to home page.
 
 
#### Moods

   This is the Moods component consists of four different moods to choose from upon a click
   redirects the user to a backend server which processes the request to go on the playlist.
   Four basic Moods so far.
   
  
#### Playlists

* Creates a playlist of songs. Uses the mood selected for the home page. Uses API call to fetch the track preview from Spotify 
      
* processTrack(trackItem)
     * afterMount(trackList) - Called only after setState completes in componentDidMount. Looks for a list of tracks in data and, if found, saves to state
     
* pruneTracksList(tracks)
   * Input: tracks as fetched from API call for mood-specific playlist
   * Output: list of tracks processed to only include those with both album art and a preview_url
  
#### SpotifyIcon

Adds the log in to Spotify button to the website
  
## Back End | Express Application

### Server

Listens for API calls and processes them accordingly. Interacts with the Spotify API to authenticate user. After the authentication process, sends a token to the front end which is then used to make API calls to Spotify.

## Confused?

Read the [Spotify Developer](https://beta.developer.spotify.com/documentation/general/guides/authorization-guide/) Documentation for OAuth
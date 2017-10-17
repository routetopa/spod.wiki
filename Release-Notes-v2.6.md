# SPOD "[Yildun](https://it.wikipedia.org/wiki/Yildun)" (v. 2.6) 
### (October 13th 2017)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features

* SPOD app for Android Mobile 
A SPOD Mobile application highlights the main features of desktop version of SPOD platform: the Agora and the Cocreation.   
The Cocreation media room of the  mobile SPOD app allows to create a gallery of photo in an own room, with additional data, such as Description, Title, Date and photos and to see exactly where the photo was taken with geolocalization details (GPS coordinates). This room with media datasets will be synchronized on the SPOD platform to enrich with other data cultural information and afterwards to publish in SPOD platform.
The cocreated room will have a new type named “Media rooms” on the SPOD and will be also accessible on SPOD (if needed, actually, you should use the F5 button refreshing the web page).
By using SPOD Mobile users will not only share content (e.g., photos) but photos will also include automatically geolocation for each photo in the mobile app. 
What’s new in SPOD app:
  * **Agora and discussion rooms** with synchronous notification in mobile version 
  * **Authentication using Facebook login** on SPOD app:  enabling users to sign in with their existing credentials of Facebook:
    * Added support of OAuh2 authentication 
    * SPOD app available on  Android O.S.
    * Alpha version of SPOD app: the experimental versions of SPOD is currently published and available on the Google Play Store (https://support.google.com/googleplay/answer/7003180?hl=en)


  * **Agora  and Comments Graph**:
The Comments Graph highlights the interactions among users in a discussion room. The reply tree is a graph where vertices are users and the edge represent any interaction between the users:
    * Each node of the graph represents an user 
    * The edge between the user represents the reply between the users and the white edges
     represent the interaction among users
    * The Individual answers  become white highlighted incoming  and outgoing  edges   upon mouse-over of the specific user  
    * The activity is represented the “reply to” edges, labelled with the number of replies of an user  
    * The thickness of each edge  shows the number of received replies of an user
    (GitHub issue #254 )


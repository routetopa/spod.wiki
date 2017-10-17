# SPOD "[Yildun](https://it.wikipedia.org/wiki/Yildun)" (v. 2.6) 
### (October 17th 2017)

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

### Fixed Issues
All fixed  issues are available at following [link](https://github.com/routetopa/spod/issues?q=is%3Aissue+is%3Aclosed+milestone%3A%22SPOD+v.2.6+%28Yildun%29%22)

#### Note
SPOD  app mobile for SPOD v.2.6 requires to clear cache and data on  your Android phone (only  for previous installation of SPOD app):
    * Uninstall SPOD app
    * Clear browsing app of your Chrome app    (more details are available at https://support.google.com/chrome/answer/2392709?co=GENIE.Platform%3DAndroid&hl=en )
    * Clear cache and  data of SPOD app


 ## Some screenshots of the main features in “Yildun” (v.2.6) follow:

 ### SPOD app mobile: news and updates
   * Google Play Store: Discover and download SPOD  app for your Android phone through the Google Store app. Search for keyword "SPOD Mobile" on the Google Play Store.

![Google Play Store : Search](https://github.com/SPOD-Lab/Deployment/blob/master/Images/GooglePlayStore.png)
 ### SPOD app and authentication
   * Standard authentication: on the left side the icon of SPOD Mobile, indeed on the right side the SPOD credentials to access SPOD platform
![Spod app authentication](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODMobileStandardAuthentication.png)
   * Log In with Facebook  account allows users to log into SPOD platform using Facebook account and the Facebook log in page will be displayed

![Connect with Facebook account](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODMobile-ConnectFacebook-en.png)
 ### SPOD app: news at glance
   * Create a media room that it will be synchronized in SPOD desktop version
    * You can access several SPOD Mobile App functions on the menu page. Tap the menu icon (three horizontal line ) to view these options
![SPOD app: menu](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODAppMenu.png)
   * Populate your dataset starting to add new item in the media room that it will be synchronized in SPOD desktop version:
     * Each added photo is a geo-referenced GPS coordinate and additional data (such as Title, description) 
![SPOD app: cocreation (UI)](https://github.com/SPOD-Lab/Deployment/blob/7b53c894a1e8513dfa15d09a9d8c53b09d842494/Images/SPODAppMobilenewUICocreation.png)
      * Synchronized dataset in SPOD desktop version  with initial data, such as Title, Description, Location, Date, Image, will be created
![SPOD app v.2.6: media room in desktop version](https://github.com/SPOD-Lab/Deployment/blob/9e487c7612e74883d1b21563a11a0757d9d15ef1/Images/Mobile-MediaRoom.png)
 ### Agora and discussion room   
   * Show all rooms in Agora
![Spod app v. 2.6: Agora](https://github.com/SPOD-Lab/Deployment/blob/6c82ca2b6c6e9d372406837860569e7309e2684f/Images/SPODAPP-Agora-1.png)
   * Details about a post with datalet 
![SPOD app v. 2.6: details in discussion room](https://github.com/SPOD-Lab/Deployment/blob/af82df7c347f40824e6ccd486ff3f73c7fa493cd/Images/SPODAPP-Agora-datalet%20-2.png)
 ### Agora and Comments Graph
   * A new graph, named Comments Graph, has been introduced to highlight the interaction among the users 
![Agora v. .2.6: Comments graph](https://github.com/SPOD-Lab/Deployment/blob/3ab2e58264c8a68c666b747692c25793c6baccbe/Images/CommentsGraph-Menu-Final.PNG)
     * Features of the Comments Graph: 
       * The thickness of each edge  shows the number of received replies of an user
![Agora v.2.6: comments graph](https://github.com/SPOD-Lab/Deployment/blob/b429a7c7602b00610435983b9a4170c9ada818da/Images/CommentsGraph%20(2).png)
       * White highlighted incoming and outgoing edges upon mouse-over of an user show interaction among users
  ![Agora v.2.6: white edge ](https://github.com/SPOD-Lab/Deployment/blob/1b38511d894eed38cb359ffba19de6a1a6a139c3/Images/CommentsGraph-replies.PNG)

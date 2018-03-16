# SPOD "[Zavijah](https://it.wikipedia.org/wiki/Zavijava)" (v. 3.1) 
### (March 16th 2018)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features
* **Co-creation data (or media) room**:  new features have been introduced in the data co-creation. The first feature allows uploading a geospatial file in the ESRI shapefile format and the supported  coordinates reference system is EGS 84. The second feature allows publishing directly into CKAN portal with metadata and additional notes.  Only users with “publisher” user role will be able to publish in the CKAN portal. A wizard will assist  the user in  the publication of metadata information and notes of the co-created dataset 
  * Publish a dataset into CKAN porta with metadata and notes 
  * Import  geospatial file type (such as Shapefile)

**Fixed main issues**
  * An empty etherpad template is available to configure for each user of a correlation room. (Git Hub issue #346)
  * A notification e-mail in Co-creation allows confirming to join a room (Git hub issue #349)

* **SPOD for Mobile: Android app version 1.3.1**
A SPOD Mobile application highlights the main features of the desktop version of SPOD platform: the Agora, Cocreation, and NewsFeed with email and push notifications.   
The Cocreation media room of the  mobile SPOD app allows to create a gallery of photo in a specific room, with additional data, such as Description, Title, Date and photos and to see exactly where the photo was taken with geolocalization details (GPS coordinates). This room with media datasets will be synchronized on the SPOD platform to enrich with other data cultural information and afterwards to publish in SPOD platform. By using SPOD Mobile users will not only share content (e.g., photos) but photos will also include automatically geolocation for each photo in the mobile app. 
Fixed bugs in SPOD  mobile app: 
  * Push notifications  of  agora room  deliver a message to the user’s home screen even when the app is not visible (Git Hub issue #327)
  * SPOD Mobile app: SPOD app for Android is currently published and available on the Google Play Store, searching for content by  “SPOD Mobile” name
(https://play.google.com/store/apps/details?id=eu.spod.isislab.spodapp&hl=en)
* **Datalet**
  * The link back to the datalet of a DKAN Open Data portal shows the dataUrl (Git Hub issue #363)  of the DKAN website
  * Timeline and media slider dalatets show more descriptive fields in step 3 of the wizard of the Controllet. (GitHub issues #294, #360) 

**Fixed Issues**
All fixed issues are available on the Git Hub at following link


.....

* **Introducing maplets  in My space and Agora**:  the map datalet, implemented in collaboration with Ancitel team, has been  introduced also in  Agora and My space of SPOD platform. A wizard helps to create a user-generate street maps adding all kinds of useful details.
 	(Prato Feedback, December 20, 2016, #175)
* **Cocreation**
  * A new feature, a new “IMPORT FROM SPOD” button in the Cocreation data  rooms, allows to import  datasets from SPOD platform , i.e. selecting datasets stored on the SPOD platform (among the Open data providers ) or published in the Cocreation rooms.

* **Mobile SPOD app**:  the new version (v. 1.3.0) introduces  the social  activities of the  What’s new page  allowing 
comments with likes, photos (taken from gallery or take a picture)

* **Silverdecisions 1.0**: it is now possible into MySpace to use the updated version of SilverDecisions 1.0. For specific documentation, you can access https://github.com/SilverDecisions/SilverDecisions/wiki/Documentation 

## Minor features
* **Cocreation media room**: Delete the photos in the gallery of the photos of the Cocreation data or media rooms 
(Dublin Feedback, November 15 2017, issue of the GitHub #319 )

## Fixed Issues
All fixed bugs are available at address on the GitHub at link (https://github.com/routetopa/spod/milestone/14?closed=1);

**Notes**
Upgrading to the new release (v.2.8) of the following platforms: spod.routetopa.eu, spod.databenc.it, prato.routetopa.eu.
All the other platforms will be updated at the beginning of the next month.

**Some screenshots of the main features in “Zaurak” (v.2.8) follow:**
* Cocreation data room: import from SPOD platform
  * **_IMPORT FROM SPOD_** button  (as depicted in screenshot (1), (2), (3) ) of the Cocreation data room  opens a wizard that allows to choose datasets  of the open data providers (e.g., “FROM PROVIDER” tab) or    published cocreated datasets  stored in the  SPOD platform; finally the “IMPORT DATASET” button allows to import the chosen datasets in the sheet of the Cocreation data room.

![Import from SPOD](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CocreationImportFromSPOD.png)

* **SPOD Mobile app** 
The “What’s new” page has been introduced in the app mobile to show all activities in SPOD platform, it allows adding posts with image  of the own gallery or take a photo.
![What's new in SPOD app](https://raw.githubusercontent.com/SPOD-Lab/Deployment/51615844016b92257f52808fb51847684a08bc29/Images/AppWhatsNew.png)

* **Agora and maps**: a wizard helps to create a user-generate street maps adding all kinds of useful details.

![Agora and map](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Agora+Maps.png)
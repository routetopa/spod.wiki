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
All fixed issues are available on the Git Hub at following [link](https://github.com/routetopa/spod/milestone/17?closed=1)

## Fixed Issues
All fixed bugs are available at address on the GitHub at link (https://github.com/routetopa/spod/milestone/14?closed=1);

**Notes**
(1) Upgrading to the new release (v.3.1) of the following platforms: spod.routetopa.eu, spod.databenc.it, dublin-spod.routetopa.eu, nl-spod.routetopa.eu, issy.routetopa.eu.
The Prato platform will be updated at the beginning of the next month (April 2018).
(2)SPOD  app mobile 1.3.1 for SPOD v.3.1 requires to clear cache and data on  your Android phone (only  for previous installation of SPOD app):
 * Updating SPOD app through Google Play
 * Clear browsing app of your Chrome app    (more details are available at https://support.google.com/chrome/answer/2392709?co=GENIE.Platform%3DAndroid&hl=en )
 * Clear cache and  data of SPOD app

**Some screenshots of the main features in “Zavijah” (v.3.1) follow:**
* Publish into CKAN open data portal
  * Specify details such as CKAN platform address, CKAN and organization API keys. 

![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PublishIntoCKAN-1.png)
  * The imported dataset will be shown
![The dataset ](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PublishIntoCKAN-2.png)
  *  Metadata and  notes to the co-created dataset will be shown
![Metadata and  notes to the co-created dataset will be shown](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PublishIntoCKAN-3.png)
  *  Publish notes to the co-created dataset
![Publish notes to the co-created dataset](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PublishIntoCKAN-4.png)
  *  Here the publication of dataset with metadata and notes on the CKAN portal
![The publication of dataset with metadata and notes on the CKAN portal](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PublishIntoCKAN-5.png)
* Co-creation data room and shape geospatial file type (such as Shapefiles)
  * The  “Import  ShapeFile” new button opens a wizard  to upload the shapefile (.zip)
![The “Import  ShapeFile” new button opens a wizard  to upload the shapefile](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/2d2f232f34433a645a9521af773668eda81cc241/Images/ImportShapeFileIntoCKAN-7.png)
  * The shapefile in the Co-creation data room
![The shapefile in the Co-creation data room](![Publish dataset in the CKAN portal](https://github.com/SPOD-Lab/Deployment/blob/2d2f232f34433a645a9521af773668eda81cc241/Images/ImportShapeFileIntoCKAN-8.png))
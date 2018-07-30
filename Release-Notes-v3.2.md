# SPOD "[Zibal](https://en.wikipedia.org/wiki/Zeta_Eridani)" (v. 3.2) 
### (July 31 2018)
Our [Working Group](https://www.routetopa.eu/) is proud and happy to release the new version 3.2 of the Social Platform for Open Data (SPOD), the first one produced by the Working Group!. Our SPOD allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
Among the most relevant new features of “Zibal” SPOD platform: 

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features
* "**Commentarium room**": a new type of Co-creation room.  A new feature has been introduced in the co-creation. Commentarium room allows the owner of the room to upload and modify a document, and adding comments; all invited users can only add annotations to the document (that is in read only) and it is possible to mark the text originally selected when user adds a comment. 

 * DCAT Application profile (DCAT-AP) for data portals in  Europe  has been introduced, in addition to the Dublin Core Metadata:
DCAT-AP, specification based on W3C’s Data Catalogue vocabulary, allows to describe metadata of datasets in Europe. This common metadata schema allows
     * Increase the discoverability of the open data 
     * Increase the re-use of the data
     * Search across platforms with no difficulties of separate models or  different languages 
The SPOD platform ([SPOD platform](http://spod.routetopa.eu/)) allows to choose the metadata standard (DCAT-AP-it or Dublin Core for now) in the cocreation rooms. In addition, SPOD platform allows to publish on the CKAN portal with DCAT-AP conform metadata.


**Fixed main issues**
All fixed issues are available on the Git Hub at following [link](https://github.com/routetopa/spod/issues?q=is%3Aissue+is%3Aclosed)

***

  * SPOD Mobile app: SPOD app for Android is currently published and available on the Google Play Store, searching for content by  “SPOD Mobile” name
(https://play.google.com/store/apps/details?id=eu.spod.isislab.spodapp&hl=en)
* **Datalet**
  * The link back to the datalet of a DKAN Open Data portal shows the dataUrl (Git Hub issue #363)  of the DKAN website
  * Timeline and media slider dalatets show more descriptive fields in step 3 of the wizard of the Controllet. (GitHub issues #294, #360) 

**Fixed Issues**
All fixed issues are available on the Git Hub at following [link](https://github.com/routetopa/spod/milestone/17?closed=1)


**Notes**
(1) Upgrading to the new release (v.3.2) of the following platforms: spod.routetopa.eu, spod.databenc.it.
 * Updating SPOD app through Google Play
 * Clear browsing app of your Chrome app    (more details are available at https://support.google.com/chrome/answer/2392709?co=GENIE.Platform%3DAndroid&hl=en )
 * Clear cache and  data of SPOD app

**Some screenshots of the main features in “Zibal” (v.3.2) follow:**
* SPOD and metadata standard: Choose the standard metadata (DCAT-AP or Common core)
  * When a new room created, the  dialog allows to choose different standard metadata   
![SPOD and metadata standard:](https://github.com/SPOD-Lab/Deployment/blob/master/Images/MetadataDialog_1.png)
  * The DCAT-AP metadata of SPOD platform, for example, allows to choose the dataset theme for the dataset classification according to  the Metadata Registry  (MDR)  data themes vocabulary
![SPOD and metadata standard](https://github.com/SPOD-Lab/Deployment/blob/master/Images/MetadataSPOD_2.png)
* In addition, the metadata allows to choose the language of the dataset
![SPOD and metadata standard](https://github.com/SPOD-Lab/Deployment/blob/master/Images/MetadataSPODLan_3.png)
* The Open Data portal allows to choose the language if the dataset is available in multiple languages
![SPOD and CKAN](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CKAN_4.png)
**Commentarium room with annotations**
* In the cocreation room, the commentarium room is available  
![Commentarium in SPOD ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium_5.png)
* The  “Import  ” button allows to upload a document (any text or document ) (Only  the Owner (creator) of the room can edit/delete/upload)
![Commentarium in SPOD ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium_6.png)
* All user can add comments  and annotations for the document and the  all comments will be visible on the right of the page: Highlight selected text (1) when creating a comment (2, 3)
![Commentarium in SPOD ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium_7.png)
* When navigating with the mouse on the text (1) , the  annotation is shown (2) on the right side of 
the pages
![Commentarium in SPOD ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium_8.png)
* When navigating with the mouse on the text (1) , the  annotation is shown (2) on the right side of 
the pages
![Commentarium in SPOD ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium_9.png)
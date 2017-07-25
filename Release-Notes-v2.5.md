# SPOD "[Wasat](https://en.wikipedia.org/wiki/Delta_Geminorum)" (v. 2.5) 
### (July 25th 2017)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features

1. **SPOD for Mobile**: a first prototype of the mobile SPOD app allows to create a gallery of photo in an own room, with additional data, such as Description, Title, Date and photos and to see exactly where the photo was taken with geolocalization details (GPS coordinates). This room with media datasets will be synchronized on the SPOD platform to enrich with other data cultural information  and afterwards  to publish in SPOD platform.
The cocreated room will have a new type named “Media rooms” on the SPOD and will be also accessible on SPOD (if needed, actually, you should use the F5 button refreshing the web page).
By using SPODMobile users will not only share content (e.g., photos) but photos will also include automatically geolocation for each photo in the mobile app. 
The prototype (only for internal testing, not yet ready for release to users!) is available as APK file for Android (only for versions 4.1 and superior) is available at the following address:
      * http://deep.routetopa.eu/spodmobile/SPODMobile.apk 
To install APK files on Android access to the URL from the phone and follow instructions (if needed, further instructions can be found here http://www.wikihow.tech/Install-APK-Files-on-Android)   
2. **Compatibility**: now also OData protocol works fine allowing to visualize datasets; e.g. SPOD visualizes all datasets  stored in the  CBS data, containing statistical data (https://opendata.cbs.nl/)
(Utrecht  Feedback, July 18th 2017, [#79](https://github.com/routetopa/spod/issues/79) improve the performance and efficiency of the private space.
3. **Share SPOD content on social media, i.e. Facebook, Twitter and Google+** allows to customize web pages, introducing new web link and  internationalization in the SPOD Tour when the media link selected 
(Dublin plenary meeting feedback, May 25th 2017)
4. **Agora  and pdf file**: to each post in a discussion room,  it is possible to upload  an pdf files
      * In a discussion room, it is possible uploading pdf files (with size limit of 2 MB).
(Issy, Groningen, SPOD Final Release Requirement  Feedbacks , GitHub Issue [#68](https://github.com/routetopa/spod/issues/68), [#9](https://github.com/routetopa/spod/issues/9), [#129](https://github.com/routetopa/spod/issues/129))
5. **Cocreation data room**:  a new media room for mobile app is available
      * Dataset will be created with initial data (title, description, geolocalization details, images and date) from SPOD mobile app.
6. **CSV import wizard**: when importing a CSV in a cocreation room, now a wizard guides the users, proposing a preview of the file and performing some sanity checks on the proper formatting (actually, number of columns common to all the rows and wrong or missing header)
7. **SPOD platform in Spanish** is available on the research SPOD platform (http://spod.routetopa.eu/)
(Thanks to Martha Avila-Maravilla, University at Albany, The State University of New York, GitHub Issue [#273](https://github.com/routetopa/spod/issues/273))

### Fixed Issues
List of all closed issues is available [here](https://github.com/routetopa/spod/issues?q=is%3Aissue+is%3Aclosed+milestone%3A%22SPOD+v.2.5+%28Wasat%29%22)


## **Notes**
 To clear the browser’cache,  more details are available [here](http://www.wikihow.com/Clear-Your-Browser%27s-Cache).  

### How clear browsing data in the cache:

![Clear cache browser](https://github.com/SPOD-Lab/Deployment/blob/master/Images/ClearCacheBrowser-v2.4.png)

## Some screenshots of the main features in “VWasat” (v. 2.5) follow:
### SPOD shares datalets on social media (e.g., Facebook , Twitter, Google +) 

### SPOD app mobile
Create a synchronized dataset in SPOD platform with photo with geolocalization 
 * Mobile SPOD app: on the left side the icon of SPOD Mobile, indeed on the right side the mobile credential
![SPOD mobile: authentication](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SpodMobile-1.png) 
 * Create a media room that it will be synchronized in SPOD desktop version
![SPOD mobile: create a media room](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODMobile-App-CreateMediaRoom.jpg.png)
 * Take a picture typing Title, description and an initial dataset will be create in the created room in SPOD desktop platform with other data (geolocalization data,  photos)

![SPOD Mobile](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Screenshot_2017-07-22-06-47-38.png)
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Screenshot_2017-07-22-06-47-38.png"  height="540" width="960">

 * Synchronized dataset in SPOD desktop version  with initial data, such as Title, Description, Location, Date, Image, will be created
![SPOD Mobile)[SPOD mobile: synchronized media room](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODMobile_SynchronizeMediaRoom.png)

### SPOD Tour with internationalization.
Each web page of SPOD Tour can be customized, introducing  for example  link or other content . 
 * In Facebook, clicking on the SPOD post a new page explains details about the  owner of the  posting,  where the data visualization is in SPOD (e.g., in What’s new, in Agora).   

### OData protocol (for CBS data portal)
Controller works fine a visualizing statistic datasets; e.g.  selecting datasets of  the CBS data portal.
* _External url =_ “https://opendata.cbs.nl/ODataApi/odata/37296ned/TypedDataSet”
!(OData protocol )[https://github.com/SPOD-Lab/Deployment/blob/master/Images/ODATAProtoco-1_v2.5.png]
!(Odata protocol: a datalet)[https://github.com/SPOD-Lab/Deployment/blob/master/Images/ODATAProtoco-1_v2.5.png]
***

### My space with a new interface
![My space: a new interface](https://github.com/SPOD-Lab/Deployment/blob/master/Images/MySpace-v.2.5.png)
***

### Cocreation data room and “Import CSV wizard”: 
Cocreation data room provides a new architecture allowing to import a csv data file using an import wizard with suggestions for unsure data in *.csv is correctly imported.
The Co-creation provides an improved wizard to inform the user about the CSV file quality. When the file has an error, the wizard shows the issue in red and does not allow the file import. In this version two checks have been added:
* CSV files with an empty header
* CSV files that have a different number of fields in its rows.
**An example of imported correctly dataset** 
![SPOD v2.5: CSV import wizard ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CSVImport_Wizards_2.5.jpg)
**An example of a csv file error, e.g., the file shows an empty header.**
![SPOD 2.5: CSV Import wizard](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CVSImportWizard_2.5.jpg)
### Agora and upload PDF file
![Agora and PDf file](https://github.com/SPOD-Lab/Deployment/blob/master/Images/UploadPdfAgora.png)

### SPOD plaform in Spanish 
![SPOD in Spanish](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SpanishSPOD.png)
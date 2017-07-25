# SPOD "[Wasat](https://en.wikipedia.org/wiki/Delta_Geminorum)" (v. 2.5) 
### (July 25th 2017)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features
1. **Sharing SPOD  on social media , i.e. Facebook, Twitter and Google+**:  SPOD allows to users to share  any data visualization of the daily life activities (i.e., datalets) on Twitter,  Facebook  and Google+. A “Share” button in each datalet will pop up a new window to pre-fill a tweet with a link of a SPOD datalet ,  a post on Facebook  or google plus  with a content embedded  a preview of the datalet.
      * Share on Facebook

----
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

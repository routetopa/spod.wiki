# SPOD "[Zosma](https://en.wikipedia.org/wiki/Delta_Leonis)" (v. 3.3) 
### (December 18 2018)
Our  <a href="https://www.routetopa.eu/" target="_blank">Working Group</a> is proud and happy to release the new version 3.3 of the Social Platform for Open Data (SPOD), the first one produced by the Working Group!. Our SPOD allows easy discussions, effective co-creation and smooth social interactions around Open Data. <br>
Among the most relevant new features of “Zosma” SPOD platform: 

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 

***
## Major features
* **Deep2** (DatalEt-Ecosystem Provide), the subsystem that offers the visualization components has been entirely redesigned to improve performances and for greater usability (more details below).

* **Cocreation room**: 
  * A new User-friendly Interface in the Cocreation: 
    * Each cocreated  room shows more details, such as the description, the avatar of the owner of the room.
    * The main menu of the cocreation provides information such as the ownership of the room, pending and accepted  invites for the cocreated room; title and description of the room   
    * The **form** in the Cocreation introduces types of roles (the ownership and user rules): the ownership of the room can create, modify the form; all other users can add only new rows to the questionnaire.
* **Commentarium room** introduces the type of roles (the creator and annotator) and tags in a shared document.
* New datalets included (also provided within the controllet): 
  * New datalets, such as **Polar**, **Spider**, **Funnel Pyramid** and, **CloudWord charts**, have been introduced in SPOD platform.
* **Datalet** now provides an improved **exporter of images**:
  ***** A newly redesigned exporter  of an image for published datalets  with preset size for image post ideal for Facebook, 
 Twitter and Google+ or custom image sizes. 
 * **Linking to the SPOD landing page** (i.e. Datalet link): In SPOD, each published datalet offers its own link service allowing to share directly, on the social networks, the URL of the landing page  of a published SPOD datalet with additional information.
* **Chinese SPOD platform**: SPOD platform  in the Chinese language for the project, that focuses on Mandarin-speaking communities and open government data usage in Taiwan,   led by Dr. Hsien-Lee Tseng, assistant professor of the Department of Public Administration and Management, National University of Tainan. The objectives are to have a ROUTE-TO-PA website translated to Mandarin Chinese and to publish more than one open datasets on TET platform.
* Wide access to datasets previously not accessible: 
  * Several CKAN services were not accessible as the HTTP server was not correctly configured for machine-to-machine access and it denied access to our SPOD services. Now a new service (i.e. **CORS service**) introduces an additional layer between the Controllet and any OPEN DATA portal to allow to visualize any dataset when CORS (Cross-Origin Resource Sharing) issues occur.

## Controllet and new datalets:

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Controllet-NewDatalets.png" width="200" height="300">

## Controllet: each datalet provides additional data:
* Datalet Link is the web page with datalet and additional information

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/WebPage-2.png" width="200" height="200">

 * Exporter service allows to customize images sizes for social networks. Select a size preset or input your custom dimensions to share an image post. Follow the recommended image dimensions for your favourite social network.

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Exporter-3.png" width="200" height="500">

 * A dalatet of SPOD: Input your custom dimension 

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Exporter-4.png" width="200" height="200">

## Commentarium room: roles, tags
 * The roles have been introduced (the owner of the shared document and annotators)and the owner of the commentarium can add  new tags 

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium-1.png" width="200" height="200">

 * When a comment is added to the document, tags are available by  typing the “#” character to see all tags

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium-2.png" width="200" height="200">

 * Any user can see each comment with added tag

<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Commentarium-3.png" width="200" height="200">

## Cocreation room: a new User-friendly Interface  
 * Title, description and the avatar for each cocreated room.
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Cocreation-1.jpg" width="200" height="200">

 * In the main menu of the cocreation,  Member  and Info show user friendly  information
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Cocreation-2.png" width="200" height="200">

 * The new User Interface to create  a new room
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Cocreation-3.png" width="200" height="200">

# The Controllet faces up the following CORS violation error
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/CORS-Service.png" width="200" height="200">
<img src="https://github.com/SPOD-Lab/Deployment/blob/master/Images/Corse-2.png" width="200" height="200">

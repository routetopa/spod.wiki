# SPOD "[Vega](https://en.wikipedia.org/wiki/Alpha_Serpentis)" (v. 2.4) 
### (July 05th 2017)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features
1. **Sharing SPOD  on social media , i.e. Facebook, Twitter and Google+**:  SPOD allows to users to share  any data visualization of the daily life activities (i.e., datalets) on Twitter,  Facebook  and Google+. A “Share” button in each datalet will pop up a new window to pre-fill a tweet with a link of a SPOD datalet ,  a post on Facebook  or google plus  with a content embedded  a preview of the datalet.
      * Share on Facebook
      * Share on Twitter 
      * Share on Google+
(Dublin plenary meeting Feedback, May 25th 2017)
2. **Agora  and images**: to each post in a discussion room,  it is possible to upload  an image
      * In a discussion room a new  button allows uploading images
3.  **Controllet: new datalets and enhancements have been introduced**
      * _Timeline_ enables anyone to build visually rich (e.g., images), interactive timelines. 
The data items can take place on a single date, or have a start and end date (a range). You can freely move and zoom in the timeline. 
This visualization allows picking stories with a chronologic narrative, or an evolution of storytelling with pictures.
      * _Media Slider_: a catalogue of media (e.g. images ) with descriptions is available among the SPOD datalets 
4. **Cocreation data room**: A lightweight, high performance web server proxy has been introduced to enhance performance, memory management and to resolve firewall problem (co-creation not working behind a company firewall that prevents ports besides 80 to be used).
Refactor ethersheet server side to improve performance and stability
      * Search of a created data room 
      * Refactoring of a new discussion room
5. **Compatibility with Ortelio’s Ultraclarity engine**: now it is possible to show data coming from a query to the Ortelio Ultraclarity engine. 
      * UltraClarity is indexing the full text of 425 documents (PDF, DOC, etc) published in the following repository  
        (**Prato** Town Council (Italy): http://prato-tet.routetopa.eu 
      * UltraClarity is indexing the full text of 3,280 documents (PDF, DOC, etc) published in the following repositories  (**Netherland**): "https://www.dataplatform.nl/data" and   "https://data.openstate.eu"
      * UltraClarity is indexing the full text of 1,463 documents (PDF, DOC, etc) published in the following repositories (Dublin): "https://data.dublinked.ie/dataset" and "http://vmdatagov01.deri.ie:8080/"
(**Ortelio Feedback**, GitHub Issue #121)

6. Stress/load test for Agora and Cocreation data room 
 (GitHub Issue [#245](https://github.com/routetopa/spod/issues/245))



## Fixed Issues
1. Agora
     * On the right side, in French, UI cuts string (Activer les notifications)  (Issy Feedback, GitHub Issue #250)
     * Double click to open a room (Utrecht Feedback, Github Issue [#266](https://github.com/routetopa/spod/issues/266))
     * Agora: Not clear how the "Sentiment" feature works (Issy Feedback, GitHub Issue [#251](https://github.com/routetopa/spod/issues/251))
     * User graph in Agora with tooltip (GitHub Issue [#263](https://github.com/routetopa/spod/issues/263))
     * Controllet: coordinates in a single field reduce the amount of balloons available (GitHub Issue [#262](https://github.com/routetopa/spod/issues/262))

## Known Bug
Cocreation Data: A problem arises when you want to include special characters such as the _double quote mark in the metadata. 
(GitHub Issue [#281](https://github.com/routetopa/spod/issues/281))


## Attached Release Notes
The Release Notes are available here: [Release Note](xxxxxx)

## **Notes**
 To clear the browser’cache,  more details are available [here](http://www.wikihow.com/Clear-Your-Browser%27s-Cache).  

### How clear browsing data in the cache:

![Clear cache browser](https://github.com/SPOD-Lab/Deployment/blob/master/Images/ClearCacheBrowser-v2.4.png)

## Some screenshots of the main features in “Vega” (v.2.4) follow:
### SPOD shares datalets on social media (e.g., Facebook , Twitter, Google +) 
How share a posting with datalet  on social media, namely Facebook ,Twitter and Google+, respectively, clicking on the right side of each datalet on the social media button:
* Share datalet on Facebook
![Share datalet on Facebook](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPOD-Facebook-v.2.4.png)
* Share datalet on  Twitter
![Share datalet on Facebook](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPOD-Twitter-v.2.4.png)
* A datalet shared in Facebook
![A datalet shared on Facebook](https://github.com/SPOD-Lab/Deployment/blob/master/Images/PostingDataletInFb-v.2.4.png)
![A SPOD post in facebook](https://github.com/SPOD-Lab/Deployment/blob/master/Images/LinkablePageFB-v.2.4.png)
* In Facebook, clicking on the SPOD post a new page explains details about the owner of the posting, where the data visualization is in SPOD (e.g., in What’s new, in Agora)
![SPOD Tour, a first page ](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPOD-Tour-Facebook-Page1.png)
* SPOD Tour visualizes a second page, dragging to the right to discover features of SPOD platform 
![SPOD Tour,a second page](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODTour-Facebook-SecondPage.png)
* On the right side of page, a navigation is available among the pages.  The following page displays interactive datalets. 
![SPOD Tour,a third page](https://github.com/SPOD-Lab/Deployment/blob/master/Images/SPODTour-Facebook-ThirdPage.png)


### New datalets in Controllet
  1. **Timeline**

![Timeline](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Timeline.png)

  2. **Media Slider**: a catalogue of photos with descriptions

![Slideshow_1](https://github.com/SPOD-Lab/Deployment/blob/master/Images/mediaslider-datalet-1.png)

![Slideshow_2](https://github.com/SPOD-Lab/Deployment/blob/master/Images/mediaslider-datalet-2.png)
  
  3.  **Full screen of a datalet**
![Full screen datalet](https://github.com/SPOD-Lab/Deployment/blob/master/Images/datalet-enlarge.png)


### Integrating SPOD with Ultraclarity
In the Controllet, “FROM extended search“  tab  (see 1 in the screenshot ) allows to search a dataset (see 3 in the screenshot) filling in the “search” field (see 2 in the screenshot) 

(1) Dublin repository (e.g, Search = “bike”)
![Dublin repository](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Utraclarity-1.png)
(2) Prato repository (e.g., Search = “Alberi”)
![Prato repository](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Utraclarity-2.png)
(3) Dataplatform repository (e.g., Search = “Openbare Verlichting Dordrecht”)
![Dataplatform repository](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Utraclarity-3.png)

### A new user interface  of discussion room in Cocreation data room
![Discussion in Cocreation data](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CocreationDiscussion.PNG)

### Agora: Uploading images
In each discussion room, a new button allows to upload photos 
![Uploading images](https://github.com/SPOD-Lab/Deployment/blob/master/Images/UploadImageAgora-1400.png)

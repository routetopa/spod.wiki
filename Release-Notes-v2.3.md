# SPOD "[Unukalhai](https://en.wikipedia.org/wiki/Alpha_Serpentis)" (v. 2.3) 
### (May 03th 2017)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features

1. **Agora and public rooms**: Improvements in discussion room:
     * Mentions in the discussion room: Typing @ symbol, followed by a username, will notify the person so that she/he can 
     access and read the comment

   (Issy Feedback, GitHub Issue [#29](https://github.com/routetopa/spod/issues/#29)
2. **Cocreation data room**: A very improved cocreation data room that now allows notification activity for new messages in discussion room and for a new created room:
     * Configure e-mail notification for Administrator: the administrator  will be notified for each new cocreated room in 
 SPOD and activities in the discussion room in Cocreation data room.
     * Configure e-mail notification for users (e.g., Immediately, Every day and Every month): each user will be notified  
      when a new message is added in the discussion room 

      (Issy Feedback, GitHub Issue [#233](https://github.com/routetopa/spod/issues/#233)
3. **Datalet with data grouping**: Datalets (only with “large” datasets) now introduce a slider to allow the user to filter in/out and zooming. Grouping is activated when there are many data points in the chart and it increases performance it makes it easier to spot trends in a chart.

(Prato Feedback, GitHub Issue [#249](https://github.com/routetopa/spod/issues/#249)) 
     * Cocreation data room in Admin dashboard:
     * Private cocreated rooms are now visible only for the administrator of the SPOD platform

## Minor features
* Updated Quick helper  
(Issy Feedback, GitHub Issue [#235](https://github.com/routetopa/spod/issues/#235))
* Updated [Administrator Guide](https://github.com/SPOD-Lab/Deployment/blob/master/Manuals/AdministratorGuide_20170503_v2.3.pdf) and [User Guide](https://github.com/SPOD-Lab/Deployment/blob/master/Manuals/TestingManual_20170502_v2.3_en.pdf). 

## Fixed Issues
* Layout of the new Agora room is taking too space in vertical (GitHub #243)
* Notification from Agora: not to the commenter (GitHub Issue [#240](https://github.com/routetopa/spod/issues/#240)


## Attached Release Notes
The Release Notes are available here: [Release Note](https://github.com/SPOD-Lab/Deployment/blob/master/ReleaseNotes/SPOD_Tabit_ReleaseNotes-20170410.pdf)

## Some screenshots of the main features in “Tabit” (v.2.2) follow:
### Agora
*  **Mentions in the discussion room**: Typing @ symbol, followed by a username, will notify the person so that she/he can access and read the comment. 
![Mentions in discussion room](https://github.com/SPOD-Lab/Deployment/blob/master/Images/AgoraMentions_v2.3.png) 

### Large datasets in Datalets: 
* Datalets introduce slider to allow the user to filter in/out  and zooming with large datasets. 
![Large dataset](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Largedatalets_v2.3.png)

![Large dataset: slider](https://github.com/SPOD-Lab/Deployment/blob/master/Images/Largedatalets-2_v2.3.png)

### Notification in Cocreation:
A new feature allows notification activity for new messages in discussion room and for a new created room:
* Configure e-mail notification for Administrator: the administrator will be notified for each new cocreated room in SPOD and activities in the discussion room in Cocreation data room
![Notification for admin](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CocreationNotifications_1_v2.3.png)
* Configure e-mail notification for users (e.g., Immediately, Every day and Every month)

![Notification for user](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CocreationNotifications_2_v2.3.png)

### Cocreation data room in Admin dashboard
* Private cocreated rooms are visible for the administrator of the SPOD platform
![Admin dashboard in Cocreationdata room](https://github.com/SPOD-Lab/Deployment/blob/master/Images/CocreationAdminDashboard_v2.3.png)
# SPOD "[Regulus](https://en.wikipedia.org/wiki/Regulus)" (v. 1.12) 
### (December xxth 2016)

The Social Platform for Open Data (SPOD) allows easy discussions, effective co-creation and smooth social interactions around Open Data. 
It will not have any significant feature but only minor bug fixing and importing SPOD source code to GitHub.

***
## Major features

1. **Event**: An event in SPOD can be planned only by the user with assigned “Events” user role. Any user can see upcoming and past events, invitations to the events.
Other available features are:
A datalet (a new datalet or select a datalet from private space (i.e., My space page)) can be embedded in the description of the event
    * Add link to google maps at a particular location with a marker on a particular point (for example, location of the event).
    (Towards Beta version of SPOD, [#156](https://github.com/routetopa/spod/issues/156))
2. **Activity notification for Cocreation room**: 
    * Only administrators receive e-mail notification when a new  data room will be created
    * Each user in SPOD can receive notify of comments in Cocreation data room, with increasingly sparse notifications. If you care for this kind of things, the frequency of notifications follows Fibonacci series: after (13, 21, 34, 55, 89, 144, 233, 377 610,987, 1597, 2584, 4181, 6765) messages, a notification is sent.  
    (Prato Feedback, December 2016 [#154](https://github.com/routetopa/spod/issues/154))
3. **User Mass Mailing**: In admin area, an administrator can send emails to several users at once.  Some features:
    * Email format - allows to choose “plain text” or “HTML” format. Note that the actions menu of Email body block changes depending on selected format.
   * User roles- allows to send email to users with certain User Role.
   * Subject - subject of the email.
   * Email body - body of the email.

## Fixed bugs
* **Cocreation knowledge**: white spaces appear between the texts in IDEAS, OUTECOME pages
   (Den Haag demo session Feedback, November 23 2016, [#169] (https://github.com/routetopa/spod/issues/169)
* Controllet:  not working the "show last" version of the "FROM COCREATED " tab
  (Unisa feedback, [#168] )
* My Space page not allows to add nothing (i.e: datalet, link etc.)
  (Issy Feedback, December 14, 2016, [#166] (https://github.com/routetopa/spod/issues/166))
* Activity notification doesn't send e-mail
  (Prato Feedback, December 2016 [#164] (https://github.com/routetopa/spod/issues/164))
* Controllet: first step  is not aligned on TET-Prato provider
  (Prato Feedback, December 2016 [#163] (https://github.com/routetopa/spod/issues/163))
 * My space: problems uploading an excel file
  (Issy Feedback, December 14, 2016, [#167] (https://github.com/routetopa/spod/issues/167))


## Note
SPOD 1.12 requires:
 * To clear the browser’cache ,  more details are available at http://www.wikihow.com/Clear-Your-Browser%27s-Cache.  
 * Delete each datalet created with previous versions in the “My space”. 


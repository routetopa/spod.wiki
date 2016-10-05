# Our architecture has to achieve two goals:
 * discussion based on social interaction.
 * visualization of Open Data in Web page:
   * efficient;
   * dynamic and interactive;
   * scalable.

# Development lines:
 * social tools for Open Data discussion;
 * tools for Open Data visualization.

**Social tools for Open Data discussion**

One of the guidelines to long-term success of ICT is _“Reuse rather than reinvent”_ and we adopt as project _“mantra"_. So, we choose to integrate existing platform to achieve our goals. As starting point for our social tools we selected **Oxwall** a Free and Open Source Software (FOSS) project that provides all the standard social features.

# OXWALL

Oxwall is a free and Open Source Software (FOSS) written in PHP based on MVC design pattern. It is
created to power online social networks and community-enabled websites for various purposes. Oxwall project
is developed and curated by Oxwall Foundation. Oxwall provides all the classical mechanism of social networks.
It gives friendship mechanism, allows post or image comments, group or event creation/joining.
Oxwall is written in PHP use MySql for data persistence, it exploits Smarty PHP template Engine for view layer
and Javascript/JQuery for client side page manipulation. Oxwall architecture is plugin-based. It has few core plugin
that handle base platform functionalities (user management, platform management, access
management) the other functionalities are provided by plugins. 

**Oxwall main features**

 * Social network base mechanisms
  * Friendships, post, like, comments, etc.
 * Dashboard
  * shows all the user friend activity (posts/likes/photos) by date.
 * Main
  * shows all the platform event (posts/likes/photos/events etc.) even for not related users.
 * Forums
 * Groups
  * allows to create a small community inside the platform based on common interests/topics.
 * Blogs
 * Events

**Oxwall MVC model**

Oxwall architecture follow the Model View Controller and Front Controller design patterns, as explained in the figure below.

<div align="center"><img src="https://github.com/routetopa/spod/blob/master/images/oxwall_mvc_model.png" width="550"></div>

**Oxwall Plugins**
O


  
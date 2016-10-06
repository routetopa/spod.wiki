#### The overall architecture

The SPOD platform architecture has multiple decoupled and modular components that communicate together. The architecture is based on mainstream, open source and modular technologies to guarantee interoperability with other external systems. The overall architecture is distributed, as the load of different tasks is taken by different servers/components, both server-side and client-side (e.g., the client-side visualization of data), thereby achieving the important non-functional requirement of Performance Efficiency.
SPOD is a Social Platform for Open data, so its primary requirement is the retrieval of data from Open data Providers. Therefore, SPOD interoperates with TET, any CKAN based platform, UltraClarity and OpenDataSoft. In addition, SPOD can retrieve open data from other existing third party data providers that use restful API. Hence, the interoperability with data provider platforms has based on Web 2.0 mainstream technologies; in this way, SPOD can retrieve the open data to use within the social discussions. For instance, the user can create visualizations from the data available in the open data provider and use them to support its argumentation. SPOD has a set of associated data providers and it is extensible to easily add and integrate additional data providers. The platform administrator, using the administration pages, can add another data provider and make it available to end-users. In addition, in order to maximize the flexibility, during the creation of a data visualization, any user can copy and paste the data URL from any other external open data Provider as well as post directly the link or content on SPOD.

<div align="center"><img src="https://github.com/routetopa/spod/blob/master/images/spod_overall_architecture.png" width="550"></div>

The architecture has a ROUTE-TO-PA Authentication Server (RAS), which acts as OpenID Authentication Provider and administration tool to manage users’ accounts. In accessing to the ROUTE-TO-PA platforms, users must seamless switch between SPOD and TET features in a user-friendly way. Therefore, a user must access to SPOD and TET, and any other feature federated system, with a unique username and password credential. In order to provide this, the architecture has a ROUTE-TO-PA Authentication Server (RAS) based on the OpenID protocol. Any time a user logs in SPOD or TET, his/her browser redirects to the authentication provider log in page. All the authentication server pages have a consistent Graphical User Interface (GUI) with SPOD and TET, indeed they have been specifically designed within the ROUTE-TO-PA project and it is based and compliant with the material design. In this way, TET, SPOD and authentication look and feel is the same, and the switching among their pages is seamless. The overall architecture has a specific server for the authentication and the entire platform has deployed with a dedicated authentication server. In order to support the authentication through OpenID, SPOD team developer designed a new Oxwall plug-in that supports OpenID. SPOD can be deployed without the activation of the OpenID plug-in so it works without a dedicated authentication server and uses the existing Oxwall registration, log in pages and user accounts management.
The introduction of a ROUTE-TO-PA Authentication Server allows the interoperability of other systems with the ROUTE-TO-PA platforms, following the non-functional requirement of Interoperability. Both SPOD and TET can provide specific services and data to external systems in form of Restful API. Therefore, not only SPOD interoperates with existing data providers, but also itself can provides services to other platforms. Any other external system can authenticate to RAS and interact with SPOD through the restful API services. For instance, based on this architecture, the platform can provide a social widget to embed within any web site to easily share open data, add the content in the own private room or participate in a discussion. In a federated  architecture, after the authentication the federated system can invoke a restful API service to perform an action on SPOD (e.g., post of content on SPOD, etc.).
SPOD enables the social collaboration around open data; in particular, it aims to support the collaboration around visualization of open data, allowing their creation, sharing, change and comment. The SPOD architecture provides the visualizations and their services through the DatalEt-Ecosystem Provider (briefly DEEP). DEEP is a repository of visualization web-components to use within SPOD and within any other web site or system that needs to visualise data. DEEP component is the point in the architecture to provide statistics on the visualizations within the ROUTE-TO-PA platform.
The overall architecture is also useful to envision a “federation” of ROUTE-TO-PA systems. Several “federated” SPODs and TETs or other institutional systems can access to the ROUTE-TO-PA Authentication Server and share the same ID.
The SPOD architecture is modular and scalable. For instance, the DEEP component can be replicated and distribute around the world to improve performances and serve visualizations to end-users with high availability. Of course, multiple architecture instances can be deployed in different places.
Our distributed architecture, in general, follows the non-functional requirement of “Replaceability”, as each single component can be substituted with another specific one with the same interface (like a different dataset provider, or another Authentication server with OpenID).

#### Our architecture has to achieve two goals:
 * discussion based on social interaction.
 * visualization of Open Data in Web page:
   * efficient;
   * dynamic and interactive;
   * scalable.

#### Development lines:
 * social tools for Open Data discussion;
 * tools for Open Data visualization.

#### Social tools for Open Data discussion

One of the guidelines to long-term success of ICT is _“Reuse rather than reinvent”_ and we adopt as project _“mantra"_. So, we choose to integrate existing platform to achieve our goals. As starting point for our social tools we selected **Oxwall** a Free and Open Source Software (FOSS) project that provides all the standard social features.

#### Tools for Open Data visualization

Data visualization is a relevant aspect to display Open data and SPOD platform needs clear, effective, interactive
ways to be able to explain the data correctly and that makes it all the more important to choose the right kind
of charting library and application frameworks that best matches the needs of SPOD. 

  
## Overview
Contoso Riders website allows users to add the new Ride/Event information and view the existing Ride/Event information, Users can also Chat with online Riders through WindowsLive messenger etc..

![](https://cdn.slenderstudios.com/img/pout/prj-tafiti-archive/contoso-riders/ContosoRiders_Home.png) ![](https://cdn.slenderstudios.com/img/pout/prj-tafiti-archive/contoso-riders/ContosoRiders_UpdateProfile.png) ![](https://cdn.slenderstudios.com/img/pout/prj-tafiti-archive/contoso-riders/ContosoRiders_RideInfo.png) ![](https://cdn.slenderstudios.com/img/pout/prj-tafiti-archive/contoso-riders/ContosoRiders_AddEvent.png)

## What technologies does Contoso Riders use?
The following technologies have been used in the Contoso Riders
* ~~[Silverlight Streaming](http://silverlight.live.com/)~~
     - _Archived:_ [https://web.archive.org/web/20101103050420/http://silverlight.live.com/](https://web.archive.org/web/20101103050420/http://silverlight.live.com/)
* ~~[Windows Live™ ID Web Authentication](http://dev.live.com/liveid)~~
     - _Archived:_ [https://web.archive.org/web/20101103050420/http://dev.live.com/liveid](https://web.archive.org/web/20101103050420/http://dev.live.com/liveid)
* ~~[Windows Live Spaces](http://dev.live.com/spaces/)~~
     - _Archived:_ [https://web.archive.org/web/20101103050420/http://dev.live.com/spaces/](https://web.archive.org/web/20101103050420/http://dev.live.com/spaces/)
* ~~[Virtual Earth](http://dev.live.com/virtualearth)~~
     - _Archived:_ [https://web.archive.org/web/20101103050420/http://dev.live.com/virtualearth](https://web.archive.org/web/20101103050420/http://dev.live.com/virtualearth)
* Windows Live Messenger IM Control
* ~~[AjaxControlToolkit](http://www.codeplex.com/ajaxcontroltoolkit)~~
     - _Archived:_ [https://web.archive.org/web/20101103050420/http://www.codeplex.com/ajaxcontroltoolkit](https://web.archive.org/web/20101103050420/http://www.codeplex.com/AtlasControlToolkit)
     - _Updated Repository:_ [https://github.com/DevExpress/AjaxControlToolkit](https://github.com/DevExpress/AjaxControlToolkit)
* SQL EXPRESS 2008
* IIS
* HTML / JavaScript / CSS

## Notes for Developers
All of the data for this sample comes from Windows Live Services, specifically, Spaces, Virtual Earth and Silverlight Streaming. The web.config supplied with this site contains a number of application settings that allow you to configure the sources of this data. It is recommended that you become familiar with the code base before attempting to modify these values.

Some of the Windows Live services used in this sample are protected by a LiveID, the credentials of which are not published and the data are therefore, readonly. To modify the displayed data on the site requires 3 key items:
* Windows Live ID with Space - (see http://login.live.com) This LiveID will be used to administer the site and update the secret word in the Email publishing in your space option page.
* A new Space, attached to the LiveID, that will act as the main administration source. The Space needs to be configured to replicate the configuration of the Space used here(contosobicycleclubv3.spaces.live.com).
* Get Silverlight Streaming Service Account from ~~http://silverlight.live.com~~ using the above Live ID
* Register an Application from ~~https://msm.live.com/app/default.aspx~~
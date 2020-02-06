# OneGeology Technical Implementation Group Online Meeting 6th February 2020

Online meeting held using GoToMeeting 6th February 2020 from 10:00 UTC

### Accepted / Tentative
(will delete but for checking we have everyone on the call before starting...)

* Thomas Lindberg (SGU)
* Edd Lewis (BGS)
* James Passmore (BGS)
* Marcus Sen (BGS)
* Mesfin Wubeshet Gebremichael (SEAMIC)
* kiji (email-id) (VSEGEI)
* Frands Schjoth (GEUS)
* Aurete Pereira (LNEG)
* Nicolas Mauroy (BRGM)
* Urszula Stepien (PGI)
* Eric Boisvert (NRCan/RNCan)

### Present
* Frands Schjoth (GEUS)
* Edd Lewis (BGS)
* James Passmore (BGS)
* Marcus Sen (BGS)
* Evgeniy Kovalenko (VSEGEI)
* Nicolas Mauroy (BRGM)
* Urszula Stepien (PGI)


### Apologies

* Ollie Raymond (GA)
* Hiran Dias (CPRM)
* Jouni Vuollo (GTK)
* Tim Duffy (BGS)
* Carlo Cipolloni (ISPRA)
* Rob van Ede (TNO)
* Juha Strengell (GTK)
* Lars Kristian Stolen (SGU)
* zulkiflee (email-id) (JMG)

### Agenda

* Handling Issues

Teletig in Nov, working through issues log
decided not best way forward
Not going through existing issues
current practice any issue/bug etc can be requested via forge

Nic looked into migration of issues from Forge to GitHub, not a success.

James & Nic to clean issues in Forge and do Manual migration to GitHub. 

But from now all new tickets in GitHub...TIG agree

-Side question, portal dev internal at BGRM moving to GitLab. Once Open Source questions answered, will migrate to GitHub.  

* Changelog

To be implemented in GitHub going forward. Recognise issue currently as issues corrected in Dev version and not in prod version and no record of this. 

Also require thought on versioning of poetal releases. 

* Validation
Talk about building a tool to easily allow users to test their services. 
BGRM to ask internally 
OGC site test tools
Schematron test possible

    * should DataURL/MetadataURL requirement be enforced?
MetadataURL to WxS spec should point to iso record
DataURL to point to any data

Some services have none, some are miss attributed. 

Current profile services shall https://onegeology.github.io/documentation/providingdata.html#metadataurl-optional 

BRGM to look at validator requirments/options.  

* Ideas for geographical region hierarchy (that don't fit the UN regions)
recap - as soon as service providors must say region/continent. Japan recently added service with covered multiple regions/continents. 

New services
Americas> 
Older> Nortern America

Should users just put lowest level and portal defines upper level. 

Seas - no registries

What should do for areas which don't fit? 
- use registry system - http://www.marineregions.org/eezmapper.php
- allow to make up anything

Incorporate in validation tool (Schema/Profile/Geographic)

Action think on issues, comment back to Git. 

Also issue of UN lists changing

* Ready for IGC 36
Reprotrayal working
Artic GTK ERML services working
Documentation up to date for portrayal/statistic

* Next Face to Face
Voted to happen at IGC36, room booking pending, date/time not confirmed
CGI/IUGS meeting is happening
Certificates for pricipal members
OOP meeting for directors

BRGM suggest next F2F in June/July somewhere else. TBA 

Formal decision no TIG at IGC36

* Requests for assistance

Use of StackExchange with OneGeology tag - not supported currently
GitHub issues to be created when appropriate for often asked question. Can direct to answers on Stack exchange of course. 


* AOB

BGRM to Change basemaps
OSM Live/OSM Terrane/Bing Aerial

Urszula issue with Polish services - to be in contact via email directly. 

* Next meeting 

In 3 months/F2F

### Quick Links

* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Documentation](https://onegeology.github.io/documentation/)
* [Forge](https://forge.brgm.fr/)
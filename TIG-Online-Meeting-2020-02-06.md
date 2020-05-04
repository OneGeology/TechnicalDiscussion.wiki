# OneGeology Technical Implementation Group Online Meeting 6th February 2020

Online meeting held using GoToMeeting 6th February 2020 from 10:00 UTC

## Present
* Frands Schjoth (GEUS)
* Edd Lewis (BGS)
* James Passmore (BGS)
* Marcus Sen (BGS)
* Evgeniy Kovalenko (VSEGEI)
* Nicolas Mauroy (BRGM)
* Urszula Stepien (PGI)

## Apologies
* Ollie Raymond (GA)
* Hiran Dias (CPRM)
* Jouni Vuollo (GTK)
* Tim Duffy (BGS)
* Carlo Cipolloni (ISPRA)
* Rob van Ede (TNO)
* Juha Strengell (GTK)
* Lars Kristian Stolen (SGU)
* zulkiflee (email-id) (JMG)
* Eric Boisvert (NRCan/RNCan)

## Agenda

### Handling Issues

Teletig in Nov, working through issues log
decided not best way forward
Not going through existing issues
current practice any issue/bug etc can be requested via forge

Nic looked into migration of issues from Forge to GitHub, not a success.

James & Nic to clean issues in Forge and do Manual migration to GitHub. 

But from now all new tickets in GitHub... TIG agree

All issues (catalogue/portal...) to be added to: https://github.com/OneGeology/OneGeology_Portal/issues

-Side question, portal dev internal at BGRM moving to GitLab. Once Open Source questions answered, will migrate to GitHub.  

### Changelog

To be implemented in GitHub going forward. Recognise issue currently as issues corrected in Dev version and not in prod version and no record of this. 

Also require thought on versioning of portal releases. 

### Validation
Talk about building a tool (or tools) to easily allow service providers to test their services.  Aids too the help-desk team, who have a role of validating services prior to them being registered.  An issue here is the profile is complicated because it attempts to address services of multiple quality/ with multiple requirements and this has lead interpretation of what's required.

* BRGM to look at validator requirements/options 
* OGC Compliance Interoperability and Testing Evaluation (CITE) test tools
* Schematron test possible
* Create issue on GitHub to discuss options (https://github.com/OneGeology/TechnicalDiscussion/issues/13)

Should DataURL/MetadataURL requirement be enforced? 

Some services have none, some are misattributed. 

This appears to be a case in point for the validation issue.  The documentation for the current profile services https://onegeology.github.io/documentation/providingdata.html#metadataurl-optional has.

> MetadataURL (optional)
>
> /WMS_Capabilities/Capability/Layer/Layer/MetadataURL (1.3.0)
>
> You should supply one or more on-line resources offering detailed, standardized (either as “FGDC:1998” or “ISO > 19115:2003”) metadata about the layer data. If your metadata is not available in either of these standards you MUST instead > use a DataURL.

and https://onegeology.github.io/documentation/providingdata.html#dataurl-optional

> DataURL (optional)
> 
> /WMS_Capabilities/Capability/Layer/Layer/DataURL (1.3.0)
> 
> This may be used to provide further information about all the digital data offered by the data provider, though it is > primarily used to provide a link to non-standards compliant metadata for the layer in question.

Also we have the accreditation rating system: http://www.onegeology.org/technical_progress/accreditationForm.cfm which gives ratings according to richness of data and metadata (for service and data).

MS interpretation has been that a service must have either a MetadataURL or a DataURL

JP interpretation has been that a service doesn't need either.

The requirements for what is documented at each URL is not in question; MetadataURL to WxS spec should point to a ISO/FDGC record, the DataURL to point to any other data.

* To discuss and change documentation accordingly

Ideas for geographical region hierarchy (that don't fit the UN regions)?

As was discussed in the last Face-to-Face (and indeed a decision was made as below), at the moment service providers must provide a number of cataloguing keywords to describe the region of the data provided, based on the UN list of regions.  There is an issue of the UN list changing over time, but older services not re-registering new metadata, so we get for example:

> New services: Americas > Northern America > Canada
> 
> Older services: Northern America > Canada

**ACTION NM: change portal to ignore the parent geographic areas for services and maintain
hierarchy in Portal itself. Created Forge issue 23877.**

The main issue for discussion here is what should happen for areas which don't fit? 

For example Japan recently added service with covered multiple regions/continents.

For sea areas we could use existing registries like: http://www.marineregions.org/eezmapper.php

What should to do for areas which don't fit? 
- use registry system - 
- allow to make up anything

Need for guidance perhaps incorporate in validation tool (Schema/Profile/Geographic)

* Action think on issues, comment back to GitHub 

### Ready for IGC36

* Re-portrayal working
* Arctic GTK ERML services working
* Documentation up to date for portrayal/statistic

### Next Face to Face

JP reported that the TIG members voted for the next F2F to happen at IGC36, a request for a room to have was made through the formal IGC36 booking system, but to date, no information has been received, either to say the booking had been accepted, or if accepted where and when and whether there was any teleconference facility.

NM said he would attend IGC36 if there was a TIG F2F, but would need to know the date ASAP, and thought likely to be costly as flights and hotels are filling up...

JP is not staying in a hotel with conference facilities.

**Formal decision no TIG at IGC36**

BRGM suggest next F2F in June/July somewhere else. TBA 

### Requests for assistance

Use of [GIS StackExchange](https://gis.stackexchange.com/) with OneGeology tag - not supported currently

GitHub issues to be created when appropriate for often asked question. Can direct to answers on Stack exchange of course. 


### AOB

BGRM to Change basemaps
OSM Live/OSM Terrane/Bing Aerial
Release of portal code base - BRGM checking on IP conflict

Urszula issue with Polish services - to be in contact via email directly. 

### Next meeting 

In 3 months/F2F

### Quick Links

* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Documentation](https://onegeology.github.io/documentation/)
* [Forge](https://forge.brgm.fr/)
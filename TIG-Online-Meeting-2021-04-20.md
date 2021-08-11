# OneGeology Technical Implementation Group Online Meeting ~ Tuesday 20th April 2021

11:00 - 13:00 GMT

|Region|City|Zone|Meeting|
|------|----|----|-------|
|Australia|Canberra|AEST|21:00-23:00|
|Brazil|Rio de Janeiro|BRT|08:00-10:00|
|Canada|Ottawa|EDT|07:00-09:00|
|Finland|Rovaniemi (use Helsinki)|EEST|14:00-16:00|
|France|Orleans|CEST|13:00-15:00|
|Ireland|Dublin|IST|12:00-14:00|
|Japan|Tsukuba (use Tokyo)|JST|20:00-22:00|
|Korea|Daejeon (use Seoul)|KST|20:00-22:00|
|Netherlands|(use Amsterdam)|CEST|13:00-15:00|
|Portugal|(use Lisbon)|WEST|12:00-14:00|
|Russia|Saint Petersburg|MSK|14:00-16:00|
|Sweden|Uppsala|CEST|13:00-15:00|
|UK|Nottingham|BST|12:00-14:00|
|USA|Reston|EDT|07:00-09:00|

## Invited
81 technical contacts from the OneGeology administrative database (as of 17/04/2021)

## Present / Accepted
* Yvonne Marfoa Anokwa (YA) ~ Ghana Geological Survey Authority (GGSA) (Yes)
* Eric Boisvert (EB) ~ Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan) (Yes)
* Carlo Cipolloni (CC) ~ Istituto Superiore per la Protezione e la Ricerca Ambientale (ISPRA) (Part)
* Sverre Iversen (SI) ~ Geological Survey of Norway (NGU) (Yes)
* Héryk Julien (HJ), Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan) (Yes)
* Eveniy Kavalenko (Eugene Kovalenko) (EK) ~ A P Karpinskey Russian Geological Research Institute (VSEGEI) (Yes)
* Arto Karttunen (AK) ~ Geological Survey of Finland (GTK) (Yes)
* Katarzyna Jóźwik (KJ) ~ Polish Geological Institute - National Research Institute (PGI) (Yes)
* Edd Lewis (EL) ~ British Geological Survey (BGS) (Yes)
* Carlos Mota (CM) ~ Serviço Geológico do Brasil (CRPM) (Yes)
* Nicolas Mauroy (NM) ~ Bureau de recherches géologiques et minières (BRGM) (Yes)
* James Passmore (JP) ~ British Geological Survey (BGS) (Yes)
* Julio Pinho (JPI) ~ Serviço Geológico do Brasil (CRPM) (Yes)
* Svea Rautenberg (SR) ~ British Geological Survey (BGS) (Yes)
* Magda Roos (MR) ~ Council for Geoscience (CGS) (Part)
* Frands Schjøth (FS) ~ Geological Survey of Denmark and Greenland (GEUS) (Yes)
* Marcus Sen (MS) ~ British Geological Survey (BGS) (Yes)
* Urszula Stepien (US) ~ Polish Geological Institute - National Research Institute (PGI) (Yes)
* Shinji Takarada (ST) ~ Research Institute of Earthquake and Volcano Geology (GSJ) (Yes)
* Franck Theeten (FT) ~ Royal Museum for Central Africa (RMCA) (Yes)
* JongGyu Han (JH) ~ KIGAM (added in meeting)
* Jenna Shelton (JS) ~ USGS NCGMP (added in meeting)
* Mesfin Gebremichael (MG) ~ African Minerals and Geoscience Centre (Part)
* Kristine Asch (KA) ~ BGR (at end)

## Apologies / Declined
* John Brock ~ United States Geological Survey (USGS)
* Rob van Ede ~ Geological Survey of the Netherlands (TNO)
* Bjørn Ove Grøtan ~ Geological Survey of Norway (NGU)
* Lidia Quental (LQ) ~ Geological Survey of Portugal (LNEG)
* Jouni Vuollo ~ Geological Survey of Finland (GTK)

## Agenda
### Minutes of last meeting
Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2021-01-18

### Matters arising
#### Carried over
* Issues Migration: JP and NM to do a second pass.

    * In progress, still updating. Some issues have been closed. NM will carry on.

* Portal: BRGM to look at validator requirements/options / https://github.com/OneGeology/TechnicalDiscussion/issues/13

    * BRGM have put an initial demo on staging platform at https://onegeology.brgm-rec.fr/mapClient. There is a new tab called WMS validator which lists some rule evaluations for supplied URL. BGS have also been developing one internally. Need to look at both and decide best way forward. Will review after meeting and get comments on staging server version before moving to production portal.

* Portal: NM: change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. / https://github.com/OneGeology/TechnicalDiscussion/issues/33

    * In progress. Not ready to change instructions for adding geographic keywords in documentation yet. Discussed what sources of authority (ISO / UN) should be used for list of areas.

* Portal Statistics: NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour

    * In progress with Google Analytics version below.

* Portal Statistics: NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs.

    * In progress. Comparing results with existing tool. Some discussion of browsers blocking client-side code vs using server-side analytics.

* AOB: JP to get new help-desk member to contact Magda Roos (South Africa not Brazil as mentioned in meeting) to assist with ESRI service configuration.

    * Contact has been made but needs further follow-up. Confirmed they have MapServer services. They also have some new layers to add.

#### Last meeting
* Technical updates: Review of portal code prior to release (BGS and BRGM to liaise)

    * Code has now been received by BGS, now need to do review.

* Issues: NM will review SLD issues

    * Some have been resolved, others underway.

* Issues: JP and NM to discuss how to prioritise reported issues as part of their review of issues task

    * Not done yet. NM has added a "fixed in staging" label to issues to flag which should be ready to move to production platform.

* Issues: Automatic layers, NM to have a first stab at writing document to say which layers will automatically show

    * Some layers are automatically shown (with automatic layers display option) depending on which part of the world you are looking at. We want to make the selection of these automatic layers transparent by documenting which have been chosen. Not ready yet.

* Requests for assistance: FS will start on trying to register a single service by contacting onegeologyhelp

    * To be done.

* Requests for assistance: JP to look at documentation to better highlight SLDs in new cookbook.

    * To be done. Example SLDs have been added to https://github.com/OneGeology/styles as well as referred to from cookbook. PGI still need to test.

### Technical updates and progress reports
* Digital Twins 
    * Workshop  took place on 11 Feb 2021, 46 delegates, Presentations had been given by TNO, ANDRA (French national radioactive waste management agency) and AARNet (Australia’s Academic and Research Network)

    * Agenda: http://www.onegeology.org/docs/workshops/OneGeology-Digital-Twin-Workshop-agenda.pdf
    * Notes: http://www.onegeology.org/docs/workshops/OneGeology-Digital-Twin-Workshop.pdf

    * The main conclusion from the day was that OneGeology should indeed be involved in Digital Twins, and that this  message should be fed back to the OneGeology Strategic Steering Committee (OSSC) at their next meeting.

* Admin and help updates
    * JP reports no progress with MapProxy, OneGeology website is being revamped but nothing to show at the moment (No updates)
    * JP reported the following activities 
        * Contact has been made with those registering details to provide data, from organizations in Tunisia, Germany, Turkey, France, Algeria, India.
        * A request was made by Brazil to look at getting new services up. This is being used as a training exercise with our new BGS help desk member
        * Meeting with South Africa was held to discuss getting the South Africa, Botswana, Mozambique and SADC data and services back online (migrating from mapserver to ArcGIS).
        * Request received from a commercial educator on how to use services (Geofieldwork Ltd provides high quality, residential fieldwork for GCSE, iGCSE, A Level, IBDP and Scottish Higher Level Geography and Geology in the UK and Spain. )
        * Links to geology content supplied by members of public have been added to the web site
        * Replied to requests for Greek data from 'Laboratory of Forest Management and Economics Institute of Mediterranean and Forest Ecosystems Hellenic Agricultural Organization'
        * There have been requests for global soil data. JP suggested members consider if access to soils data should be provided
        * Requests have been received for data download and data use from a Chinese researcher
      * BGS had two developers working to create a Python API to the internal management database, with HTML/JavaScript front end, to help Admin better manage requests by new potential members wishing to be involved in OneGeology. Previously, data was viewed in a static form page which made it difficult to manage responses.


* Portal updates

    * New version has been released. Changes documented at https://github.com/OneGeology/OneGeology_Portal/wiki/Changelogs. Highlights include directly finding WFS services and portraying them based on values of feature properties (for simple features). Will look at listing WFS directly in list of layers next. Automatically queries service to get possible values. Need to add to documentation. Can now construct shareable URL to display particular layer. New "Open Topo Map" base map added.

* Mobile app (report and demo?)

    * EL demoed a mobile friendly portal using TerriaMap library. Not yet available externally but will do and will put code on GitHub. JH noted TerriaMap used also in KIGAM.

### Issues
* SLD Issues (https://github.com/OneGeology/TechnicalDiscussion/labels/SLD%20and%20portrayal)
* Regression (https://github.com/OneGeology/TechnicalDiscussion/labels/regression)

    * Didn't go through the individual issues during meeting.

### Adding support for OGC API services
Request by Eric Boisvert (NRCan/RNCan)

EB discussed the work GeoSciML working group is doing to think about a GeoJSON encoding. (https://github.com/opengeospatial/GeoSciML/tree/master/geojson). Modern OGC APIs don't absolutely require JSON encoding but it is generally expected. Focussing on GeoSciML-Lite first, some issues to resolve. Does OneGeology have any views on requirements for this or future GeoSciML-Basic encodings. Can OneGeology members review the above link and comment.

Shouldn't be too difficult for service providers to provide OGC API services (e.g. GeoServer can do this already) but it could be significant work to make Portal use these services?

Discussed having a workshop to resolve these issues.

### Requests for assistance
#### GeoServer Templating plugin
We (BRGM) are launching another dev cycle with GeoSolutions to enrich GeoServer feature templating (1) module with XML aspects. The goal is to be able to do what we currently do with the app-schema module just by feeding a XML template in the feature templating module. 

To share thoughts and, if you can free some time on the topic, test, push new needs/corner cases we may have forgotten so that the output of this work is useful to everyone.

The rationale behind the app-schema module has been ‘abstracted’ so that GeoServer can connect to any relational data source without the need to provide an explicit mapping to a given application schema -> SMART data-loader module (2)

Then, feature templating module allows in a “WYSIWYG” approach to specify the payload we want as an output.  This works already well on JSON-LD and GeoJSON. The idea now is to allow to the templating module to configure which GML we want; and also deal with HTML output which is broken in GeoServer when not exposing GeoServer “SimpleFeature”. Of course without losing the querying capacities (is not ‘just’ an XSLT on an output flow, it works both ways) and also the schema validation part should also work.

[Feature templating](https://docs.geoserver.org/stable/en/user/community/features-templating/index.html)

[SMART DataLoader](https://docs.geoserver.org/stable/en/user/community/smart-data-loader/index.html)

[A EU webinar that was held by Geosolutions and DataCove on both those topics](https://joinup.ec.europa.eu/collection/elise-european-location-interoperability-solutions-e-government/event/elise-workshop-smart-data-loader-and-templating-geoserver)

This looks like it should replace current app-schema GeoServer plugin which we currently document for OneGeology. OneGeology needs to participate to ensure that this works for us. If anyone is interested in evaluating this JP can put you in touch with the relevant people.

### AOB

### Date of next meeting
July/August online?
Next meeting will be [12th August 2021](https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2021-08-12)

## Actions

1. NM to progress issues migration
(https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue+label%3Amigrated)
1. NM to change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. 
(https://github.com/OneGeology/TechnicalDiscussion/issues/33)
1. NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour
1. NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs.
1. BGS to review portal code prior to release
1. NM to review SLD issues
1. JP and NM to discuss how to prioritise reported issues as part of their review of issues task
1. NM to have a first stab at writing document to say which layers will automatically show
1. FS will start on trying to register a single service by contacting onegeologyhelp
1. JP to look at documentation to better highlight SLDs in new cookbook.

## Quick links
* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Catalogue](http://onegeology-geonetwork.brgm.fr/geonetwork3/srv/eng/catalog.search#/home)
* [Documentation](https://onegeology.github.io/documentation/)
* [Open Issues](https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue)


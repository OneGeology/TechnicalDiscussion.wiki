# OneGeology Technical Implementation Group Online Meeting ~ Thursday 12th August 2021

**10:00 - 12:00 UTC**

|Region|City|Zone|Meeting|
|------|----|----|-------|
|Australia|Canberra|AEST|20:00-22:00|
|Brazil|Rio de Janeiro|BRT|07:00-09:00|
|Canada|Ottawa|EDT|06:00-08:00|
|Finland|Rovaniemi (use Helsinki)|EEST|13:00-15:00|
|France|Orleans|CEST|12:00-14:00|
|Ireland|Dublin|IST|11:00-13:00|
|Japan|Tsukuba (use Tokyo)|JST|19:00-21:00|
|Korea|Daejeon (use Seoul)|KST|29:00-21:00|
|Netherlands|(use Amsterdam)|CEST|12:00-14:00|
|Portugal|(use Lisbon)|WEST|11:00-13:00|
|Russia|Saint Petersburg|MSK|13:00-15:00|
|Sweden|Uppsala|CEST|12:00-14:00|
|UK|Nottingham|BST|11:00-13:00|
|USA|Reston|EDT|06:00-08:00|

## Invited
81 technical contacts from the OneGeology administrative database (as of 13/07/2021)

## Present / Accepted / Tentative
* Jarna Alexandra (JA) ~ Geological Survey of Norway/Norges Geologiske Undersøkelse (NGU)
* Yvonne Marfoa Anokwa (YA) ~ Ghana Geological Survey Authority (GGSA)
* Eric Boisvert (EB) ~ Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan) ~ YES
* Carlo Cipolloni (CC) ~ Istituto Superiore per la Protezione e la Ricerca Ambientale (ISPRA)
* Hiran Dias (HD) ~ Serviço Geológico do Brasil (CRPM)
* Katarzyna Jóźwik (KJ) ~ Polish Geological Institute - National Research Institute (PGI)
* Arto Karttunen (AK) ~ Geological Survey of Finland (GTK) ~ YES
* Eugene Kovalenko (EK) ~ A P Karpinskey Russian Geological Research Institute (VSEGEI) ~ YES
* Edd Lewis (EL) ~ British Geological Survey (BGS) ~ YES 
* Nicolas Mauroy (NM) ~ Bureau de recherches géologiques et minières (BRGM) ~ YES
* Carlos Mota (CM) ~ Serviço Geológico do Brasil (CRPM) ~ YES
* James Passmore (JP) ~ British Geological Survey (BGS) ~ YES
* Julio Pinho (JPI) ~ Serviço Geológico do Brasil (CRPM) ~ YES
* Svea Rautenberg (SR) ~ British Geological Survey (BGS) ~ YES
* Oliver Raymond (OR) ~ Geoscience Australia
* Magda Roos (MR) ~ Council for Geoscience (CGS)
* Martin Schiegl (MS) ~ Geologische Bundesanstalt / Geological Survey of Austria 
* Frands Schjøth (FS) ~ Geological Survey of Denmark and Greenland (GEUS)
* Urszula Stępień (US) ~ Polish Geological Institute - National Research Institute (PGI) ~ YES
* Marcus Sen (MS) ~ British Geological Survey (BGS) ~ YES
* Jenna Shelton (JS) ~ United States Geological Survey ~ NCGMP (USGS) ~ YES
* Franck Theeten (FT) ~ Africa Museum ~ YES
* David Soller (DS) ~ United States Geological Survey (USGS)
* Shinji Takarada (ST) ~ Research Institute of Earthquake and Volcano Geology (GSJ)

## Apologies / Declined
* Kristine Asch (KA) ~ BGR
* John Brock ~ United States Geological Survey (USGS)
* Rob van Ede ~ Geological Survey of the Netherlands (TNO)
* Pasquale DiDonato ~ Swisstopo
* Sophie Preteseille ~ Geological Survey Ireland
* Lidia Quental ~ Geological Survey of Portugal (LNEG)
* Viktor Snezhko (VS) ~ A P Karpinskey Russian Geological Research Institute (VSEGEI)

## Agenda
### Minutes of last meeting
Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2021-04-20

### Matters arising
1. NM to progress issues migration
(https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue+label%3Amigrated)
 NM done migration, next step to review the issues on GitHub. Will schedule meeting for some date + 3 weeks from now.
1. NM to change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. 
(https://github.com/OneGeology/TechnicalDiscussion/issues/33)
 Done in staging, when deployed to live we can update cookbook documentation so service providers are not required to put the parent areas in their services.
1. NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour
? Didn't catch answer ?
1. NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs.
Experimented with Google Analytics but didn't have access to LAYER names used. Wanted to know when users added particular layers. Would welcome any input from others who may have ideas. EB suggested using a dynamically generated page with layer name in it.
1. BGS to review portal code prior to release
BGS have tried but can't build with code currently supplied. NM will send extra required configuration files.
1. NM to review SLD issues
NM thought done. JP said there was one outstanding (https://github.com/OneGeology/TechnicalDiscussion/issues/53
) but maybe that isn't strictly an SLD issue but to do with detecting the type of service.
1. JP and NM to discuss how to prioritise reported issues as part of their review of issues task
To do.
1. NM to have a first stab at writing document to say which layers will automatically show
NM has sent JP an initial document. Can discuss whether this is correct or not later, just need to make public the way it is done currently to start with. Could make this information available on the portal if it is short enough, otherwise could put in cookbook use of portal documentation or separate snippet somewhere?
1. FS will start on trying to register a single service by contacting onegeologyhelp
Not followed up.
1. JP to look at documentation to better highlight SLDs in new cookbook.
Not done.

### Technical updates and progress reports
1. Recent activities
   * Updating layers with broader themes.
   * Looking at MapProxy to put 1G metadata on existing services - not progressed
   * Removed some orphaned WFS services from Portal
   * Adding some extra services
   * Continue to respond to user queries about how to use the data from the Portal. Discussion on how to improve documentation on how to do that. Perhaps more people just want a pre-packaged download link. Maybe we should ask for providers to put this in DataURL as well as documentation on how to point QGIS etc. at WFS to download? For large data sets don't necessarily want people querying WFS for whole data set.
   * Looking at re-developing the www.onegeology.org web site. Would welcome comments on any good/bad points with current web site.
   * Request for comments on current cookbook documentation  ~ https://onegeology.github.io/documentation/index.html now contains all content from http://www.onegeology.org/service_provision/home.html and http://www.onegeology.org/use/home.html (partly re-organised) as well as some content from other pages on www.onegeology.org. Now needs structuring and updates of individual sections that were written for older versions of software.
1. Portal updates
   * NM demonstrated some updates in progress. 
      * Helping users generatee URLs. 
      * Working on WMS validator (checking services against OneGeology Profile).
      * Fixed some issues with WCS export.
      * Adding ability to see services labelled as WMS with related WFS and see the parameters you can pass to WFS to create new filter queries. This uses DescribeFeature to find the fields to query so don't need to standardize fields for this to work.
1. Mobile app
   * EL needs to catch up with dev working on this but it is progressing.
1. Open sourcing the portal code
   * Discussed above under matters arising. Will be put on GitHub after BGS review.
1. Digital Twins
   * https://github.com/OneGeology/TechnicalDiscussion/wiki/OneGeology-Digital-Twin-Working-Group-Terms-of-Reference-objectives-(draft-for-comment)
   * Related issue ~ https://github.com/OneGeology/TechnicalDiscussion/issues/39
   * A separate working group is being set up. The TIG may still be consulted on technical matters. Please review the above Terms of Reference and send any comments to JP.
1. Adding support for OGC API services
   * FT mentioned some issues with OpenLayers using GeoJSON so can be very powerful but sometimes JQuery with OpenMLayer to connect to WFS works better?
1. Creating a downloadable template package for service providers for GeoSciML and ERML Lite OGC API services
   * EB described some work where they have designed a pre-canned appliance with a GeoPackage that providers can add their own data to with GeoServer already configured to deliver services with OGC API after that. GeoSolutions are just starting on implementing this scheduled to be complete by December.
1. GeoSciML GeoJSON encoding, workshop?
   * EB arranged a webinar in June and created a work area on OGC GitHub (https://github.com/opengeospatial/GeoSciML/tree/master/geojson) to work on this but it hasn't progressed since then. There are a few design decisions that need to be made on how to encode things. Volunteers to work on it needed.
1. GeoServer Templating plugin
   * Various people have seen demonstrations and it looks interesting and may be a better option to replace the current app-schema based configuration of complex GeoSciML WFS with GeoServer described in the cookbook.

### Issues

Not going through all issues on issues board but, as a standing item, TIG members can mention any particular ones they would like to discuss at any TIG meeting.

### Requests for assistance

None.

### AOB
1. OGC [Geoscience.DWG] Invitation to a joint technical seminar on geoscience ontology and knowledge graph : September 9, 2021, 10 UTC

JP can supply meeting link if you haven't received invitation already.

For _Members and friends of relevant CGI, DDE, and Loop working groups, as well as within partners such as OGC, OneGeology, and CGMW_:

> Draft agenda

> 1000 UTC          Opening remarks by partner agencies arranged by Harvey Thorleifson

> 1015 UTC          CGI overview arranged by Mark Rattenbury, focus on GeoSciML Lite Ontology

> 1030 UTC          Brief questions

> 1035 UTC          DDE overview arranged by Zhang Minghua, focus on Knowledge System/Graph

> 1050 UTC          Brief questions

> 1055 UTC          Loop overview arranged by Boyan Brodaric, focus on GeoScience Ontology

> 1110 UTC          Brief questions

> 1115 UTC          Panel discussion – supplementary comments by each speaker

> 1135 UTC          General discussion

> 1155 UTC          Focus on coordination and next steps

> 1215 UTC          Summary and wrap-up

> 1230 UTC          Adjourn


### Date of next meeting
December 2021? - no dissent.

## Actions


## Quick links
* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Catalogue](http://onegeology-geonetwork.brgm.fr/geonetwork3/srv/eng/catalog.search#/home)
* [Documentation](https://onegeology.github.io/documentation/)
* [Open Issues](https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue)
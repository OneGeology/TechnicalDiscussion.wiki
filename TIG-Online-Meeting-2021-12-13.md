# OneGeology Technical Implementation Group Online Meeting ~ Monday 13th December 2021

**UTC 11:00 13:00**

# Cities/Time zones for principal members

|Region|City|Local Time|
|------|----|----------|
|Australia|Canberra|22:00 - 00:00|
|||||
|Japan|Tsukuba (use Tokyo)|20:00 - 22:00|
|Korea|Daejeon (use Seoul)|20:00 - 22:00|
|||||
|Russia|Saint Petersburg|14:00 - 16:00|
|||||
|Finland|Rovaniemi (use Helsinki)|13:00 - 15:00|
|||||
|Austria|Vienna|12:00 - 14:00|
|France|Orleans|12:00 - 14:00|
|Netherlands|(use Amsterdam)|12:00 - 14:00|
|Sweden|Uppsala|12:00 - 14:00|
|||||
|Ireland|Dublin|11:00 - 13:00|
|Portugal|(use Lisbon)|11:00 - 13:00|
|UK|Nottingham|11:00 - 13:00|
|||||
|Brazil|Rio de Janeiro|08:00 - 10:00|
|||||
|Canada|Ottawa|06:00-08:00|
|USA|Reston|06:00-08:00|


## Invited
78 technical contacts from the OneGeology administrative database (as of 06/12/2021)

## Present
* Arto Karttunen (AK) ~ Geological Survey of Finland (GTK)
* Eveniy Kavalenko (Eugene Kovalenko) (EK) ~ A P Karpinskey Russian Geological Research Institute (VSEGEI)
* Nicolas Mauroy (NM) ~ Bureau de recherches géologiques et minières (BRGM)
* James Passmore (JP) ~ British Geological Survey (BGS)
* Svea Rautenberg (SR) ~ British Geological Survey (BGS)
* Marcus Sen (MS) ~ British Geological Survey (BGS)
* Urszula Stępień (US) ~ Polish Geological Institute - National Research Institute (PGI)
* Shinji Takarada (ST) ~ Research Institute of Earthquake and Volcano Geology (GSJ)
* Franck Theeten (FT) ~ Royal Museum for Central Africa (RMCA)

## Apologies
* John Brock (JB) ~ United States Geological Survey (USGS)
* Rob van Ede (RE) ~ Geological Survey of the Netherlands (TNO)
* Edd Lewis (EL) ~ British Geological Survey (BGS)
* Tomas Lindberg (TL) ~ Swedish Geological Survey (SGU)
* Lidia Quental (LQ) ~ Geological Survey of Portugal (LNEG)
* Lars-Kristian Stölen (LS) ~ Swedish Geological Survey (SGU)

## Agenda
### Minutes of last meeting
Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2021-08-12

### Matters arising
1. Issues ~ NM to progress issues migration (https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue+label%3Amigrated) NM done migration, next step to review the issues on GitHub. Will schedule meeting for some date + 3 weeks from now. ~ **done**
1. Portal ~ NM to change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. (https://github.com/OneGeology/TechnicalDiscussion/issues/33) Done in staging, when deployed to live we can update cookbook documentation so service providers are not required to put the parent areas in their services.~ **ongoing**
1. Statistics ~ NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour ? ~ **done**
1. Portal ~ NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs. Experimented with Google Analytics but didn't have access to LAYER names used. Wanted to know when users added particular layers. Would welcome any input from others who may have ideas. EB suggested using a dynamically generated page with layer name in it. ~ **ongoing**
1. Portal ~ BGS to review portal code prior to release BGS have tried but can't build with code currently supplied. NM will send extra required configuration files. ~ **done**
1. Portal ~ NM to review SLD issues NM thought done. JP said there was one outstanding (https://github.com/OneGeology/TechnicalDiscussion/issues/53 ) but maybe that isn't strictly an SLD issue but to do with detecting the type of service. ~ **done**
1. Issues ~ JP and NM to discuss how to prioritise reported issues as part of their review of issues task ~ **ongoing**
1. Documentation ~ NM to have a first stab at writing document to say which layers will automatically show NM has sent JP an initial document. Can discuss whether this is correct or not later, just need to make public the way it is done currently to start with. Could make this information available on the portal if it is short enough, otherwise could put in cookbook use of portal documentation or separate snippet somewhere? ~ **ongoing**
1. JP to look at documentation to better highlight SLDs in new cookbook ~ **ongoing**
1. Website ~ comments on any good/bad points with current web site. ~ **ongoing**
1. Documentation ~ Request for comments on current cookbook documentation ~ **ongoing**
1. Digital twins ~ Review the Terms of Reference (https://github.com/OneGeology/TechnicalDiscussion/wiki/OneGeology-Digital-Twin-Working-Group-Terms-of-Reference-objectives-(draft-for-comment) and send any comments to JP. ~ **ongoing**

### Technical updates and progress reports
Portal code is now available as open source

### Versioning portal code
NM and MS to discuss production / staging and development branches. Will eventually need documentation

### Updating Cookbooks/Documentation
Issues ~ https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue+label%3A"Cookbooks+and+documentation"

Issues ~ https://github.com/OneGeology/documentation/issues

It was decided to use `OneGeology/documentation/issues` for documentation specific issues over `OneGeology/TechnicalDiscussion/issues`

* docker / sphinx

FT expressed interest in tutorial on using the docker / sphinx to help contribute to OneGeology documentation/translations.  It was felt that one to one sessions were better than a workshop as part of a TIG meeting.  JP to organise.

* kids pages

No knowledge on whether kids pages with embedded JavaScript could be created with markdown.  No great enthusiasm to transferring kids pages on GitHub

### Issues
Outstanding issues were reviewed ~ https://github.com/OneGeology/TechnicalDiscussion/issues

### Requests for assistance
No requests

### AOB
 * LOOP ~ should we have a workshop?

No requests/interest to have a LOOP meeting/workshop for TIG. It was felt that LOOP audience were geologists rather than technicians.

### Date of next meeting

It was decided that the next meeting would be online at beginning of April 2022.  At that meeting will decide whether to have a face-to-face meeting in Orleans end of May/June to coincide with planned BRGM hosted meeting.

11:00 to 13:00 UTC seems like the best time according to [World clock meeting planner](https://www.timeanddate.com/worldclock/meetingtime.html?year=2022&month=4&day=6&p1=1323&p2=57&p3=248&p4=352&p5=101&p6=195&p7=458&p8=188&iv=0)

## Quick links
* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Catalogue](http://onegeology-geonetwork.brgm.fr/geonetwork3/srv/eng/catalog.search#/home)
* [Documentation](https://onegeology.github.io/documentation/)
* [Open Issues](https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue)
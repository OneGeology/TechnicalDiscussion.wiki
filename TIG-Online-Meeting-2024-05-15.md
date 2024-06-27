# OneGeology Technical Implementation Group Online Meeting (24) ~ Wednesday 15th May 2024

**UTC 07:00 09:00**

## Invited
76 technical contacts from the OneGeology administrative database (as of 23/04/2024)

## Present
* Yvonne Marfoa Anokwa (YA) ~ Ghana Geological Survey Authority (GGSA)
* Edd Lewis (EL) ~ British Geological Survey (BGS)
* Arto Karttunen (AK) ~ Geological Survey of Finland (GTK)
* David Lescinsky (DL) ~ Geoscience Australia (GA)
* Tomas Lindberg (TL) ~ Swedish Geological Survey (SGU)
* James Passmore (JP) ~ British Geological Survey (BGS)
* Lidia Quental (LQ) ~ Geological Survey of Portugal (LNEG)
* Marcus Sen (MS) ~ British Geological Survey (BGS)
* Urszula Stępień (US) ~ Polish Geological Institute - National Research Institute (PGI)
* Shinji Takarada (ST) ~ Research Institute of Earthquake and Volcano Geology (GSJ)
* Amaya Fuenzalida Velasco (AV) ~ Bureau de Recherches Géologiques et Minières (BRGM)

## Apologies
* Heryk Julien ~ Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan)
* Martin Schiegl ~ Geologische Bundesanstalt / Geological Survey of Austria (GSA)
* Lena Seternes ~ Norges Geologiske Undersokelse / Geological Survey of Norway (NGU)
* Andrew Zaffos ~ Arizona Geological Survey (AGS)

## Agenda

### Minutes of last meeting
_Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2021-12-13_

Minutes of previous meeting were accepted

### Matters arising/ongoing
_Note: NM no longer works at BRGM_

* _Portal ~ NM to change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. (https://github.com/OneGeology/TechnicalDiscussion/issues/33) reported done in staging, when deployed to live we can update cookbook documentation, so service providers are not required to put the parent areas in their services._

Don't know yet whether this now deployed.  MS unable to say from his deploy of code; no BRGM technical team available to comment ~ **ongoing**

* _Portal ~ NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs. Experimented with Google Analytics but didn't have access to LAYER names used. Wanted to know when users added particular layers. Would welcome any input from others who may have ideas. EB suggested using a dynamically generated page with layer name in it. is this still relevant?_

Better reporting is still wanted, but think this issue is currently dead considering NM no longer works at BRGM, and because as reported by DL Google Analytics has moved on to another version (4.0) which is significantly different from previous versions so any investigation carried out by NM would no longer be implementable. ~ **closed**

* _Issues ~ JP and NM to discuss how to prioritise reported issues as part of their review of issues task_

NM moved on at BRGM before this discussion could occur (and has now left).  JP and AV (New OneGeology technical lead at BRGM) did a review of open issues and did some prioritization, but a fuller discussion still needs to happen.  ~ **ongoing**

* _Documentation ~ NM to have a first stab at writing document to say which layers will automatically show. NM has sent JP an initial document. Can discuss whether this is correct or not later, just need to make public the way it is done currently to start with. Could make this information available on the portal if it is short enough, otherwise could put in cookbook use of portal documentation or separate snippet somewhere?_

The list of auto layers is availalble through the portal code repository (https://github.com/OneGeology/OneGeology_Portal/blob/master/src/main/webapp/data/autolayer.xml) but an explanatory document as to policy around which layers are included is not yet developed/available.  JP to discuss with AV and BRGM developers ~ **ongoing**

* _Documentation ~ JP to look at documentation to better highlight SLDs in new cookbook_

Not knowingly actioned (documentation) ~ **ongoing**

* _Web site ~ [ALL] comments on any good/bad points with current web site._

New web site was released, so comments about old site no longer relevant ~ **closed**

* _Documentation ~ [ALL] Request for comments on current cookbook documentation_

This issue was particularly relevant at previous TIG meeting over new GitHub based documentation, which has now been released for a while now. Any comments received should now be incorporated, or be listed in documentation issues (https://github.com/OneGeology/documentation/issues). Any new comments should be raised in issues ~ **closed**

* _Digital twins ~ [ALL] Review the Terms of Reference (https://github.com/OneGeology/TechnicalDiscussion/wiki/OneGeology-Digital-Twin-Working-Group-Terms-of-Reference-objectives-(draft-for-comment) and send any comments to JP_

Some comments were received, and a OneGeology Digital Twin Group (ODTG) was set up (minutes of first meeting can be found at https://onegeology.org/archive/docs/meetings/dgtw_meeting_notes_2022February01.pdf), though currently not active.  DL reported from his activities in a similar group to OneGeology that there isn't currently much digital twin activity.  ~ **closed**

* NM and MS to discuss production / staging and development branches. Will eventually need documentation

As NM has left BRGM this will be discussed with the new team of BRGM developers once they have time allocated.  ~ **ongoing**

* _JP organise tutorial on using the docker / sphinx to help contribute to OneGeology documentation/translations. It was felt that one to one sessions were better than a workshop as part of a TIG meeting._

Not actioned will address if there is a need ~ **ongoing**

### IGC Korea (25 - 31 August 2024)
A poll of attendees found that GA, BGS, PKI will have some representation at IGC 2024.  Others still confirming or cannot attend.

_Configuring a `Climate Action` layer and a `Geohazards` layer for the OneGeology portal to showcase OneGeology members activities/projects in those areas. To be released in time for the IGC 2024 T22 (GIS and Remote Sensing) / Session 4 - OneGeology: Digital Geosciences for a Better Future session see https://www.igc2024korea.org/content/14403 for details.  James Johnson (Geoscience Australia) will give a presentation `entitled  “OneGeology Projects: Climate Action, Geohazards and of course, the Global Geological Map”`_

The intention discussed in the OOG is to send around a spreadsheet/template to all GSOs to provide an index of `Climate Action` and `Geohazards` projects and activities to be able to create some layers that can be shown on the OneGeology portal.  The OOG/TIG were to select appropriate code lists to attribute these activities to allow filtering/map symbology.  No decision has been made on code lists by the OGG, in the meantime GSJ and GA have produced documents for their activities (with no codelist attribution).

_1. JP suggests using the IUGS GTWG draft geoscienceThematicKeywords codelist (which originates from the OneGeology picklist of terms initially developed by the OneGeology-Europe project) ~ https://docs.google.com/spreadsheets/d/1pPLrj2mkLdVepvCVzmc7TtTOV7zB2PQUnvWOWJWd6rU/edit?usp=sharing; any other candidates?_

Several activities in the GA list do not fit within Geology scope such as bushfires and coral bleaching, and MS feels should not be included a geology codelist.  There is though a request from the OSSC to include such activities, so some codelist would be nice.

EL Suggested DDE hierarchical list https://opencode.deep-time.org/dde/dde-medata/-/blob/main/release20231107/DDE_metadata_standard_release_2023-11-07.pdf as an alternative approach.

JP will review code lists and come up with spreadsheet for data collection.

JP has created a prototype service along the lines of the digital twins catalogue service and will investigate various ways to group/show GSO data provided.

_2. Should we have an IGC2024 tag to highlight issues that should be solved/resolved before IGC_

No decision

_3. Internal deadlines._

AV reports that should leave no less than 2 weeks before Busan to register any new services


### Portal code collaboration
The Portal code to date has been developed within BRGM. It was agreed by the consortium to publish the Portal code under an Open Source licence to enable wider collaborative development. The first step has been taken by publishing the code at https://github.com/OneGeology/OneGeology_Portal under the CeCILL FREE SOFTWARE LICENSE. BGS have confirmed that they can build and deploy the Portal internally and update dependencies to modern versions. There are various ideas of improvements that could be made to the code such as automated assistance in checking services against the OneGeology Profile and enabling use of newer OGC API services, for example. Therefore, we are asking other participants whether they have developers who might be able to join in contributing to Portal development. It has an HTML/JavaScript front-end using libraries such as OpenLayers and a Java back-end.

### OGC APIs
A poll of attendees found that most organizations are not yet using the new OGC APIs to provide access to data.  DL reported some investigation of use of OGC API features using pygeoapi. Geoscience Australia is still heavily invested in use of complex feature WFS to power their applications, though external demand is low.  BGS is actively using OGC API features as part of its data access offerings.

EL reported that OpenLayers JavaScript library (used by the Portal) supports Features and tiles (vector and raster).

Felt we should investigate the possibility of adding ability to use the OGC APIs in the portal especially tiles.  Possibly something that could be investigated through collaborative portal code development 

### Technical updates and progress reports
#### Portal

No report

#### Catalogue

No report

#### Web site

New web site was released

#### Documentation

No report

#### Digital twins
JP gave a quick demo of Digital twin page/service showing the paper study results of the OneGeology Digital Twin Group (ODTG), as an indicator of what might also be developed for the `Climate Action` and `Geohazards` index layers (for IGC 2024)
 * https://onegeology.org/specialist-projects/digital-twin.html

### Issues

Neither Cookbook/Documentation issues nor technical issues were discussed.  Most deemed too technical for the majority of the attendees.

### Requests for assistance

None received

### AOB

AV to provide JP with list of all BRGM technical contacts so they can be added to the OneGeology administrative database and therefore receive direct invites to future TIGs

### Date of next meeting

AV suggested end of June beginning of July to avoid holidays

JP to circulate poll

## Quick links
* [Production portal](https://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](https://onegeology.brgm-rec.fr/mapClient/)
* [Catalogue](http://onegeology-geonetwork.brgm.fr/geonetwork3/srv/eng/catalog.search#/home)
* [Documentation](https://onegeology.github.io/documentation/)
* [Web site](https://onegeology.org)
* [Open issues (documentation)](https://github.com/OneGeology/documentation/issues)
* [Open issues (technical)](https://github.com/OneGeology/TechnicalDiscussion/issues)


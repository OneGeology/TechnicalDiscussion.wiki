# OneGeology Technical Implementation Group Online Meeting (25) ~ Friday 5th July 2024

**UTC 07:00 08:00**

## Invited
76 technical contacts from the OneGeology administrative database (as of 27/06/2024)

## Agenda

## Present
* Yvonne Marfoa Anokwa (YA) ~ Ghana Geological Survey Authority (GGSA)
* David Lescinsky (DL) ~ Geoscience Australia (GA)
* James Passmore (JP) ~ British Geological Survey (BGS)
* Marcus Sen (MS) ~ British Geological Survey (BGS)
* Urszula Stępień (US) ~ Polish Geological Institute - National Research Institute (PGI)
* Shinji Takarada (ST) ~ Research Institute of Earthquake and Volcano Geology (GSJ)
* Amaya Fuenzalida Velasco (AV) ~ Bureau de Recherches Géologiques et Minières (BRGM)

## Apologies
* Eric Boisvert (EB) ~ Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan)
* Carlo Cipolloni (CC) ~ Istituto Superiore per la Protezione e la Ricerca Ambientale (ISPRA)
* Pierre-Yves Declercq ~ Geological Survey of Belgium
* Max Fernandez (MF) ~ Africa Museum ~ **has retired**
* Stephan Gruijters ~ TNO
* Héryk Julien ~ Natural Resources Canada, Geological Survey of Canada (NRCan/RNCan)
* Edd Lewis (EL) ~ British Geological Survey (BGS)
* Martin Schiegl (MSH) ~ Geologische Bundesanstalt / Geological Survey of Austria (GSA)
* Andrew Zaffos (AZ) ~ Arizona Geological Survey (AGS)
* Jasna Sinigoj ~ Geological Survey of Slovenia (GeoZS)
* Raille Valentin ~ Bureau de Recherches Géologiques et Minières (BRGM)
* Pierre-Yves Declercq ~ Geological Survey of Belgium

### Minutes of last meeting
_Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2024-05-15_

Minutes of previous meeting were accepted

### Matters arising/ongoing
1. _Portal ~ NM to change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. (https://github.com/OneGeology/TechnicalDiscussion/issues/33) reported done in staging, when deployed to live we can update cookbook documentation, so service providers are not required to put the parent areas in their services._

Not sure if deployed, still to confirm ~ **ongoing**  Note this issue is labelled now as a TIG: action

1. _JP and AV to discuss how to prioritise reported issues as part of their review of issues task._ ~ **ongoing**
See https://github.com/OneGeology/TechnicalDiscussion/issues/100

1. _JP to discuss with AV and BRGM developers about the writing of documentation (for users) to say which layers will automatically show._  ~ **ongoing** See https://github.com/OneGeology/TechnicalDiscussion/issues/35 for further details

1. JP to look at documentation to better highlight SLDs in new cookbook
1. MS to discuss with BRGM development team production / staging and development branches for OneGeolgy portal code. Will eventually need documentation
1. JP organise tutorial on using the docker / sphinx to help contribute to OneGeology documentation/translations
1. _JP will review code lists and come up with spreadsheet for data collection._ ~ **closed**
1. _JP will investigate various ways to group/show GSO data provided._  ~ **closed**
1. _AV to provide JP with list of all BRGM technical contacts so they can be added to the OneGeology administrative database and therefore receive direct invites to future TIGs_ ~ **closed**

### IGC Korea (25 - 31 August 2024)
#### Preamble

_JP has taken the reports provided by GSJ and GA and attempted to collate them into a [harmonized spreadheet](https://github.com/user-attachments/files/16017762/CategorizingMaster_draftV1.xlsx).  They have used terms from three vocabularies as classifiers for the climate action/natural hazard/geohazard activities, namely:_

* _UNDRR/ISC Hazard Information Profiles ~ https://www.preventionweb.net/drr-glossary/hips_
* _GEMET ~ https://www.eionet.europa.eu/gemet/en/themes/_
* _OneGeology picklist of terms ~ https://onegeology.org/wmsCookbook/appendixI.html_

_The extended OneGeology picklist i.e. draft GTWG Geoscience Thematic keywords (https://docs.google.com/spreadsheets/d/1pPLrj2mkLdVepvCVzmc7TtTOV7zB2PQUnvWOWJWd6rU/edit?gid=630965661) is included in the spreadsheet but terms have not been used as classifiers._

_JP has used this spreadsheet as input to a GeoPackage data source for a MapServer 8 service offering OGC WMS (to be included in the portal), and OGC WFS, OGC API Features endpoints to allow data to be downloaded.  They have used a centroid based on the Geological Survey HQ and created both a WMS 'data' layer (which is queryable to allow listing of projects) and several WMS cluster layers to show number of projects (for all/selected classifiers)._

_JP has set up a web page that gives examples of outputs from this straw-man service https://ogc.bgs.ac.uk/ClimateAction/index.html_

JP Gave a demonstration of the work to date on creating a service, and the outputs from queries to the service. JP went through identified issues in the spreadsheet, and issues with the classifiers.

AV revised the deadlines for registering new services in the portal ahead of IGC; ideally new services should be alerted to the portal team for end of July, and absolute deadline will be **Thursday 15th August**

#### To review 
1. _JP has asked GSJ and GA to look at the harmonized spreadsheet for errors and to map their projects to the selected classifiers, but can the TIG also look at the selected classifiers and discuss if the approach is appropriate._

Approach seemed appropriate

1. _Is there anything else we should attempt to capture in the data (dates, funding, ...?)_

Dates and funding would be nice extras to consider adding in the future, but would take too much time to compile ahead of the deadline for submitting data.

1. _JP has used cluster layers based on centroids of the GSO organizations, is this fair, or should we use centroids for the regions/countries (how would this work for say global datasets?) or should we require bounding boxes for projects (defaulting to the UN Region)?_

Centroids approach deemed approriate

1. How many classifier layers should we use?

No opinion one way or the other; anything to showcase that we have this data and are developing the service was thought to be appropriate

_Quick poll_
_How many other orgainizations are wanting to submit project information?_

BGS, GA, GSJ commited to providing data, BRGM maybe.

### Technical updates and progress reports
#### Portal
No report
#### Catalogue
No report
#### Web site
No report
#### Documentation
No report
### Issues
_If we have time look at issues flagged for TIG attention:_

`TIG: action` ~ https://github.com/OneGeology/TechnicalDiscussion/labels/TIG%3A%20action

`TIG: to do` ~ https://github.com/OneGeology/TechnicalDiscussion/labels/TIG%3A%20to%20do

Issues were not reviewed

### Requests for assistance
None received

### AOB
The old Polish OneGeology service is no longer available, a new service exists that needs to be registered. US will contact helpdesk with new service URL for checking.  BRGM to remove old layers (https://github.com/OneGeology/TechnicalDiscussion/issues/101)

YA reported that she hoped to be able to add some Ghana data to OneGeology in the future

### Date of next meeting
Not discussed

## Quick links
* [Production portal](https://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](https://onegeology.brgm-rec.fr/mapClient/)
* [Catalogue](http://onegeology-geonetwork.brgm.fr/geonetwork3/srv/eng/catalog.search#/home)
* [Documentation](https://onegeology.github.io/documentation/)
* [Web site](https://onegeology.org)
* [Open issues (documentation)](https://github.com/OneGeology/documentation/issues)
* [Open issues (technical)](https://github.com/OneGeology/TechnicalDiscussion/issues)
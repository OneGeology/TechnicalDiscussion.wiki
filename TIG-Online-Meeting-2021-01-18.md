# OneGeology Technical Implementation Group Online Meeting ~ Monday 18th January 2021

## Invited

79 technical contacts from the OneGeology administrative database (as of 5/11/2020)

## Present
* James Passmore (JP) ~ British Geological Survey (BGS)
* Urszula Stepien (US) ~ Polish Geological Institute (PGI)
* Frands Schjoth (FS) ~ Geological Survey of Denmark and Greenland (GEUS)
* Lidia Quental (LQ) ~ Geological Survey of Portugal (LNEG)
* Nicolas Mauroy (NM) ~ Bureau de Recherches Géologiques et Minières (BRGM)
* Marcus Sen (MS) ~ British Geological Survey (BGS)
* Rob van Ede (RE) ~ Geological Survey of the Netherlands (TNO)
* Arto Karttunen (AK) ~ Geological Survey of Finland (GTK)
* Carlo Cipolloni (CC) ~ Istituto Superiore per la Protezione e la Ricerca Ambientale (ISPRA)
* Edd Lewis (EL) ~ British Geological Survey (BGS)
* Carlos Mota (CM) ~ Serviço Geológico do Brasil (CRPM)

## Apologies
None received

## Agenda

* Minutes of last meeting ~ https://github.com/OneGeology/TechnicalDiscussion/wiki/TIG-Online-Meeting-2020-10-16
* Matters arising
    * Issues Migration: James & Nic to clean issues in Forge and do Manual migration to GitHub
    * Issues Migration: JP to do a first pass of migrated issues.
    * Issues Migration: JP and NM to do a second pass.
    * Portal: BRGM to look at validator requirements/options / https://github.com/OneGeology/TechnicalDiscussion/issues/13
    * Portal: NM: change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. / https://github.com/OneGeology/TechnicalDiscussion/issues/33
    * Portal Statistics: NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour
    * Portal Statistics: NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs.
    * AOB: JP to get new help-desk member to contact Magda Roos to assist with ESRI service configuration.

* Technical updates and progress reports

* Issues
    * SLD Issues (https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue+label%3A"SLD+and+portrayal")
    * Automatic layers (https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aissue+is%3Aopen+label%3Alayers)
    * Regression (https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aissue+is%3Aopen+label%3Aregression)
* Requests for assistance
* AOB

## Discussion
1. Minutes of last meeting were agreed

1. Matters arising
    * Issues Migration: James & Nic to clean issues in Forge and do Manual migration to GitHub. ~ **done**
    * Issues Migration: JP to do a first pass of migrated issues. ~ **done**
    * Issues Migration: JP and NM to do a second pass. ~ **no progress**
    * Portal: BRGM to look at validator requirements/options / https://github.com/OneGeology/TechnicalDiscussion/issues/13 ~ **ongoing**
    
    NM reported that work has started looking at keywords in capabilities documents, nothing to show in any user interface yet.
    JP reported that BGS is also looking at external validator as a tool for people registering services (and has a requirements document at https://github.com/OneGeology/TechnicalDiscussion/wiki/Requirements-External-validator).  FS reports that he would welcome such a validator tool, and offer Greenland and Danish service(s) as a test. JP reported that they aim to do the work this FY, but not sure yet whether it could be part of the portal code itself.

    * Portal: NM: change portal to ignore the parent geographic areas for services and maintain hierarchy in Portal itself. / https://github.com/OneGeology/TechnicalDiscussion/issues/33 ~ **no progress**   
    * Portal Statistics: NM to ensure that as well as current output also to include most common layers not automatically loaded, and a report of a selection of users showing good behaviour ~ **ongoing**
    
    NM reported hasn't yet produced report that doesn't include the automatic layers, latest stats sent to VH for Quarterly and Yearly periods include only automatic layers.    
    
    * Portal Statistics: NM, to test using Google Analytics as well as current tool on the portal, so we can compare outputs. ~ **no progress**
    * AOB: JP to get new help-desk member to contact Magda Roos (South Africa not Brazil as mentioned in meeting) to assist with ESRI service configuration. ~ **no progress**

1. Technical updates and progress reports
   * NM reports that most work has been in reviewing portal code prior to release as open source code.  Code to be released under CeCILL (https://en.wikipedia.org/wiki/CeCILL) licence.  BRGM would like a final review by BGS prior to release. Still to work out how PULL requests with adding changes to deployed  portal code.  BRGM to liaise with BGS on how this would work in practice.
   * NM hopes that this year will have a new feature rich updates
   * JP reports no progress with MapProxy, OneGeology website is being revamped but nothing to show at the moment.
   * JP reported that a digital twin workshop is planned for 11th February and all technical contacts would be invited.
   * EL reported on the progress of the responsive web page (mobile app), that is being developed, work currently being done in reskinnning the code base and updating the gazetteer, with a beta release ready for the end of the FY.  Based on open source tool/portal called TerriaMap software funded by by Australian Government. 

1. Issues
   * SLD issues
   
    NM thinks issues may have been introduced on the addition of new functionality around the option to provide a copy of the applied SLD.  JP reports that not just the exported SLD but the also applied SLD are at issue, and thinks there has been an issue with Age portrayal for a while.  NM will review.
   
    JP and NM to discuss how to prioritise reported issues as part of their review of issues task

   * A side discussion was held in relation to GeoNetwork version used by the portal.  Current portal catalogue is GN 3.4.2, latest stable is 3.10.6, but version 4 is out in the next few months, with OGC API records support.  BRGM are working François Prunayre and will check with him how much work to upgrade OneGeology portal to use this next major release.  BRGM to wait for this release rather than migrate twice.  EL reports that many OneGeology service don't work in the current GeoNetwork map viewer, and wasn't sure if we were loading them in incorrectly.  JP speculated that this may be be because GN is using EPSG:3857 as the default projection and OneGeology services may not support it.  OneGeology already recommends use of EPSG:3857 as an alternate CRS, but should probably make a stronger recommendation based on wide support for EPSG:3857 in other clients.

    * Automatic layers
    
    NM thinks the list of automatic layers previously circulated is still the up-to-date listing

    Formulate an open policy document to say which layers will automatically show.  NM to have a first stab and writing document, recalls that Agnes says the rule is like one layer by country, by age if available, else lithology, by scale...

    NM thinks we need to have a proper review of which layers are current included. JP notes that this relates to monitoring service activity.
    FS has scale dependent layers in a service, and we should certainly include scale dependent layers in the automatic layering.

    US would like to add more services/new/replacement services
    NM wanted to know who was sleeping and JP showed a sleeping dog

    * regression issues

    NM thinks the issue is only with backdrop layers that have a hardcoded version in the the URL, but live loading from catalogue is now 1.3.0, NM to double check.

    NM thinks that the KML issue is also related, to hard coding of backdrops

    * No other issues were wanted to be discussed by any one on the call.

1. Requests for assistance

    FS will start on trying to register a single service by contacting onegeologyhelp

    US would like advice on migrating old service to new service

    US would like to know if age and lithology SLD's are available, JP reported that they are available and linked to from the cookbooks (New version https://onegeology.github.io/ and old one http://www.onegeology.org/wmsCookbook/7_4_5.html)  JP to look at documentation to better highlight SLDs in new cookbook.

1. AOB
    * It was agreed the next meeting would be online in Spring; JP to send out a poll

### Quick Links

* [Production portal](http://portal.onegeology.org/OnegeologyGlobal/)
* [Staging portal](http://onegeology.brgm-rec.fr/mapClient/)
* [Documentation](https://onegeology.github.io/documentation/)
* [Open Issues](https://github.com/OneGeology/TechnicalDiscussion/issues?q=is%3Aopen+is%3Aissue)

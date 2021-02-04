# Overall aim
To make it easier for both OneGeology help desk team and for service providers we would like to have a public facing service that can be used to validate candidate services for registration in the portal.  At its most basic this will be a test of conformance to the OneGeology profile, but it could also be used to test conformance to the various accreditation levels, and/or other profiles that we might devise, like for example something on portrayal capability, or warnings like too many CRS listed, to cater for richer services that fall between the gaps of the accreditation requirements.  The user will receive some sort of report, not just a pass/fail, and the report will provide links to documentation to help them fix the issue, or the report will include relevant fixes.

Ideally, there will be some sort of logging/report storage, so progress can be monitored, or users can reference their report in any correspondence.

## User story / use cases
1. At it's simplest a user enters a URL to the service (endpoint),  hits a button and gets a validation report in plain English that details pass/fail all checks.
1. Useful feedback might be to show screenshots of where certain parts of the service metadata would appear in the One Geology Portal and catalogue.
1. At a more detailed level the user might add a link, the type of validation, add a service type, version, other details to tailor their validation.

## Enhancements
1. Possibly we can add language specific translations to the reporting
1. Possible enhancement would be some sort of auto configuration for added details...
    * suggested titles
    * suggested keywords
    * Geographic hierarchy
1. Annotate generated reports.
1. Generate a configuration for any monitoring software we might later use for a passing service.

## Overview of types of check that need doing.

* OGC Service compliance. Could be automatic using relevant OGC TeamEngine test suite.

* Works with OneGeology Portal. Needs doing manually.

* Various checks on the GetCapabilities response. Most of the requirements of the profile need checking by a person, for example, we can use software to test that there are a title and abstract but we can't test whether the title and abstract are correct/sensible/meaningful without a person. Therefore, we should consider a system which guides a user through different manually checked requirements, highlighting the parts of the service relevant for each requirement and then records the user's assessement of whether the requirement is satisfied or not.

* For WMS, if supported for a layer being registered check the GetFeatureInfo response.

## Implementation
Solution should be open source and easily configurable. Different aspects of the solution may be provided by different software. Could be an option on the existing OneGeology Portal "Import" tab which allows an unregistered service to be viewed in the Portal. Existing OGC Team Engine or INSPIRE ETF Validator platforms could be used either customised to include OneGeology Profile tests or perhaps just as standalone instances for checking the OGC service compliance aspect.

## What kind of checks are needed for OneGeology profile

Service validity according to the relevant OGC WMS/WFS/WCS service standard. Probably best checked by using existing OGC Team Engine either integrated in OneGeology validator or as a standalone instance. Nowadays if well-established server software is being used we can be reasonably confident that conformance should be good if not perfect and may choose only to follow up any non-conformances that cause definite problems with the Portal?

Works with OneGeology Portal. This is of central importance. It seems something that can only be done manually such as checking the layers can be seen when adding as an external service and checking that the layers load and can be seen in it. The legend (necessary) and GetFeatureInfo response (not mandatory but worth checking to see whether it is useful) could be checked in Portal or retrieved and presented in our tool. If the service passes OGC service conformance checks then problems here may be with the Portal.

### GetCapabilities response

Most of the profile checks involve retrieving the GetCapabilities response and checking various parts of it. 

First will just be checking XML Schema validity. First can validate just basic WMS 1.3.0 Schema validity skipping extension elements. Then try SLD extensions (either if user says SLD enabled or by heuristic checking for some SLD elements.) An optional less important check for us would be to check the whole response validates against the Schema declared in the response which might be customised with extension elements. Not doing so would indicate a misconfigured service of poor quality although it may still operate with OGC clients.
 
The sections of the GetCapabilities response need to be gone through part by part (with slight variations depending on the service type and version). Nearly all the tests will require a human to confirm the relevant part confirms to the relevant rules but there are a small number where an automatic check may be able to fail a rule (missing fees information, empty abstract or missing OneGeology keyword, for example) and a tiny number where it may automatically pass (OneGeology keyword present). There may also be some, where, given some extra metadata about the One Geology service the checker could suggest likely content (Country code in titles for example?) and others where a suggestion can be made based on the current content.

There are requirements without which a service cannot be registered (without one-off special authorisation) and rather more recommendations which we would really like people to follow but which won’t prevent registration if they don’t have them. In the latter category there are also factors that can qualify the service for different levels of “star accreditation”. We could consider including accreditation assessment in the validator but I’d like to perhaps reconsider some of the criteria at the same time if we do do this.

Examples going through the profile:

Service title: Automatically check is not empty, WMS naming convention can only be optional but could generate some suggestions given Service Provider Organization, Data Owner Organization, language (if it not default), list of theme suggestions to select or empty box to type your own.

Service abstract: Automatically check is not empty. Otherwise just tick check it has fulfilled conditions.

Fees: auto check it is not empty. If it is “none” case insensitive which is often default use wording to ask people to confirm that 

Access constraints: similar to Fees can auto check it is not empty and prompt to confirm that it does have what profile requires.

Service keywords: auto check includes OneGeology. Can auto-check for presence of MD* keywords with correct format and valid language and date’s (with dates in reasonable range) to pass (3 star?) or if not, prompt for optional adding.

Contact Information: can auto-check that organisation isn’t empty. Beyond that, prompting for optional entries if other fields aren’t present. Data Provider is just the organisation part of this?

Online resource: can auto-check that this isn’t empty and also that it isn’t the same as the service URL and probably that it is a valid http(s) URL (maybe that it is retrievable). Beyond that ask for confirmation that it is an appropriate URL.

Layers/Coverages:

First need to confirm the selection of layers that have OneGeology keyword is the list of layers that should be checked. If none, an error. Ignore layers that don’t have the keyword. I suppose Group Layers could be included. I would propose that One Geology validator ignores INSPIRE group layers.

Layer name and title: name is optional conformance to pattern, title should conform to pattern unless it is a layer that doesn’t fit with the scheme. So could try to parse name as per spec (not sure how difficult) and ask for confirmation if not fitting pattern. If validator asked for region and organisation etc. it could make suggestions although asking people to do this for each layer might be burdensome. It could say what country and scale it thinks the title implies and ask if this is correct. Should we make an assembly of themes and maybe consider suitable ones for the extended One Geology themes to propose?

Layer abstract: as for service check not empty then just confirmation.

Layer keywords: OneGeology – from above we are only checking layers with OneGeology keyword so the service check will be that there is at least one and that the layers the provider wishes to register have it but after that we will only be looking at layers that have it by definition. There’s an out of date comment about One Geology Europe participants using the Appendix I keywords but now we want all services to select a thematic@appendixIkeyword or two to appear in the correct thematic listing in the portal. Not sure if can usefully say anything about GEMET words except prompt with text. We might drop the continent@ and subcontinent@ keyword requirement although with just geographicarea@ being required but we can check their values are from the approved list (or confirm exception where not applicable) and that they are consistent if all given. Could partially validate some subareas for things like USA where we have a known list? Again, if we ask for the area metadata then we can suggest the keywords but it might be tedious to get these typed in for every layer if a lot, so could parse what we think their keywords mean and ask to confirm that is correct or say we don’t understand them so check if incorrect or OK? dataprovider@ and serviceprovider@ are mandatory so can check they are present. The values are a bit fuzzier. I wonder whether, as all data providers and service providers should be registered with OneGeology, should we start to build up an approved list of provider names? Maybe these should be full text words rather than abbreviations? Could parse with our so far known list of abbreviations and names and say whether we recognise it or not and allow additions to dictionary? Optional DS_* keywords can be checked and values valid with reasonable dates and topic from allowed list with prompt if unexpected? Might need to update the profile link to NASA topics and check if still relevant. Might be worth doing an examination of MD_* and DS_* keywords in catalogue to see if their values look like they are actually maintained correctly (of course lots of metadata may not be maintained) but also as they are non-standard, is there anything better. And should we use at least some vocabulary qualifying attribute on they keywords to say what they are specifically for? (Making the validator flexibly suggest updated profile practices could make it more feasible to change systems?) Should be possible to take the geographicarea@ keyword and make sure it is also present as a plain keyword (although this is a symptom of our keyword approach). It is hard to say what a general cataloguing system does with keywords; do we have any evidence?

What should we do about the geosciml-lite and associated wfs keywords? Whether there is an associated WFS is something that can be asked by validator at start or is this a by layer thing? If there are a lot of layers then it is likely there will be many different WFS if they are all doing application schema features. The lite one could have an associated WFS but might just have compatible fields in GetFeatureInfo. The person has to say whether they are making an SLD queryable service.

Do WFS or WCS have an equivalent to the Extent or bounding boxes? _To Check._

Not a OneGeology requirement but 2* service should supply the EPSG:4326 lat-lon bounding box.

Supported reference systems: there isn’t a strict requirement but implicitly if it doesn’t include any that are supported by the Portal then that won’t be any good so we should prevent registration in that case. 2* says must support EPSG:4326 and we also request EPSG:3857 (but we probably shouldn’t for polar regions). Do we want to flag INSPIRE compatible ones or leave that to INSPIRE ETF instance? For implementation I’ll need to check about layer inheritance of SRS so validator checks correctly. Do we want to flag anything else? Just remark on which of the service supported systems the Portal also supports and maybe which other Portal supported systems the service doesn’t support but could consider (polar ones probably not generally suitable). We could check that zooming to the bounding box in the different supported systems does reasonably enclose the data but this is burdensome and likely to be auto-generated by software in most cases so perhaps more than we should deal with unless we spot problems in a lot of cases.

DataURL / MetadataURL. We can check that at least one resolvable URL is supplied. Beyond that it is hard to see what could be usefully checked; just bring up the page and ask for confirmation that that is what we expect to be there? The MetadataURL would refer to the bit at the end on ISO metadata (but we will leave INSPIRE ETF to deal with INSPIRE metadata conformance). (Can I check existing services in any way for this?) The type attribute (TC211/ISO 19115:2003) rules are a bit convoluted but could be checked. 4* criteria of all layers (feature types for WFS?) must have conformant MetadataURL hard to check except for resolvable MetadataURL existing.

### Other responses

Check LegendURL returns something that user confirms is a suitable legend.

Does the styling information section of the current cookbook profile section actually serve any purpose? Instructions on how to set up a service could include software which auto generates it and how to create one manually but not much point in the profile? Validator could check resolvable Legend URLs in Styles? 

GetFeatureInfo response: could check formats (3* requires text/html) available and prompt to say do you have some useful fields such as age/litho… there although these could be different for any service. 3* requires a GetFeature response.

## Reference material

WMS Profile together with accreditation rating criteria - http://www.onegeology.org/wmsCookbook/2.html

One Geology Profile covering WMS, WFS and WCS services - <https://onegeology.github.io/documentation/providingdata.html#onegeology-profile> (This is intended to be the current version but there still needs to be some proof-reading. The version it is replacing <http://www.onegeology.org/service_provision/onegeology_profile.html> may still need to be consulted in some places where the content hasn't been transferred correctly.)

A checklist style procedure that can be used by helpdesk staff when checking WMS services - <https://github.com/OneGeology/TechnicalDiscussion/wiki/WMS-validation-process-for-OneGeology-registration>

The One Geology Portal (<http://portal.onegeology.org/OnegeologyGlobal/>) allows someone to provide a WMS or WCS service URL using the Datasets Import tab so that we can see whether the service works with the Portal. BRGM are also looking at some validation options to add to the Portal themselves.

<https://github.com/OneGeology/TechnicalDiscussion/issues/13> is on looking into validation options so has a few notes.




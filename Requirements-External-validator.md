# Overall aim
To make it easier for both OneGeology help desk team and for service providers we would like to have a public facing service that can be used to validate candidate services for registration in the portal.  At its most basic this will be a test of conformance to the OneGeology profile, but it could also be used to test conformance to the various accreditation levels, and/or other profiles that we might devise, like for example something on portrayal capability, or warnings like too many CRS listed, to cater for richer services that fall between the gaps of the accreditation requirements.  The user will receive some sort of report, not just a pass/fail, and the report will provide links to documentation to help them fix the issue, or the report will include relevant fixes.

Ideally, there will be some sort of logging/report storage, so progress can be monitored, or users can reference their report in any correspondence.

## User story / use cases
1. At it's simplest a user enters a URL to the service (endpoint),  hits a button and gets a validation report in plain English that details pass/fail all checks.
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

## Validation profiles
### OneGeology profile

The essential requirement baked into OneGeology profile is that services **MUST** be valid according to the relevant OWS standard.  The service validator must therefore be able to check validity of the GetCapabilities response of the service.

## Reference material

WMS Profile together with accreditation rating criteria - http://www.onegeology.org/wmsCookbook/2.html

One Geology Profile covering WMS, WFS and WCS services - <https://onegeology.github.io/documentation/providingdata.html#onegeology-profile> (This is intended to be the current version but there still needs to be some proof-reading. The version it is replacing <http://www.onegeology.org/service_provision/onegeology_profile.html> may still need to be consulted in some places where the content hasn't been transferred correctly.)

A checklist style procedure that can be used by helpdesk staff when checking WMS services - <https://github.com/OneGeology/TechnicalDiscussion/wiki/WMS-validation-process-for-OneGeology-registration>

The One Geology Portal (<http://portal.onegeology.org/OnegeologyGlobal/>) allows someone to provide a WMS or WCS service URL using the Datasets Import tab so that we can see whether the service works with the Portal. BRGM are also looking at some validation options to add to the Portal themselves.

<https://github.com/OneGeology/TechnicalDiscussion/issues/13> is on looking into validation options so has a few notes.




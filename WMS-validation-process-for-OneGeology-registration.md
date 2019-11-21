##  Background

Before a service can be registered in the portal, it is checked that it conforms to a set of metadata and other conventions (referred to as the OneGeology profile).  The following is a checklist for the validation process.

## Validation

Using the [WMS](https://github.com/OneGeology/TechnicalDiscussion/wiki/Glossary#WMS) [endpoint](https://github.com/OneGeology/TechnicalDiscussion/wiki/Glossary#endpoint) as the URL.

VALIDATION: Does the WMS show any layers / information when imported as an external service in the [portal](http://portal.onegeology.org/OnegeologyGlobal/)?

YES (service is public, has valid GetCapabilities and using correct ports)

VALIDATION: Do the OneGeology layers load?

YES (layers are public, no data issues, EPSG:4326 supported)

EXTRA: Do the OneGeology layers have a GetFeatureInfo response?

Does it give useful information, does it show GeoSciML, or ERML attribution (using HTTP-URIs vs URNs)

EXTRA: Do the OneGeology layers have a legend (is it meaningful?)

Looking at the GetCapabilities response [endpoint]service=WMS&request=GetCapabilities&

(Browser / oXygen)

VALIDATION: Do the OneGeology layers have the REQUIRED cataloguing keywords?

OneGeology
Geographic (as appropriate)
service provider
data provider

EXTRA: Do the OneGeology layers have the DESIRED cataloguing keywords?
topic
date
thematic
portrayal (as appropriate)

VALIDATION: Do the OneGeology layers have appropriate TITLES?

VALIDATION: Do the OneGeology layers have appropriate ABSTRACTS?
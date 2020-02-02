#  Background

Before a service can be registered in the portal, it is checked that it conforms to a set of metadata and other conventions (referred to as the OneGeology profile).  The following is a check-list for the validation process.  A public working service whose service metadata and OneGeology layers metadata pass all the checks marked **VALIDATION** below, will be register-able in the portal. Checks  marked as **Extra** are not required, but highly recommended.

# Validation

## OneGeology Portal tests

Using the [WMS](https://github.com/OneGeology/TechnicalDiscussion/wiki/Glossary#WMS) [endpoint](https://github.com/OneGeology/TechnicalDiscussion/wiki/Glossary#endpoint) as the URL.

### VALIDATION (service)

Does the WMS show any layers / information when imported as an external service in the [portal](http://portal.onegeology.org/OnegeologyGlobal/)?

YES (service is public, has valid GetCapabilities and using correct ports)

### VALIDATION (layers)

Do the OneGeology layers load?

YES (layers are public, no data issues, EPSG:4326 supported)

### VALIDATION (layers)

Do the OneGeology layers have a legend (is it meaningful?)

> We require you to have some sort of legend to accompany your map data. If you are using the latest
version of MapServer server, this will be created for you automatically using the inbuilt SLD capability.
If your WMS server is not SLD capable, or if you have a complex legend, you may add the LegendURL
manually in your GetCapabilities response document.

### Extra (layers)

Do the OneGeology layers have a GetFeatureInfo response?

Does it give useful information, does it show GeoSciML, or ERML attribution (using HTTP-URIs vs URNs)

## Profile checks

Some of these checks can be done in the portal too

Looking at the default GetCapabilities response [endpoint]service=WMS&request=GetCapabilities& using a browser or specialist software tool like oXygen

### VALIDATION (layers)

Do the OneGeology layers have the REQUIRED cataloguing keywords?

OneGeology

> The Keyword "OneGeology" must be present to be able to search for services and layers with this
keyword. 

_Geographic keywords (as appropriate)_

> Continent:                          continent@value       Required

> Subcontinent:                       subcontinent@value    Conditional

> Geographic area (usually country):  geographicarea@value  Required

> State(Region or province):          subarea@value         Conditional

The values for Continent, Subcontinent and Country must be taken from the United Nations (UN) list: http://unstats.un.org/unsd/methods/m49/m49regin.htm 

_Provider keywords_
> Service provider:                   serviceprovider@value Required

> Data provider:                      dataprovider@value    Required

### VALIDATION (layers)

Do the OneGeology layers have appropriate TITLES?

> The titles should contain the following components which are explained in more detail below: [Geographical extent] of the data in the layer, then [Data owner organization] (not service provider), then [Language code] (if more than one language being provided), then [Scale], then [Theme].

### VALIDATION (layers)

Do the OneGeology layers have appropriate ABSTRACTS?

> You must provide a description of your layer data. You may wish to include other metadata, such as
information about your organization and other data you make available. You may also wish to include a
statement on access constraints.

### VALIDATION (service)

Does the OneGeology service have an appropriate ABSTRACT?

> Information about the service and general information about the map data served in the layers. You may also use this to field to describe the data owner organization, and its goals within OneGeology etc. You can also include in this section information about the scale layering of your service, and any other information that is not automatically extracted / viewable by the OneGeology Portal (or indeed any other client software). 

### VALIDATION (service)

Does the OneGeology service have an appropriate ACCESS CONSTRAINTS information?

> Information about who is allowed to use the data served by the WMS, and for what purpose they can use it for. Remember your WMS is available to any application that is able to access the Internet, not just through the OneGeology Portal.
For clarity to any potential users, it is recommended (within the OGC specifications) that you explicitly state when there are no access constraints on the using the service using the word "none".

> Note too that there is no "AccessConstraints" metadata applicable at the layer level. If you need to define different access constraints for different layers in your service you will need to define these differences in the service level metadata.

### Extra (layers)

Do the OneGeology layers have the DESIRED cataloguing keywords?

> Layer (Data set) date:              DS_DATE@value

> Layer (Data set) topic category:    DS_TOPIC@value        (one or more as appropriate)

The topic category is taken from the ISO 19119 topic category listing. A good reference to the categories and what they represent is found at: https://gcmd.nasa.gov/add/difguide/iso_topics.html.

_Thematic keywords_

thematic@value

One or more from http://www.onegeology.org/wmsCookbook/appendixI.html using exact spelling (correct case).

_Portrayal keywords (as appropriate)_

For those GeoSciML-Lite and ERML-Lite WMS that support SLD resymbolization

Geosciml_portrayal_age_or_litho_queryable...

### Extra (service)

Does the service metadata have the MD keywords?

Example:

MD_DATE@2019-06-15

MD_LANG@ENG

# Structure Guide

+ Service
+ -- Name
+ -- Title
+ -- Abstract ~ THERE MUST BE AN APPROPRIATE ABSTRACT
+ -- KeywordList
+ -- + -- Keyword ~ This block of keywords might include MD_ (metadata about the service) keywords
+ -- + -- Keyword ~ might include other keywords to describe the service (not the data served)
+ -- + -- Keyword ~ All keywords here are optional
+ -- + -- Keyword ...
+ -- ...
+ -- Fees
+ -- AccessConstraints ~ MUST have appropriate ACCESS CONSTRAINTS information. By reading this you should be in no doubt as to whether you can or can't use the service for your needs.
+ Capability
+ -- Request
+ -- Exception
+ -- ...
+ -- Layer ~ this is the root layer, it shares some of the same information as the service, and can generally be ignored
+ -- + -- Name
+ -- + -- Title
+ -- + -- Layer ~ For the service to register-able, at least one of the layers needs to have a OneGeology keyword, the keywords makes it a OneGeology layer to be validated as below: 
+ -- + -- + Name ~ Recommendations but no requirements
+ -- + -- + Title ~ MUST match requirement
+ -- + -- + Abstract ~ Must be provide useful information about the layer (data)
+ -- + -- + KeywordList
+ -- + -- + -- Keyword ~ OneGeology
+ -- + -- + -- Keyword ~ A set of Geographic keywords appropriate to the location of the service (check the keywords match the extent for the layer and come from the UN listing
+ -- + -- + -- Keyword ~ Provider keywords
+ -- + -- + -- Keyword ~ May have any other keywords
+ -- + -- + -- Keyword ~ Ideally a set of thematic keywords. If _thematic@_ keywords are used, check that they match the CaSe of the word in the keyword list.

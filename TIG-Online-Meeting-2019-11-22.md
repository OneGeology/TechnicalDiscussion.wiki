# OneGeology Technical Implementation Group Online Meeting 22 November 2019

Online meeting held using GoToMeeting 22nd November 2019 from 10:00 UTC

# Present

- Aurete Pereira (LNEG)
- George Tudor (GIR)
- Grigory Brekhov (VSEGEI)
- Jouni Voullo
- Ollie Raymond
- Mesfin Wubeshet Gebremichael (until 10:56)
- Tomas Lindberg
- Eric Boisvert
- Evgeniy Kovalenko
- Urszula Stepien
- James Passmore
- Marcus Sen
- Krivic 
- Marcin

# Apologies

- Dave Soller (USGS)
- Nicolas Mauroy (BRGM)

# Discussion

We will go through Forge issues but not everyone has password at the moment. There was some discussion during the meeting of moving to GitHub issues. Those who expressed an opinion were in favour.

Eric B noted some pages about moving issues from Redmine to GitHub: https://blogs.harvard.edu/rprasad/2014/07/10/moving-from-redmine-to-github-issues/, https://github.com/qgis/QGIS-Enhancement-Proposals/issues/141
 
# Forge issues
-	13909	Demande	Commentaire	Bas	GeoSciML-Portrayal request to Brazil (GeoServer) is broken
    - Still testing
-	13925	Demande	Commentaire	Normal	Search by keyword (where keyword is a phrase) doesn't work 
-	14040	Demande	Commentaire	Normal	Double check that the INSPIRE variant of the age and lithology generated SLD request match the final agreed HTTP-URI's
    - Couldn't test successfully, still needs investigation
-	14324	Demande	Commentaire	Haut	SLD request to a MapServer service is broken
-	16387	Demande	Nouveau	Normal	Add stats on "which url/WMS/layer" is loaded by whom
-	18382	Demande	Commentaire	Normal	Update Portal to query GeoSciML v4.1 services
    - Portal supposed to have been upgraded to deal with v4.0 and v4.1 depending on keyword service provider inserts but not successfully tested yet.
-	20632	Demande	Commentaire	Immédiat	Can't load any layers in the portal following upgrade to new GeoNetwork...
-	20639	Demande	Commentaire	Bas	Trying to load a map (service/layer) from the catalogue always fails
    - This is trying to add to the GeoNetwork map (GeoNetwork functionality) and doesn't work but it is confusing for users anyway who might expect this to add the map to the OneGeology portal display
-	20877	Demande	Résolu	Bas	OneGeology portal is sending non-valid GetCapabilities requests
-	21255	Demande	Commentaire	Normal	GetFeatureInfo response with JavaScript content does not display
    - This is a problem for a number of different cases where services want to provide different functionality like graphs etc. IFRAME doesn't work, maybe having a different mime type for GetFeatureInfo response would help? Services are supposed to be general and can't be too constrained just for OneGeology Portal consumption. (Eric B later pointed to http://gin.gw-info.net/service/gin/wms/mediator/gin_en?request=GetCapabilities&version=1.3.0&service=WMS as service with FGV mimetype.)
-	21469	Demande	Commentaire	Normal	External service with Geosciml_lite_age_or_litho_queryable_2 keyword doesn't show thematic analysis tool
    - Slight inconsistency in the way different server software accept SLD requests. Need to read both WMS and SLD specs to understand exactly what is correct but, as things stand, we have to use different keywords to tell the portal which request to use. General discussion: this is burdening services with too specific OneGeology keyword requirements. Ollie Raymond suggested maybe just asking providers to specify what software and version. they are using in keywords which is a general attribute and the portal can decide how to handle different software. Also the SLD queryable etc. ones might be clearer just by saying it is a geosciml lite or erml lite service? ACTION: reconsider use of keywords to make clearer and less of a burden on providers and less 1G specific configuration Should we just say some functionality can't be consistently implemented with the current state of software standards support?
-	21852	Demande	Résolu	Normal	New Portal Dec 2018: Layer Analysis Reset button doesn't work
    - Tested during meeting; it does work but just takes a very long time.
-	21899	Demande	Commentaire	Normal	New portal (mapClient) not requesting new data
    - Maybe this is just tiled behaviour and Open Layers doesn't think it needs to get higher resolution tile until bigger zoom than QGIS
-	22186	Demande	Résolu	Normal	Changing projection results in non-display of layers that should be visible
    - Needs checking. Checking during meeting; it seems only to show part of the data set. Eric B suspects it is to do with going from +179 to -179 longitudes. Eric B thinks his colleague in NRCAN solved by having the dataset stored in a polar projection natively and a separate stored dataset in lon-lat. These could be put in a group layer with different rules for which displayed. ACTION: Could Heryk from NRCAN put his solution on OneGeology GitHub pages. Initially post an issue in [Technical Discussio repo](https://github.com/OneGeology/TechnicalDiscussion/issues)
-	22188	Demande	Nouveau	Normal	Add ability to upload KML,shapefile, or GeoPackage 
    - Meeting agreed was a good idea. Shapefile still much more common than GeoPackage. Hiran suggested adding CSV as well.
-	22199	Demande	Commentaire	Normal	Control buttons have moved in staging portal
    - Asked meeting what they thought of the new layout. No major problems with it. Ollie Raymond pointed out that when you try to import a layer the "Add selected layers" (currently says "Import selected layers" but would be better to use the same as in other tab) button should be locked and not go right to bottom of list (in similar way to way it happens in other tab when a service has large number of layers. (E.g. try https://map.bgs.ac.uk/arcgis/services/AGA/BGS_Groundwater/MapServer/WmsServer?) Ollie said they have a general rule that buttons for importing/adding etc. should never scroll.
-	22200	Demande	Nouveau	Normal	WCS won't show in Cesium view
    - Probably a Cesium issue because it uses CRS:84 which WCS server doesn't support? During discussion it became apparent that the globe view icon doesn't have a tool tip and not everyone had notice that the portal had that capability. ACTION. Discussed which view should be default and decided globe view should not be default.
-	22211	Demande	Nouveau	Normal	Cesium should support EPSG:3857
    - Think the software does support this so it should be a portal issue.
-	22212	Demande	Nouveau	Normal	Thematic analysis tools to support ERML queries
    - Leads to specification of a new set of service keywords! Work in progress on test version of portal http://onegeology.brgm-rec.fr/mapClient/ still buggy. Does SPARQL requests to Auscope vocabulary service. Should be aware that this vocab service may go out of service ACTION: Ollie will check whether there is a preferred service that portal should use.
-	22214	Demande	Commentaire	Normal	Globe/Cesium view
    - As discussed previously meeting disagrees with this proposal.
-	22215	Demande	Nouveau	Normal	Basemaps
    - Any comments on basemaps? Suggested "OneGeology" base map is relabelled to something more descriptive such as "Satellite with labels"
-	22216	Demande	Commentaire	Normal	Metadata inconsistancy 
    - Portal only harvests metadata at registration. If service providers change their metadata it becomes inconsistent. Should we add requirement to cookbook to tell providers to tell us when making updates or should we have regular harvesting. The latter will also have to deal appropriately with temporary service outages etc.
-	22217	Demande	Résolu	Normal	Metadata link
-	22226	Demande	Commentaire	Normal	Popup window is not on top of all other objects (staging)
    - Still a problem needing fixing.
-	22464	Demande	Commentaire	Normal	WCS coverages only showing EPSG:4326
    - 
-	22502	Demande	Commentaire	Normal	Add a way to identify services that have a simple feature WFS
    - Ollie commented that his previous suggestion about simple keywords like geosciml-lite or erml-lite would cover some cases. Australia came up with a convention. Action Ollie to find out what keyword was. Eric B pointed out that we had discussed this before https://www.seegrid.csiro.au/wiki/CGIModel/LiegeBrusselsF2F2006
> "How do we relate a WMS to a WFS and how do we relate layers to feature types? Options (i) Feature list URL in capabilities response (not sufficient?) (ii) response to optional DescribeLayer WMS request (iii) Separate OGC Catalog (registry)"


At this stage the meeting decided there was not sufficient time to go through the remaining issues so moved to more general discussion. Will look at migration to GitHub to make it more accessible to wider TIG. Then encourage other members to review the issues. Will want to come up with a labelling scheme for issues.

Hiran mentioned their move to a new data centre next March/April. May need some assistance with migration of services and also want to add a number of different kinds of data.

Discussed whether the process of checking services against the OneGeology profile can be made more efficient.

Discussed date of next "teletig". Around Feb, before IGC seems reasonable.

Discussed next Face to Face meeting. Had been thinking about IGC but don't want to go there just for TIG. Action will have a poll of best venues. Alternatives might be RDA, an OGC TIC. No one attending PDAC next year (James may be.)

Asked whether it was worth having a TIG email list; probably not.

OK to add many people from each organisation to participate in TIG. Just send details to onegeology email.

Issues not covered during meeting:

-	22524	Demande	Résolu	Normal	In LCC view no automatic datasets show in staging but 4 are advertised.
-	22947	Demande	Résolu	Normal	Link from Service URL in metadata is malformed
-	22948	Demande	Résolu	Normal	CGMW Bedrock and Structural geology does not conform to the OneGeology profile
-	23137	Demande	Résolu	Normal	Add a link to the legend
-	23197	Demande	Nouveau	Haut	Filter by age (portrayal tool) is not working
-	23806	Demande	Nouveau	Normal	Contact OGC and OpenLayers developers about adding WMC support
-	23808	Demande	Nouveau	Normal	BRGM to add the minerals portrayal tools for ERML-Lite services
-	23809	Demande	Nouveau	Normal	SLD to download
-	23818	Demande	Nouveau	Normal	Call for input on "Digital Twin" relevant standards
-	23819	Demande	Nouveau	Normal	Set up first TIG virtual meeting
-	23820	Demande	Nouveau	Normal	Put cookbook in GitHub
-	23821	Demande	Nouveau	Normal	Propose Creative Commons licence for OneGeology documentation.
-	23822	Demande	Nouveau	Normal	Propose Open Source licence for Portal code
-	23823	Demande	Résolu	Normal	Make newly added layers transparent by default.
-	23871	Demande	Nouveau	Normal	Investigate link to separate window for GetFeatureInfo responses
-	23872	Demande	Commentaire	Normal	Experiment with using OpenStreetMap as background for inset overview map
-	23873	Demande	Nouveau	Normal	Consider a better icon for the overview map pop-up
-	23874	Demande	Commentaire	Normal	Experiment with making overview map automatically pop up when zoomed in.
-	23876	Demande	Nouveau	Normal	Draft policy for which layers should be automatically displayed.
-	23877	Demande	Nouveau	Normal	Make portal maintain hierarchy of geographic areas, not using parent areas from services.
-	23878	Demande	Nouveau	Normal	Drop requirement for parent geographic area keywords from OneGeology profile.
-	23879	Demande	Nouveau	Normal	Find out whether any authoritative lists of sea regions exist.
-	23880	Demande	Nouveau	Normal	Configure 1G GeoNetwork not to display "Maps" tab.
-	23881	Demande	Nouveau	Normal	Make an accessible report of amount of downtime for each service
-	23882	Demande	Commentaire	Normal	Investigate switching Portal to HTTPS
-	24068	Demande	Nouveau	Normal	KML generated (incorrectly) includes Arctic and Antarctic backdrops
-	24069	Demande	Nouveau	Normal	Export to KML OneGeology logo is missing
-	24533	Demande	Nouveau	Bas	CSW response is invalid
-	24554	Demande	Commentaire	Normal	Metadata Exchange Format (MEF) service is not available through the catalogue

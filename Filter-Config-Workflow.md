# How to create filters for a data collection

An example data collection in geoserver for this guide: <example_geoserver>/<example_workspace>:<example_layer>

A real collection would be: ga-geoserver/marine:seabed_sediments_collection

The geoserver layer is as per the WMS online resource field in the metadata record

The <example_geoserver> directory must correspond with the appropriate configuration in the AODN Portal. 
* The configuration for portal RC is in chef-private, under ``chef-private/data_bags/imos_webapps_portal_known_servers``. 
* The configuration for portal production is in the cloud-deploy github repos, under ``sample-config/ebprep_conf/applications/aodn-portal/application-values.yaml``. 

That is, the ``filtersDir`` in the snippet below must match with the <example_geoserver> directory in order for the Portal to know where to look for filters.

```

    [
        uri: 'http://example.wms.server/geoserver/wms',
        wmsVersion: '1.1.1',
        type: 'GeoserverFilterConfig',
        filtersDir: "example_geoserver_directory", 
        wpsUrl: 'http://example.wms.server/geoserver/wps'
    ],
   ```
A member of the development team will have to add the Portal config if it doesn't already exist.

The following steps can be done through the github website 

1. Create a directory called <example_geoserver> if it doesn't already exist, remembering that it must match with the Portal config as above.
1. Create a directory under <example_geoserver> called <example_workspace>
1. Create a file under <example_geoserver>/<example_workspace> called <example_layer>.xml
1. Under _Commit new file_, tick _Create new branch_ and enter a branch name
1. Enter a description for your filter config changes and click _Propose new file_
1. Make your pull request against the _test_ branch. This branch is picked up automatically by Portal RC so the changes will propagate through immediately.
1. When the changes have been tested in RC, make a pull request to the __prod__ branch in order to propagate the changes to production. 

The seven types of filters that can be displayed on the portal are:

Type | Description
--- | ---
singlestring | Dropdown box with one selectable string value. Can be typed in to search values
string | Dropdown box with selectable string values. Multiple strings can be selected. Can be typed into to search values
datetime | single Date and Time selector
datetime with wms start and wms end | Portal specific temporal selector with start and end values
geometrypropertytype | Portal bounding box spatial selector
boolean | true/false selection box
double, float, integer, int, long, short, decimal | editable numeric selector, with greater, less than and between options 


The xml file contains the filters that you want to display for the collection. You can copy the example contents below and modify them.

```
<?xml version="1.0"?>
<filters>
    <filter>
        <name>string_filter_name</name>
        <type>string</type>
        <label>String Filter Label</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>date_filter_name</name>
        <type>datetime</type>
        <label>Date/Time Filter Label</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
<!-- In the example below, temporal_filter_name must match with a field in the WFS data layer -->
    <filter>
        <name>temporal_filter_name</name>
        <type>datetime</type>
        <label>Date (UTC)</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
        <wmsStartDateName>time_coverage_start</wmsStartDateName>
        <wmsEndDateName>time_coverage_end</wmsEndDateName>
    </filter>
    <filter>
        <name>geometry_filter_name</name>
        <type>geometrypropertytype</type>
        <label>Bounding Box Filter Label</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>boolean_filter_name</name>
        <type>boolean</type>
        <label>Boolean Filter Name</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>number_filter_name</name>
        <type>double</type>
        <label>Number Filter Name</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
</filters>
``` 
Each filter can have the following elements:

Element | Description
--- | ---
name | WMS property name for the filter, this must match with the output from geoserver**
type | type of filter (string, datetime, geometrypropertytype, boolean or double) 
label | label to be displayed for filter on the Portal
visualised | whether filter applies to the map layer (true - the default) or a linked download layer only (false)
excludeFromDownload | not yet implemented

**To get the layer property names, go to
``https://geoserver-example.endpoint.com/geoserver/wms?request=DescribeFeatureType&service=WFS&version=1.0.0&typeName=<example_workspace>:<example_layer>``. Note the _name_ fields in the output which correspond to the _name_ elements in the xml file. The example layer can be either a WMS or WFS layer. Query the WMS layer to find the WMS property names for the filter. Query the WFS layer to find the property name for the portal specific temporal filter (commented in the XML example above).

An example query URL is ``https://www.cmar.csiro.au/geoserver/wms?request=DescribeFeatureType&service=WFS&version=1.0.0&typeName=aodn:Sediment_sampling`` and the associated XML output is below

```
<?xml version="1.0" encoding="UTF-8"?><xsd:schema xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:aodn="aodn.org.au" xmlns:gml="http://www.opengis.net/gml" elementFormDefault="qualified" targetNamespace="aodn.org.au">
  <xsd:import namespace="http://www.opengis.net/gml" schemaLocation="https://www.cmar.csiro.au/geoserver/schemas/gml/2.1.2/feature.xsd"/>
  <xsd:complexType name="Sediment_samplingType">
    <xsd:complexContent>
      <xsd:extension base="gml:AbstractFeatureType">
        <xsd:sequence>
          <xsd:element maxOccurs="1" minOccurs="1" name="SURVEY_NAME" nillable="false" type="xsd:string"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="STATION_CODE" nillable="true" type="xsd:string"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="TIME_COVERAGE_START" nillable="true" type="xsd:dateTime"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="TIME_COVERAGE_END" nillable="true" type="xsd:dateTime"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="BOTTOM_DEPTH" nillable="true" type="xsd:decimal"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="GEOLOC" nillable="true" type="gml:PointPropertyType"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="LATITUDE" nillable="true" type="xsd:decimal"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="LONGITUDE" nillable="true" type="xsd:decimal"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="SOURCE" nillable="true" type="xsd:string"/>
          <xsd:element maxOccurs="1" minOccurs="0" name="DEVICE_USED" nillable="true" type="xsd:string"/>
        </xsd:sequence>
      </xsd:extension>
    </xsd:complexContent>
  </xsd:complexType>
  <xsd:element name="Sediment_sampling" substitutionGroup="gml:_Feature" type="aodn:Sediment_samplingType"/>
</xsd:schema>
```

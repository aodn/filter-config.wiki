# How to create filters for a data collection

An example data collection in geoserver for this guide: <example-geoserver>/<example_workspace>:<example_layer>
A real collection would be: ga-geoserver/marine:seabed_sediments_collection
The geoserver layer is as per the WMS online resource field in the metadata record

1. Create a directory called <example-geoserver> if it doesn't already exist
1. Create a directory under <example-geoserver> called <example_workspace>
1. Create a file under <example-geoserver>/<example_workspace> called <example_layer>.xml

The xml file contains the filters that you want to display for the collection. You can copy the example contents below and modify them.

```
<?xml version="1.0"?>
<filters>
    <filter>
        <name>data_centre_name</name>
        <type>string</type>
        <label>Data centre name</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>platform_number</name>
        <type>string</type>
        <label>Platform Number</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>juld</name>
        <type>datetime</type>
        <label>Time</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>position</name>
        <type>geometrypropertytype</type>
        <label>Bounding Box</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
    <filter>
        <name>profile_processing_type</name>
        <type>string</type>
        <label>Realtime/Delayed</label>
        <visualised>true</visualised>
        <excludedFromDownload>false</excludedFromDownload>
    </filter>
</filters>
``` 

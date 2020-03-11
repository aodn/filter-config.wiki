## Deploy and test new external data collection
1. Ensure the portal configuration is correct for the external geoserver. 
   
   The configuration for portal production is in the cloud-deploy github repos, under ``sample-config/ebprep_conf/applications/aodn-portal/application-values.yaml``. 

   That is, the ``filtersDir`` in the snippet below must match with the <example_geoserver> directory in order   for the Portal to know where to look for filters.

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

2. If not already available, the dev team will need to run up test stack in the `external` account.

   For example:
   ``AWS_PROFILE=external-admin bin/stackman deploy -n csiro-external -p ../cloud-deploy-config/vars/aodnstack/aodnstack_csiro.yaml``

3. Go to stack geonetwork catalogue and log in as the default admin user (user: admin, password: geonetwork_admin). Go to Administration->System Configuration and tick Allow Editing on Harvested records. Then go to harvesting management and harvest the collection to be tested. In the example above, a harvester is configured by default to pull in one CSIRO record. Check the privileges on the harvested records to make sure it appears in the portal. 

4. Follow the steps in https://github.com/aodn/filter-config/wiki/Filter-Config-Workflow to create the filter config xml for the new collection. Changes committed to the `test` branch will be displayed in the stack portal by default.

4. Go to the stack portal to test changes to the filter config.    
    


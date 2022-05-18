# Overview

For clients who use Gigya's [Data Store](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?) (DS), synchronization between Drupal and the Data Store is available by activating a separate module on top of the main Gigya Extension for Drupal.

The DS Sync module pulls user data from Gigya's Data Store and maps it into the user account database in Drupal.

# Installation and Implementation

To implement DC sync, follow these steps:

1.Update Drupal | <img src="https://dev.gigyademo.com/images/github/Magento2/arrow%20in%20diagram.png"> | 2.Enable Gigya DS | <img src="https://dev.gigyademo.com/images/github/Magento2/arrow%20in%20diagram.png"> | 3.Configure DS Settings |
---- | ---- | ---- | --- | ---- | 

# 1. Update Drupal
Open [https://www.drupal.org/project/gigya](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fwww.drupal.org%2Fproject%2Fgigya)Information published on non-SAP site, download the most recent release for Drupal version 8 (v. 8.x.-1.5.01 and up), and install it.

# 2. Enable Gigya DS
In Drupal, in the modules configuration section, check the checkbox for **Gigya - Customer Identity Management - DS**.

# 3. Configure DS Settings

There are two configurable options in the DS sync module:

- Data extraction method - the default is to use "get" (see explanation below). You can leave the default or change it to "search".

- Field mapping - you must define which DS fields are mapped to which Drupal fields. See below.

Both these configurations are done in a YAML file in JSON format. To configure, you first export the existing configurations, then edit them and import back the file of the same name:

1. In Drupal, go to **Administration > Configuration > Development > Synchronize**.

2. Click **Export**.

3. Under **Configuration type**, select "Simple configuration".

4. Under **Configuration name**, select "gigya_ds_settings".

    The configuration appears in the configuration window. The relevant parameters are:

    - **gigya_ds_mapping** - defines the field mapping

    - **gigya_ds_use_search** - defines the data extraction method.

5. After editing the file, select the Import tab to write your changes to the database.

# Configure Data Extraction Method

You can choose between the [ds.search](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415206b370b21014bbc5a10ce4041860.html?) and [ds.get](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4151948570b21014bbc5a10ce4041860.html?) data extraction method. The default is [ds.get](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4151948570b21014bbc5a10ce4041860.html?). The ds.get method may be used if only one OID is being passed. Our recommendation is as follows:

- If you are passing one OID, use ds.get.

- If you are sending multiple OIDs or sending multiple queries to the DS database, use search.

To change the configuration from get to search, in the configuration file, change the value of the **gigya_ds_use_search** parameter to "true":

        gigya_ds_use_search: true

# Field Mapping

The matching of a DS field to a Drupal one is done in JSON format. Each mapping of one Gigya field to one Drupal field is an object, and the entire field mapping definition is an array of mapping objects. Prepare your field mapping, and then import it into Drupal as described below.

Define your field mapping in the **gigya_ds_mapping** parameter according to the following guidelines:

**Example**: The following file maps the **ds.test.data** field from Gigya DS to a field called **field_custom2** in Drupal:

        [
         {
           "cmsName": "field_custom2",
           "cmsType": "string",
           "gigyaName": "ds.test.data", // In this example, "test" is the name of the table defined in DS, and "data" is the name of the field
           "gigyaType": "string",
           "custom": {
             "oid": "segments"
           }
         }
        ]

For each mapping (each object in the array), the following parameters apply:

Required | Key | Description |
| ---- | ---- | ---- |
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **cmsName** | The name of the field in Drupal. This should be identical to the **Machine name** of the field listed under Drupal **Configuration > Manage fields**. This name usually starts with 'field'. <img src="https://dev.gigyademo.com/images/github/Drupal/The%20name%20of%20the%20field%20in%20Drupal.png">
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **cmsType** | The type of the Drupal field. Accepted values are integer, string, date or boolean.
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **gigyaName** | Field in Gigya DS in the following format: **ds**.<type>.<fieldname> , where ds is fixed, and the type (table) and field name should be specified (case sensitive).<br /> > **Note**: If the field was assigned a suffix in the Gigya DS, according to the [field type](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?) (e.g., _i to denote an integer field), you should also add the suffix to the **gigyaName** field mapping. |
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **gigyaType** | The type of the [Gigya field](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/415039d070b21014bbc5a10ce4041860.html?).
 <img src="https://dev.gigyademo.com/images/github/Magento1/selected%20circle.png"> | **custom** | An array in which to specify the Data Store **oid** parameter.

> **Note**:
>
> After changing a configuration, we recommend you clear the browser cache to ensure changes go into effect. In Drupal, you can clear the cache by opening **Configuration > Performance** and selecting **Clear the cache**.

# Calling and Transforming DS Data

You can manually fetch data from the Data Store. You can also listen to specified events using a hook, and transform DS data as needed.

You can [download our sample "Gigya Client" module](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fgithub.com%2Fgigya%2Fdrupal_gigya_client%2Fblob%2Fmaster%2Fd7%2Fgigya_client.module)Information published on non-SAP site, and install according to [Drupal's documentation](https://help.sap.com/docs/link-disclaimer?site=https%3A%2F%2Fwww.drupal.org%2Fnode%2F1897420). For example, **gigya_client_fetch_ds_data_only** is a demo function that demonstrates how to fetch data from Gigya's Data Store; and the **gigya_client_gigya_ds_data_alter** hook maps the data of the "abc" array to the "d" field (e.g. when converting 3 fields that denote day, month and year, to one date field).

> **Tip**
>
> Review the code and use the module as a reference for your own hook implementations.

# Available Actions 

Name | Parameters | Description
-- | -- | --
gigya_client_fetch_ds_data_only |   | Function that fetches DS data for the current UID.
gigya_client_gigya_ds_data_alter | **$ds_data** | Hook that enables changing the DS data array.



# Description
This page outlines the changes in the legacy releases of the Gigya Drupal GConnector.  

**For the change log of all recent releases, see the [Releases](https://github.com/gigya/drupal8/releases?page=1) page of this repository.**

# Latest Version
- For the latest available version, with release notes and downloadable assets, see the [Releases](https://github.com/gigya/drupal8/releases?page=1) page. 
## Version 1.9.1 - August 29, 2025
When the Gigya Authentication Mode is configured to User/Secret, the request to Gigya will exclude the include 'id_token' parameter from the payload. As a result, Gigya will not return the 'id_token'.

# Previous Open Source Versions
- For the list of previous versions available on Github, with release notes and downloadable assets, see the [Releases](https://github.com/gigya/drupal8/releases?page=1) page. 

# Historic Versions
The below are historic versions, prior to the GConnector being released as Open Source, for which downloadable assets no longer exist. They are listed here for reference only. For all newer releases of versions 8.x-2.0 and above, see the releases page of this Github repo [here](https://github.com/gigya/drupal8/releases?page=1). 


## Version 8.x-1.7 - May 14, 2017
- The Drupal 8 GConnector now supports syncing data with Gigya's Data Store. For more information, see [Drupal 8 - Data Store Sync](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/41510b5870b21014bbc5a10ce4041860.html?).
## Version 8.x-1.5 - April 18, 2017
- When syncing identity data between Gigya and Drupal, the [UID-based sync](https://help.sap.com/docs/SAP_CUSTOMER_DATA_CLOUD/8b8d6fffe113457094a17701f63e3d6a/4157d5d370b21014bbc5a10ce4041860.html?) now uses the emails stored in the loginID and not those in profile.email.
- profile.email has been removed from the field mapping.
## Version 8.x-1.4 - February 22, 2017
- Bug fixes
## Version 8.x-1.3 - November 24, 2016
- Security updates
- Bug fixes
- Compatibility with Drupal 8.2.3
- Compatibility with PHP 7.0.12
## Version 8.x-1.2 - November 13, 2016
- Bug fix - PHP wrapper: Now compatible with Drupal 8.2.x and with PHP 7.
# June 28, 2022
[FE Version 2.31.1](#fe_version2311)
[BE Version 4.18.1](#be_version4181)

# February 23, 2022
[BE Version 4.17.7](#be_version4177)

# January 19, 2022
[FE Version 2.30.5](#fe_version2305)

# October 8, 2021
[FE Version 2.30.4](#fe_version2303)
[BE Version 4.17.6](#be_version4172)

# September 30, 2021
[FE Version 2.30.2](#fe_version2302)
[BE Version 4.17.1](#be_version4171)

# September 18, 2021
[FE Version 2.30.1](#fe_version2301)
[BE Version 4.16.3](#be_version4163)

# August 31, 2021
[FE Version 2.29.3](#fe_version2293)
[BE Version 4.16.2](#be_version4162)

# August 26, 2021
[FE Version 2.29.2](#fe_version2292)

# July 29, 2021
[Version 2.29.1](#version2291)
# July 14, 2021
[Version 2.28.1](#version2281)
# June 29, 2021
[Version 2.27.1](#version2271)
# June 1, 2021
[Version 2.26.1](#version2261)
# May 24, 2021
[Version 2.25.5](#version2255)
# May 11, 2021
[Version 2.25.4](#version2254)
# April 27, 2021
[Version 2.25.3](#version2253)
# April 20, 2021
[Version 2.25.2](#version2252)
# April 19, 2021
[Version 2.25.1](#version2251)
# March 30, 2021
[Version 2.24.1](#version2241)



---------------------------


# Alpaca-E AMI System
## Version2241
Version 2.24.1 released with the following new functions, updates, and bug fixes:

* Timezone:
	* The timezone is added to the cache, and the settings are not lost after re-login;
	* Changed Timezone Style;
* Changed Pending Style while loading to new pages or submitting;
* Remove "Push Data Log" in Meter Messages page;
* Added Version Number in login page;
* Changed Message Detail page to dynamically display different types of message;
* Changed to daily report in Meter Details page;
* Changed Meter Details page;

## Version2251
Version 2.25.1 released with the following new functions, updates, and bug fixes:

### New Functions
* Integrated GPRS protocol into Alpca-E AMI Software;
* Added Release Notes function;
* Integrated GPRS meter together while Import/Export;
* Defined fileds while push data to thirdparty (API);
### Updates
* Dashboard
	* Replaced "deveui" with "Name" in Latest Message;
	* Replaced "deveui" with "Name" in Latest Alert;
* Meter Register
	* Updated available fields in list page:
	![Meter list](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/3142cb9cf3245296986ca1c57c9a5f041823f642/Photo%20Warehouse/20210419/Meter%20list.png)
	* Updated search with "Name" only;
	* Updated Templates to two files (GPRS, LoRaWAN);
* Add Meter
	* Updated Add Meter page to three kinds:
	![GPRS](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/313696d58c3a5411268cdbdc2283883c3f605113/Photo%20Warehouse/20210419/GPRS.png)
	![LoRaWAＮ ABP](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/313696d58c3a5411268cdbdc2283883c3f605113/Photo%20Warehouse/20210419/LoRaWAN%20ABP.png)
	![LoRaWAN OTAA](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/313696d58c3a5411268cdbdc2283883c3f605113/Photo%20Warehouse/20210419/LoRaWAN%20OTAA.png)
* Meter Details
	* Updated Meter Details page UI:
	![Meter details](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/28b66976d73c44b146bd45abe6c4cb89b2c8dcd1/Photo%20Warehouse/20210419/Meter%20detail.png)
	* Updated Meter Reading Report to monthly report;
* Meter Messages
	* Updated Meter Messages page UI and fields:
	![Meter messages](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/43de724c36f449f07c7da8ff163b622e6c160013/Photo%20Warehouse/20210419/Meter%20messages.png)
### Bug Fixes
* Usage Report
	* Fixed time logic: FROM date <= TO date;
	* If FROM date = TO date, the report shows the specified date's;
* Fixed access control function;
* Fixed Latest Message auto-updating logic.
## Version2252
Version 2.25.2 released with the following updates, and bug fixes:

### Updates
* Deleted devices in dashboard map if don't have geoinformation;
* Deleted SYNC button in the dashboard;
### Bug Fixes
* Updated memory cache for dashboard;
* Fixed decimal fields while single add/edit meter and batch import. Null value, INT value are acceptable.

## Version2253
Version 2.25.3 released with the following new functions, updates, and bug fixes:

### New Functions
* Added downlink confirm windows in Meter Register page;
* Added search by Deveui/GPRS address function;
* Added token field in user profile page;
### Updates
* Deleted "DeviceID" field in Push Data Log page;
* Changed field name from "devEUI" to "Name" in Messages page;
* Changed DELETE button UI;
* Removed GPRS downlink;
### Bug Fixes
* Fiexed profile cache bug;
* Fixed available models bug for GPRS;
* Fixed "Customization" model bug;
* Fixed HHU message bug;
* Fixed "Modify reporting cycle" bug;
* Fixed dashboard cache bug;
* Fixed model updating bug;
* Fixed that the name does not appear in the confirmation page after import.

## Version2254
Version 2.25.4 released with the following new functions, updates, and bug fixes:

### New Functions
* Added feedback logic;

![Feedback](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/12bdcadb908590ca791138a58b8e87c586a2e9fb/Photo%20Warehouse/20210511/Feedback.png)
* Added user icon;
### Updates
* Updated some UI and names;
* Updated permission logics;
### Bug Fixes
* Fixed font bug;
* Fixed meter migration between companies.

## Version2255
Version 2.25.5 released with the following new functions, updates, and bug fixes:

### New Functions
* Added company switching function in mobile end;
### Updates
* Changed time format to "YYYY-MM-DD hh:mm:ss";
* Changed X/Y axis display;
### Bug Fixes
* Fixed push to third-party bug, lacked battery indicator for LoRaWAN & HHU.

## Version2261
Version 2.26.1 released with the following new functions, updates, and bug fixes:

### New Functions
* Integrated NB-IoT communication into Alpaca-E AMI System;
### Updates
* Added search by IMEI (NB-IoT) in Meter List page;
### Bug Fixes
* Fixed bug for analytic reports which superadmin access.

## Version2271
Version 2.27.1 released with the following new functions, updates, and bug fixes:

### New Functions
* Added "Diameter" attribute;
* Added "Tag" attribute;
* Added "Space" function;
* Added "Filter/Sorting" function in meter list page;
### Updates
* Updated HHU time zone auto adjust function;
* Updated monthly report UI;
* While refresh website, the selected company won't change;
* Updated import templates for LoRaWAN, GPRS, NB-IoT devices;
### Bug Fixes
* Fixed attributes bugs;
* Fixed NB-IoT meter "0" reading bug;
* Fixed GPRS meter wrong reading bug;
* Fixed company bounding error while editing meter.

## Version2281
Version 2.28.1 released with the following new functions, updates, and bug fixes:

### New Functions
* Added Spanish version;
* Added counter column in Meter List page;
### Updates
* Optimized the speed when switching companies.

## Version2291
Version 2.29.1 released with the following new functions, updates, and bug fixes:

### New Functions
* Added report export function;
* Added filter function in report/advanced map page;
* Added advanced map function;
* Added individual report;
### Updates
* All month values are presented in shorthand;
* Return to the dashboard by default while switching between companies;
* The report query and export function can only view/export 31-day data (by day) or 10-year data (by month).

## FE_Version2292
Frontend Version 2.29.2 released with the following bug fixes:
### Bug Fixes
* Fixed report bug in "Meter Detail" page.

## FE_Version2293
## BE_Version4162
Frontend Version 2.29.3 and Backend Version 4.16.2 released with the following new functions, updates, or bug fixes:
### New Functions
* Add sidebar while loading batch quantity in same GEO location;
* Add new meter type: B95 VPW;
### Updates
* Update UI;
* Default loading function in "Usage" page changed to byMonth;
* Redirect to homepage if user changes the language;
* Update pagination function in "Comapny" & "Gateway" pages.

## FE_Version2301
## BE_Version4163
Frontend Version 2.30.1 and Backend Version 4.16.3 released with the following new functions, updates, or bug fixes:
### New Functions
* Added Dark theme;
![Dark Theme](https://github.com/fg0578/Bove-Alpaca-E-AMI-System/blob/db17f98d7795c9c3c6137ce5cffb4ede3eef95c6/Photo%20Warehouse/20210918/Dark%20Theme.png)
* Added tooltip in [Add Meter] page;
* Added notification mail option (default format) to the newly created user.


## FE_Version2302
## BE_Version4171
Frontend Version 2.30.2 and Backend Version 4.17.1 release the following new functions, updates, or bug fixes:
### New Functions
* Added new gateway model: Mbus DTU. Mbus DTU is used and only reads the Mbus meter. One Mbus DTU can be connected to multi Mbus meters, and after the connection is established, all Mbus meters should be deleted before deleting the Mbus DTU.
* Added new meter communication: Mbus.
### Updates
* Removed batch import in gateway page.


## FE_Version2304
## BE_Version4176
Frontend Version 2.30.4 and Backend Version 4.17.6 release the following new functions, updates, or bug fixes:
### Bug Fixes
* Change schedule interval to 30 minutes;
* Remove gateway ID for Mbus DTU;
* Show MAC Address of Mbus DTU in "Gateway List" page;
* Fix bug while register Mbus meter;
* Fix gateway pagination bug.

## FE_Version2305
Frontend Version 2.30.5 releases the following new functions, updates, or bug fixes:
### Updates
* The front end has added the mobile phone adaptation.

## BE_Version4177
Backend Version 4.17.7 release the following bug fixes:
### Bug Fixes
* Fix error indication on the meter details page.

## FE_Version2311
## BE_Version4181
Frontend Version 2.31.1 and Backend Version 4.18.1 released with the following new functions, updates, or bug fixes:
### New Functions
* Added a valve control state(75%close)
### Updates
* Update Meter Detail/Overview UI;
Welcome to the com.castsoftware.uc.AppDiscovery wiki!

Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.
The extension is published under GNU LGPL v3 open source license

## **Introduction**

This extension provides a consolidated app discovery report. It manages the following aspects:
* File extensions and their file count delivered
* Technology/Framework Identified
   → Above details are obtained from DMT reports
* DB Artifacts and their count
* List of System Entry Points
* List of Custom Entry points
* List of System End Points
* List of Custom End points
       → Above details are obtained based on analysis results and data present in knowledge base
* TCC configuration file to be used for configuring transactions 
     → Above file is generated based on system/custom entry/end points identified in above set



##  In what situation should you install this extension?
1. When you have to share the application architecture details with application team
2. When you want to understand the frameworks used by the application.
3. When the scope of analysis is to cover function points 

## Use cases
This extension provides the following support:
* **Agile Onboarding** : a green tick indicates that this extension can be used in accounts with Agile Onboarding use case which needs quick TAT to app team.
* **Standard Onboarding (transactions):** a green tick indicates that this extension can be used in account with Standard Onboarding use case with transaction configuration in scope.
* **Quality analysis:** a red cross indicates that this extension should not be used when the scope of analysis.





**CAST AIP compatibility**

This extension is compatible with:
CAST AIP 8.3.x and above

**Dependencies with other extensions**

This extension does not have any dependency on any other extension





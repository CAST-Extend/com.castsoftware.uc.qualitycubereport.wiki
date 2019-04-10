Welcome to the com.castsoftware.uc.qualitycubereport wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        

The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This extension allows to export the quality rules from https://technologies.castsoftware.com Rest API into an Excel report

<a name="situation"></a>
# In what situation should you install this extension?
When you want to generate an Excel report containing the list of quality rules for the CAST AIP plateform or product extensions quality rules

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions 8.2.x and 8.3.x  
<a name="supporteddbms"></a>
# Supported DBMS servers
N/A

<a name="configuration"></a>
# Configuration instructions

Once registered, you need to configure the batch file before running the extraction process.

<a name="operation"></a>
# Operation instructions
Requires a Java runtime 8

Edit start_qualitycubereport.bat file :
If you don't have JAVA_HOME env variable already defined, define the JAVA_HOME    
- Configure below variables :    
   * LOOKUPEXTENSIONS : (optional) set to -lookupExtensionsDetails is you want to retrieve the product extensions quality rules
   * LOOKUPQRDETAILS: (optional) set to -lookupQualityRuleDetails  if you want to retrieve more details on the quality rules (Quality rules Standards). This is taking more time to extract these data
   * AIPVERSION : (optional) AIP platform version. If empty, the last AIP platform quality rules will be extracted. Example : 8.3.8_1811
   * FILTEREXTENSIONVERSION : -filterExtensionsVersion=LAST|ALL, default = LAST. Which extensions version quality rules to extract : only the last version, or all versions 
    
- Run the batch file and open the Excel file generated

<a name="expect"></a>
# What results can you expect?
1 Excel file containing the list of quality rules for CAST AIP plateform selected (last one, or the one selected)    
+ the list of quality rules for all extensions (if the option is selected),     
either for all versions available or for last version only,     
including or not the quality rules additional information (if the option is selected)    
Only for the central schemas listed in the parameter CENTRALSCHEMAS value.    

<a name="links"></a>
## Links
N/A
<a name="rules"></a>
## List of quality rules
N/A

<a name="knownIssues"></a>
# Known issues
- none

<a name="limitations"></a>
# Limitations and potential enhancements
- The quality rules health factors or technical criteria are not extracted in this version
<a name="rn"></a>
# Release Notes
## Version 1.0.3
* Added for each quality rule a URL pointing to the rule documentation, example : https://technologies.castsoftware.com/rules?s=554|qualityrules|554 
## Version 1.0.2
* Initial version published


Welcome to the com.castsoftware.labs.tools.before.after.analysis wiki!


>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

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
This is automated to extension to execute tools before/after analysis in AIP Console. Will be helpfull when an application defined in CMS is migrated to Cconsole.


<a name="situation"></a>
# In what situation should you install this extension?
If your application contains tools before/after analysis in CMS and would like to carry forward it to AIP Console when an application is migrated to AIP Console.

The Extension is covering the following use cases: 

* Tools before analysis
* Tools after analysis


<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP console versions and also CMS. It can be included even if app is analysed in CMS.


<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.
Extension creates an table app_tools_before_after_analysis  in the local schema which contains pivotal information about the pre/post prrocessor tools to be executed in console.

Update table app_tools_before_after_analysis  in the local schema.

This table contains the details of the tools to be executed.

Table columns:
* appname - corresponds to application name defined in console/CMS
* seqno - serial/order number in which tool has to be executed
* before_tool_name - Tool name which has to be executed before analysis
* before_command_text - Command text to be executed before analysis.
* before_active_status - Status of the before analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated
* after_tool_name - Tool name which has to be executed after analysis
* after_command_text - Command text to be executed after analysis.
* after_active_status - Status of the after analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated

Sample value for command text column:

'cmd /c  ''I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//RenameCompartCLI//Test//RenameCompartCLI.exe''  ''S://AIP_Node_data//Upload//param0def'' ''I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//Logs'' param0def'


Here a tool RenameCompartCLI.exe is executed which accepts the parameters. Please double apostrophe('). This is required to insert a row with text column with single quotes in the postgres table. 

Also, in the folder paths, double forward slashes are mentioned. This is to make to compatible when accessing via python.

Sample insert query:



INSERT INTO test_preproc_local.app_tools_before_after_analysis(
     appname, seqno, before_tool_name, before_command_text, before_active_status, after_tool_name, after_command_text, after_active_status)
     VALUES 
    (
'test_preproc',
        1,
'tool1',
'cmd /c  ''I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//RenameCompartCLI//Test//RenameCompartCLI.exe''  ''S://AIP_Node_data//Upload//param0def'' ''I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//Logs'' param0def',
'Y',
'',
'', 
'N'
    );

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
None

<a name="analysis"></a>
## Analysis processing

NA
<a name="checks"></a>
## Checks to be performed upon analysis

Once analysis is launched, verify the log statments BeforeApplicationExtensions*/ApplicationExtensions* if extension is executed successfully.




<a name="expect"></a>
# What results can you expect?

<a name="objects"></a>
##  List of custom objects

NA
<a name="links"></a>
## List of links between custom objects
NA

<a name="graphical"></a>
## Sample graphical view in Enlighten
NA

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements

- none

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast Labs Community.

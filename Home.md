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
This is an extension to execute tools before/after analysis in AIP Console. Will be helpfull when an application defined in CMS is migrated to Console
and you want to have these tools controlled explicitly through console.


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

Update appconfig.xml in the extension folder with the details of the tools to be execute prior or after running the analysis.

Maintain correct tags in the xml file. 

This xml filecontains the details of the tools to be executed.

XML tags
* toolsbeforeanalysis - root for defining all the tools to be executed BEFORE analysis
     * app- root corresponds to application specific tools
        * appname - application name for which tool to be execute
        * before_command_text - Command text to be executed before analysis.
        * before_active_status - Status of the before analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated
     * all- root corresponds to tools to be executed for all the applications on which extension is installed.
        * before_command_text - Command text to be executed before analysis.
        * before_active_status - Status of the before analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated
* toolsafteranalysis- root for defining all the tools to be executed AFTER analysis
     * app- root corresponds to application specific tools
        * appname - application name for which tool to be execute
        * after_command_text- Command text to be executed after analysis.
        * after_active_status- Status of the after analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated
     * all- root corresponds to tools to be executed for all the applications on which extension is installed.
        * after_command_text - Command text to be executed after analysis.
        * after_active_status- Status of the after analysis tool - possible values 'Y' - Active and 'N' - Inactive/deprecated

SAMPLE 1:

		<app>
			<appname>test</appname>
			<before_command_text>cmd /c  'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//RenameCompartCLI//Test//RenameCompartCLI.exe'  'S://AIP_Node_data//Upload//param0def' 'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//Logs' param0def</before_command_text>
			<before_active_status>Y</before_active_status>
		</app>

Here a tool RenameCompartCLI.exe is executed for the application test which accepts the parameters. 

SAMPLE 2:

		<all>
			<before_command_text>cmd /c  'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//RenameCompartCLI//Test//RenameCompartCLI.exe'  'S://AIP_Node_data//Upload//param0def' 'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//Logs' param0def</before_command_text>
			<before_active_status>Y</before_active_status>
		</all>

Here tool is executed for ALL the applications on which extension is installed.

SAMPLE 3:

		<all>
			<before_command_text>cmd /c  'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//RenameCompartCLI//Test//RenameCompartCLI.exe'  'S://AIP_Node_data//Upload//param0def' 'I://IMPLEMENTATION//Customizations//PREPROCESSOR_TOOL//Logs' param0def</before_command_text>
			<before_active_status>Y</before_active_status>
		</all>
		<all>
			<before_command_text>cmd /c dir</before_command_text>
			<before_active_status>Y</before_active_status>
		</all>

Here 1st command and 2nd command is executed for ALL the applications on which extension is installed. Order of tool execution is defined by the order in which tags are defined in the appconfig.xml.


Also, in the folder paths, double forward slashes are mentioned. This is to make to compatible when executing the COMMAND via python.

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

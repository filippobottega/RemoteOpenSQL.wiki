<div class="wikidoc">

## Introduction

Remote Open SQL Manager is a GUI for the library RemoteOpenSQLLib.

The ROS Manager lets you organize connections and run queries remotely on SAP R/3 Application Servers.

## Installation Instructions

To install the application run RemoteOpenSQLSetup.msi. Then run Remote Open SQL Manager.

Before using it you have to create a new function module named z_remote_open_sql.

To complete this task you have to connect to the target SAP R/3 application server using a SapGUI session.

To create the function module you may use SE80 or SE37 transactions. Remember to use a Developer user in a developer environment.

Type SE37 and fill the function module field with z_remote_open_sql.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/SE37.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/SE37.png width="400">
</a>

Click on Create and choose a function group where creating the new function module.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/CreateFunctionModule.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/CreateFunctionModule.png width="400">
</a>

If you want you may create the new function group and the new function module in $TMP (Locale) package. If you will transport the abap code to a production environment you will relocate code in another package.

Click save.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_Import.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_Import.png width="400">
</a>

Now you have to go to Attributes tab to change the function module Processing Type. Check Remote-Enabled Module.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_Attributes.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_Attributes.png width="400">
</a>

Go to Source Code tab. Select all text and delete it.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_SourceCodeEmpty.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_SourceCodeEmpty.png width="400">
</a>

Now go to Remote Open SQL Manager and select all text contained into Abap Code To Install tab.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/AbapCodeToInstall.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/AbapCodeToInstall.png width="400">
</a>

Copy it and past it into Source Code. Then activate it.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_SourceCode.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Z_REMOTE_OPEN_SQL_SourceCode.png width="400">
</a>

Now you have completed the ABAP code installation of Remote Open SQL solution.

## Creating a new destination

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/LogonParameters.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/LogonParameters.png width="400">
</a>

Go to Logon parameters tab.

Create a new destination and fill logon parameters.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/NewDestination.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/NewDestination.png width="400">
</a>

## Setting Options

Remote Open SQL Manager is able to export data into three type of files:

1\. Text files

2\. Excel Workbook

3\. Access Database

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Options.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/Options.png width="400">
</a>

You may let all fields empty but if you want to download and open huge text files containing millions records I suggest you to use Large Text File Viewer at [http://www.swiftgear.com/](http://www.swiftgear.com/).

## Creating a new query

Go to Remote Open SQL Queries tab.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries.png width="400">
</a>

Create a new query, for example a query to select all fields and all records of MARA (General Material Data) table.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries2.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries2.png width="400">
</a>

Actually the Remote Open SQL Grammar is under construction but you may see current syntax at Remote Open SQL Grammar tab.

<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlGrammar.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlGrammar.png width="400">
</a>

From version 1.0.3.0 you may create queries with joins, column aliases and table aliases .

## Start Query

Starting the query you will see subsequent screens:

<p>
<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries3.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries3.png width="400">
</a>
</p>

<p>
<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries4.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries4.png width="400">
</a>
</p>

<p>
<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries5.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries5.png width="400">
</a>
</p>

<p>
<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries6.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries6.png width="400">
</a>
</p>

<p>
<a href="https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries7.png">
  <img src=https://github.com/filippobottega/RemoteOpenSQL/blob/master/docs/RemoteOpenSqlQueries7.png width="400">
</a>
</p>

When query is executed you may open resulting file clicking Open Query Result button.

</div>
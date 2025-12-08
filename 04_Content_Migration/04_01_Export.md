![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

# Export Content From the Source Environment <!-- omit in toc -->

- [Introduction](#introduction)
- [Export Analytic Content using SAS Environment Manager](#export-analytic-content-using-sas-environment-manager)
- [Export Folders and Content](#export-folders-and-content)
  - [Export HR Content using SAS Environment Manager](#export-hr-content-using-sas-environment-manager)
  - [Export Visual Analytics Resources](#export-visual-analytics-resources)
  - [Export Sales Content using the sas-admin transfer CLI](#export-sales-content-using-the-sas-admin-transfer-cli)
- [Export Content not Stored in Folders](#export-content-not-stored-in-folders)
  - [Export Custom Groups with the CLI](#export-custom-groups-with-the-cli)
  - [Export CAS Libraries using CLI](#export-cas-libraries-using-cli)
  - [Export CAS Library Authorization using the CLI](#export-cas-library-authorization-using-the-cli)
- [Export Configuration: Compute Server Autoexec](#export-configuration-compute-server-autoexec)
- [Export Jobs and Flows](#export-jobs-and-flows)
  - [Export a Job Flow](#export-a-job-flow)
  - [How to identify the Job objects (OPTIONAL)](#how-to-identify-the-job-objects-optional)
  - [Identify Job Flows](#identify-job-flows)
  - [Identify Job Flows](#identify-job-flows-1)
  - [Identify Job Actions](#identify-job-actions)
  - [Export Job Flow and its Components](#export-job-flow-and-its-components)
- [Verify Transfer Packages](#verify-transfer-packages)
- [Wrap Up](#wrap-up)

## Introduction

In this exercise, you will export different types of SAS Viya 3.5 content using the various export tools and methods available. This section creates the packages of content that you will later import to the SAS Viya target environment.

1. In Remote Desktop Manager connect to `server35.demo.sas.com` using the connection `server35 - SSH`.

2. Set environment variables, authenticate to the Viya 3.5 environment and create a directory to store your packages.

    <!---
   ```bash
   source  /home/cloud-user/.bashrc
   ```
   --->

    ```bash
    export SSL_CERT_FILE=/opt/sas/viya/config/etc/SASSecurityCertificateFramework/cacerts/trustedcerts.pem
    export REQUESTS_CA_BUNDLE=/opt/sas/viya/config/etc/SASSecurityCertificateFramework/cacerts/trustedcerts.pem
    /opt/pyviyatools/loginviauthinfo.py
    mkdir -p /tmp/viyapackages
    ```

## Export Analytic Content using SAS Environment Manager

You will now export multiple Model projects from the Sales team using SAS Environment Manager. The projects will be exported from the Model Repository.

1. Logon to SAS Viya 3.5 SAS Environment Manager as `geladm:lnxsas`.  

2. Open the `Content` page and navigate to the `SAS Content > Model Repositories` folder.

3. Right-click on the `Sales` folder and select `Export`.

4. Name the package file `SalesModelRepository`. When the package is created it will be downloaded to the browsers download directory. It can take a few seconds to complete the export task.

5. View the SAS Viya package at `C:\Users\student\Downloads\SalesModelRepository.json`.

    <!--
    ```bash
    /opt/pyviyatools/exportfolder.py -f "/Model Repositories/Sales" -d /tmp/viyapackages --filename SalesModelRepository -q
    ```
    -->

## Export Folders and Content

In this section you are going to export SAS folders and content for the HR and Sales groups.  You will use Environment Manager to export the HR content and then switch to using the sas-admin transfer plug-in to export the Sales content.  While both create similar transfer packages, trying each method allows you to compare the two approaches.

### Export HR Content using SAS Environment Manager

1. Use the Applications menu to select `Manage Environment` to return to SAS Environment Manager and open the `Content` page.

2. Navigate to the `SAS Content/gelcontent/GELCorp` folder.

3. Right-click on the `HR` folder and select `Export`

4. Name the package file `HRContent`. The Viya package will be stored in the browser's download directory.

5. Click `Export` (if the export is slow you can move onto the next section and come back and check the result later.)

6. View `C:\Users\student\Downloads\HRContent.json`.

     <!--
    ```bash
    /opt/pyviyatools/exportfolder.py -f "/gelcontent/GELCorp/HR" -d /tmp/viyapackages --filename HRContent -q
    ```
    -->

### Export Visual Analytics Resources

Visual Analytics **Report Data Views** and report **templates** are stored in the folder `/Products/SAS Visual Analytics/Resources`.  In this step you will use Environment Manager to export these items into a separate package.

1. Open the `Content` page in SAS Environment Manager.

1. Navigate to the `/SAS Content/Products/SAS Visual Analytics` folder.  Right-click on the `Resources` folder and select `Export`.

1. Name the package file `VAResources` which will be stored in the browser's download directory.

1. View `C:\Users\student\Downloads\VAResources.json`.


    <!--
    ```bash
    /opt/pyviyatools/exportfolder.py -f "/Products/SAS Visual Analytics/Resources" -d /tmp/viyapackages --filename VAResources -q
    ```
    -->

### Export Sales Content using the sas-admin transfer CLI

1. Return to your Remote Desktop Manager session on **server35**.

1. Review content in and beneath the `/gelcontent/GELCorp/Sales` folder that will be exported.

    ```sh
    sas-admin --output text folders list-members --path /gelcontent/GELCorp/Sales --recursive --tree
    ```
    Expected output:
    ```log
    |—— Sales
    |  |—— Analyses
    |  |  |—— Sales Regression Analysis (report)
    |  |  |—— TemperaturevSales (report)
    |  |—— Data Plans
    |  |—— Reports
    |  |  |—— Sales Correlation (report)
    |  |  |—— Sales Forecast (report)
    |  |  |—— Sales Overview (report)
    |  |—— Work in Progress

    ```

1. Use the sas-admin CLI to determine the id of the folder `/gelcontent/GELCorp/Sales`.

    ```sh
    sas-admin --output text folders show --path /gelcontent/GELCorp/Sales
    ```
    Expected output:
    ```log
    Id                1558657c-1831-4aaf-82d4-648f487d0131
    Name              Sales
    Description
    Type              folder
    MemberCount       4
    ParentFolderUri   /folders/folders/91037eb7-77a8-42bb-8379-c7c283aa135c
    ```

1. Store the Id for `/gelcontent/GELCorp/Sales` in a variable for use later. Verify that the value matches the Id value of the output of your previous command.

    >NOTE: the command uses the JQ tool to parse the JSON output of the CLI and store the folderid in a variable. This is a common usage pattern when building scripts that leverage the CLI.

    ```bash
    folderid=$(sas-admin --output json folders show --path /gelcontent/GELCorp/Sales  | jq | jq -r  '.["id"]')
    echo $folderid
    ```

1. To export the folder and its content pass the folder id to the transfer plug-in's `export` command. Name the transfer package using the folderid of the folder we are exporting. This will make it easy to automate the retrieval of the package.

    ```bash
    sas-admin --output text transfer export -u /folders/folders/$folderid --name SalesContent$folderid
    ```
    Expected output:
    ```log
    running .......... completed
    Name    ContentType   State       Message
    Sales   folder        completed   Resource exported successfully

    The package with the ID 2219f375-a872-435b-81ed-8015d55e388c was created.
    ```

1. Store the package ID in a variable for use later.  Verify that the value matches your package ID from the previous output in your console.

    ```bash
    packageid=$(sas-admin --output json transfer list --name SalesContent$folderid | jq | jq -r '.items[]["id"]')
    ```

1. Download the package file from Viya to `/tmp/viyapackages/SalesContent.json` on **server35**. (Note there is no output from this command)

    ```bash
    echo "Download the package with id" $packageid
    sas-admin transfer download -f /tmp/viyapackages/SalesContent.json --id $packageid
    echo "Package with id" $packageid" downloaded to SalesContent.json."
    ```

1. Verify that the package file was downloaded. Notice that the CLI created the package on the Linux server.

    ```sh
    ls -al /tmp/viyapackages/SalesContent*.json
    ```

    ```log
   -rw-r--r-- 1 root root 123384 Dec  8 11:17 /tmp/viyapackages/SalesContent.json
    ```

1. FOR INFORMATION:  [pyviyatools (https://github.com/sassoftware/pyviyatools)] contains some tools that can help with content moigration. The `exportfolder` tool allows the user to pass the folder path and it exports the folder and its content to a Viya package. The command below exports the Sales folder using the tool, with the same results as the previous sas-admin commands in this section.

    ```sh
    /opt/pyviyatools/exportfolder.py -f "/gelcontent/GELCorp/Sales" -d /tmp/viyapackages --filename SalesContent -q
    ```


## Export Content not Stored in Folders

In SAS Viya, a uniform resource identifier (URI) is used to identify unique resources. The transfer plug-in of the sas-admin cli has the flexibility to be able to export based on the URI of a resource. If content has a URI it can be exported using the transfer plug-in.

### Export Custom Groups with the CLI

In this step you will use the sas-admin CLI to export the custom groups for HR and Sales modelers.

1. The first step in exporting content that is not located in folders is to determine the URIs of the objects you wish to export. One way to list URIs is to use the sas-admin plug-in that manages the type of content you want to identify. When using the sas-admin CLI, set output type to `fulljson` to list all attributes for the objects acted upon by the command.  For example, run the following command to list the JSON for all of the groups whose name contains the string **Modelers**.   Each group appears as a separate entry in the items array.  Notice also that the URI for each group is repeated in each entry in the links array. In the output, you should be able to identify the URI **/identities/groups/HRModelers** for the HR model users and **/identities/groups/SalesModelers** for the Sales model users.

    ```bash
    sas-admin --output fulljson identities list-groups --name-contains "Modelers"
    ```
    Expected output:
    ```log
    {
    "items": [
        {
            "creationTimeStamp": "2020-09-21T14:34:50.376Z",
            "description": "Members of HR who use HR model repository",
            "id": "HRModelers",
            "links": [
                {
                    "href": "/identities/groups/HRModelers",
                    "method": "GET",
                    "rel": "self",
                    "type": "application/vnd.sas.identity.group",
                    "uri": "/identities/groups/HRModelers"
                },
                {
                    "href": "/identities/groups/HRModelers",
                    "method": "GET",
                    "rel": "alternate",
                    "type": "application/vnd.sas.identity.group.summary",
                    "uri": "/identities/groups/HRModelers"
                },


    ……..more content not displayed
    ```

1. Execute the following command to create a JSON request file containing a list of the URIs for the two custom groups we want export.

    ```bash
    tee /tmp/request_modelers.json > /dev/null <<EOF
    {
    "version": 1,
    "name": "Modelers",
    "description": "Modelers",
    "items": [  "/identities/groups/SalesModelers",
                "/identities/groups/HRModelers"
         ]
    }
    EOF
    ```

    > NOTE: A single request file can contain a mix of different types of items.
    >
    > The items array in a request file can contain the URIs of any resource supported by the transfer CLI. It is therefore possible to combine URIs for reports, data plans, folders, rules, jobs, job flows, and custom groups in one single request.

1. Use the `sas-admin transfer` plug-in with the `**--request**` parameter to export a package containing the objects defined in `~/tmp/request_hrgroups.json`.

    ```bash
    sas-admin --output text transfer export --request @/tmp/request_modelers.json
    ```
    Expected output:
    ```log
    running .. completed
    Name             ContentType   State       Message
    HR Modelers      group         completed   Resource exported successfully
    Sales Modelers   group         completed   Resource exported successfully

    The package with the ID 82397b75-56de-40b3-86ae-b203edbb5dee was created.
    ```

1. Store the package id in a variable for use later.  Verify that the value matches the package id from your previous command.

    ```bash
    packageid=$(sas-admin --output json transfer list --name Modelers | jq | jq -r '.items[]["id"]')
    ```

1. Download the package to a file named `/tmp/viyapackages/modelers.json`.

    ```bash
    echo "Download the package with id" $packageid
    sas-admin transfer download --file /tmp/viyapackages/modelers.json --id $packageid
    echo "Package with id" $packageid" downloaded to modelers.json."
    ```

1. List the contents of `/tmp/viyapackages/modelers.json`.

    ```sh
    cat /tmp/viyapackages/modelers.json | jq
    ```

    ```json
    Partial Output
    {
    "id": "82397b75-56de-40b3-86ae-b203edbb5dee",
    "version": 1,
    "name": "Modelers",
    "description": "Modelers",
    "creationTimeStamp": "2021-01-12T18:56:56.927Z",
    "createdBy": "geladm",
    "modifiedTimeStamp": "2021-01-12T18:56:58.622Z",
    "modifiedBy": "geladm",
    "options": {},
    "validator": "",
    "requestedItems": [
        "/identities/groups/SalesModelers",
        "/identities/groups/HRModelers"
    ],
    "transferDetails": [
    {
      "connectors": [],
      "transferObject": {
        "id": "bf56429e-96cf-40fc-8362-eb187297a212",
        "version": 2,
        "summary": {
          "id": "SalesModelers",
          "name": "Sales Modelers",
          "description": "Members of Sales who use Sales model repository",
          "creationTimeStamp": "2020-09-21T14:34:51.420Z",
          "modifiedTimeStamp": "2020-09-21T14:34:51.420Z",
          "version": 2,
          "type": "group",
          "links": [
            {
              "method": "GET",
              "rel": "self",
              "href": "/identities/groups/SalesModelers",
              "uri": "/identities/groups/SalesModelers",
              "type": "application/vnd.sas.identity.group"
            },
            {
              "method": "GET",
              "rel": "alternate",
              "href": "/identities/groups/SalesModelers",
              "uri": "/identities/groups/SalesModelers",
              "type": "application/vnd.sas.identity.group.summary"

    ...
    ```
### Export CAS Libraries using CLI

CAS libraries are not stored in folders. There definitions are store in the CAS permstore, a file that contains the CAS metadata. CAS library definitions can be exported using the `cas` plugin of the sas-admin CLI. 

1. Use the sas-admin CLI to examine the CAS libraries for gelcontent defined in the source environment.

    ```bash
    sas-admin --output text cas caslibs list --server=* -path-contains gelcontent
    ```
    Expected output:
    ```log
    NOTE: All CAS servers will be processed because the following was specified: --server=*

    Server               Name             Source Type   Description               Scope    Path
    cas-shared-default   hrdl             PATH          gelcontent hrdl           global   /gelcontent/gelcorp/hr/data/
    cas-shared-default   hrmodels         PATH          gelcontent hr models      global   /gelcontent/gelcorp/hr/models/
    cas-shared-default   salesdl          PATH          gelcontent salesdl        global   /gelcontent/gelcorp/sales/data/
    cas-shared-default   salesmodels      PATH          gelcontent sales models   global   /gelcontent/gelcorp/sales/models/
    ```

1. Export the **Sales** CAS library into the file `/tmp/viyapackages/salescaslib.json`. The command outputs the CAS library metadata in JSON format and pipes the JSON to a file.

    ```bash
    sas-admin --output json cas caslibs show-info --name "salesdl" --server=cas-shared-default > /tmp/viyapackages/salescaslib.json
    ```

1. Since the command output is being redirected to a file, any issues with the command may go unnoticed. Verify that the export completed successfully. Use the jq query to read the output; it should return the name of the CASLIB. If it does not, review the file contents, as this likely indicates that the export process failed.

    ```sh
    cat /tmp/viyapackages/salescaslib.json | jq '.name'
    ```
    Expected output:
    ```log
    "salesdl"
    ```

1. Export the **HR** CAS library into the package file `/tmp/viyapackages/hrcaslib.json`.

    ```bash
    sas-admin --output json cas caslibs show-info --name "hrdl" --server=cas-shared-default > /tmp/viyapackages/hrcaslib.json
    ```

1. Check that the export was succesful. The jq query should return the name of the caslib. If it does not then check the contents of the file, it is likely the export failed.

    ```sh
    cat /tmp/viyapackages/hrcaslib.json | jq '.name'
    ```
    Expected output:
    ```log
    "hrdl"
    ```

### Export CAS Library Authorization using the CLI

CAS authorization settings can be exported. Use the `sas-admin` CLI to export CAS library access controls 

1. Use the CAS plug-in's `list-controls` option to export access controls for the Sales CAS library and direct the output to a JSON file.

    ```bash
    sas-admin --output json cas caslibs list-controls --server cas-shared-default --name "salesdl" > /tmp/viyapackages/salescasauths.json
    ```

2. Use the CAS plug-in's `**list-controls**` option to export access controls for the HR CAS library and direct the output to a JSON file.

    ```bash
    sas-admin --output json cas caslibs list-controls --server cas-shared-default --name "hrdl" > /tmp/viyapackages/hrcasauths.json
    ```

3. Review the contents of the authorization files.

    ```sh
    cat /tmp/viyapackages/salescasauths.json | jq
    ```

    Expected output (partial)

    ```log
    {
    "items": [
        {
        "identity": "geladm",
        "identityType": "user",
        "permission": "readInfo",
        "type": "grant",
        "version": 1
        },
        {
        "identity": "geladm",
        "identityType": "user",
        "permission": "select",
        "type": "grant",
        "version": 1
        },
        {
        "identity": "geladm",
        "identityType": "user",
        "permission": "insert",
        "type": "grant",
        "version": 1
    ...

    ```

## Export Configuration: Compute Server Autoexec

In SAS Viya 3.5, server configuration files are stored directly on the file system. In SAS Viya 4, these configurations are maintained within the SAS Infrastructure Data Server. To migrate these settings, you can copy the configuration files from the Viya 3.5 environment and load them into the Viya 4 environment using the configuration plugin of the sas-viya CLI.


1. Copy the SAS Viya 3.5 autoexec usermods. On `server35`.
   
    
    ```bash
    mkdir -p /tmp/configuration
    cp /opt/sas/viya/config/etc/compsrv/default/autoexec_usermods.sas /tmp/configuration/compute_config.json

    ```

 1. Review the file.

    ```sh
    cat /tmp/configuration/compute_config.json
    ```

    Expected output:

    ```log
    /*
    * Copyright (c) 2017, SAS Institute Inc., Cary, NC, USA, All Rights Reserved
    *
    * autoexec_usermods.sas
    *
    *    This autoexec file extends autoexec.sas.  Place your site-specific include
    *    statements in this file.
    *
    *    Do NOT modify the autoexec.sas file.
    *
    */


    # print all resolved code

    options MPRINT;

    /*formats*/
    libname slfmts '/gelcontent/gelcorp/sales/formats';
    libname hrfmts '/gelcontent/gelcorp/hr/formats';
    options fmtsearch=(slfmts hrfmts);

    /* autoexec code */
    libname findata '/gelcontent/gelcorp/finance/data/';
    libname hrlib '/gelcontent/gelcorp/hr/data/';
    libname saleslib '/gelcontent/gelcorp/sales/data/';


    ```

## Export Jobs and Flows

In Scheduling Manager we have a Job flow defined. The job flow was created from four job definitions and includes 4 job requests. The job definitions exist in folders and have been exported earlier with the rest of the folder content. In this section we will export other resources that make up the flow such as job actions and job requests.

To export a flow add all the components to a tranfer requests file and then pass to the export step in the transfer cli. 

### Export a Job Flow

1. Use the exportjobflow pyviyatool to export a single flow based on the name of the flow. The tool will navigate all the dependent objects for the flow and create a transfer request file which it then uses to export the flow and all its dependent objects to a package.

    ```sh
    python /opt/pyviyatools/exportjobflow.py -fn HRAnalysysProject_Job_Flow_001 --filename /tmp/viyapackages/HRAnalysysProject_Job_Flow_001.json -t 
    

    python /opt/pyviyatools/exportjobflow.py -fn HREmployeeSatisfactionFlow --filename /tmp/viyapackages/HREmployeeSatisfactionFlow.json -t 

    ```

    Expected output:

    ```log
    NOTE: Viya Job Flow and dependent objects HRAnalysysProject_Job_Flow_001  exported to json file /tmp/viyapackages/HRAnalysysProject_Job_Flow_001.json
    ```


### How to identify the Job objects (OPTIONAL)

1. To export job components, we need to collect the URIs for each of the job requests that we want to export.  Each job request URI will look similar with a common root and a unique hash identifying each specific job request.  The following steps will show you how to find the common root of the URI as well as the individual ID values. You have your package created so these steps are not required but are provided to show you how to do it.

### Identify Job Flows

1. Let's start by using SAS Environment Manager to list the individual ID values for each job request.  Open SAS Environment Manager and switch to the **Jobs and Flows** page.

1. In the **Scheduling** tab, add the **ID** column to the table and move it up to follow the **Name** column.

    ![Import details](images/05_04_002.png)

    The ID value is the unique identifier for each job request that will serve as the last level of the URI.

1. As an alternative, you can also use the `sas-admin job` plug-in to list the job requests and their Id’s.

    ```sh
    sas-admin -output text job requests list -limit 1000 -filter 'startsWith(name,"HR")'
    ```

    ```log
     Id                                      Name                                     Version   Description
     22c6cc7d-def4-4cc4-84ac-f2b2034129db   HRAnalysysProject_1_CreateFormatsInSAS   3         <nil>
     3542cb95-60cc-4f61-a326-52b14fd0806c   HRAnalysysProject_2_CreateDataInSAS      3         <nil>
     7503d138-1ed7-4e99-a65f-020a7189a82d   HRAnalysysProject_3_LoadFormatsInSAS     3         <nil>
     568be1c9-a797-4d55-bce7-11fc906ad85c   HRAnalysysProject_4_LoadDataInCAS        3         <nil>
    ```

1. So now that you have the unique Id for each job, you need to find the root part of the URI to combine with each Id. To get the first part of the URI, you can look at the JSON for one of the jobs and use it as an example. In order to do this you must use **-output fulljson** to see the example URI which will be visible in the **links** section of the output.  List the JSON for one of the job requests from the list above.

    ```sh
    sas-admin -output fulljson job requests  list -filter  'startsWith(name,"HRAnalysysProject_4")'
    ```

   Partial output shown below.

   ```json
         "name": "HRAnalysysProject_4_LoadDataInCAS",
                "parameters": [
                    {
                        "defaultValue": "SAS Job Execution compute context",
                        "label": "Context Name",
                        "name": "_contextName",
                        "required": false,
                        "type": "CHARACTER",
                        "version": 1
                    }
                ],
                "properties": [],
                "type": "Compute",
                "version": 1
            },
            "links": [
                {
                    "href": "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c",
                    "method": "GET",
                    "rel": "self",
                    "type": "application/vnd.sas.job.execution.job.request",
                    "uri": "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c"
                },
                {
                    "href": "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c",
                    "method": "GET",
                    "rel": "alternate",
                    "type": "application/vnd.sas.summary",
                    "uri": "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c"
                },

   ```

   Now you know that to create the URI for each of the job requests, you need to combine `/jobExecution/jobRequests/` with each one of the unique Id values.  So a complete list of the job requests we want to export looks like this:

    ```log
    "/jobExecution/jobRequests/22c6cc7d-def4-4cc4-84ac-f2b2034129db",
    "/jobExecution/jobRequests/3542cb95-60cc-4f61-a326-52b14fd0806c",
    "/jobExecution/jobRequests/7503d138-1ed7-4e99-a65f-020a7189a82d",
    "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c"
    ```

### Identify Job Flows

1. In a similar way we can get the ID of the job flow. First you can list the unique Id using the sas-admin CLI.

    ```sh
    sas-admin -output text job flows list -filter 'startsWith(name,"HR")'
    ```

    ```log
    Id                                     Name                         Version   Description
    d3931440-a853-4155-a78a-24dfb1d41550   HRAnalysysProject_Job_Flow   <nil>     HRAnalysysProject_Job_Flow
    ```

1. Now get the URI of the flow.

   ```sh
   sas-admin -output fulljson job flows list -filter 'startsWith(name,"HRAnalysys")'

   ```

   Partial output below

   ```json
   {
    "items": [
        {
            "defaultJobProperties": {},
            "description": "HRAnalysysProject - Create data and formats and then load them in CAS.",
            "flowProperties": {},
            "id": "a521a725-d895-439d-99e6-4a9041b1eaa5",
            "links": [
                {
                    "href": "c/a521a725-d895-439d-99e6-4a9041b1eaa5",
                    "method": "GET",
                    "rel": "self",
                    "type": "",
                    "uri": "/jobFlowScheduling/flows/a521a725-d895-439d-99e6-4a9041b1eaa5"
                },


   ```

   So now you know that you need to export the job flow using this URI:

    ```log
    "/jobFlowScheduling/flows/a521a725-d895-439d-99e6-4a9041b1eaa5"
    ```

### Identify Job Actions

1. The last step is to use the `sas-admin job` CLI to look at the details of the flow which will help us identity the URI of each job action within the flow.  The job actions were created when the job requests were added to the flow. In the detailed output for the given flow, the job action URIs are listed in the **jobs** list.

    ```sh
    sas-admin -output json job flows show –id <flow-id>
    ```

     Partial output below.

     ```log
     "description": "HRAnalysysProject_Job_Flow",
        "flowProperties": {
            "completionLevel": "default",
            "endBehavior": "stop",
            "exitcodeStrategy": "last"
        },
        "id": "d3931440-a853-4155-a78a-24dfb1d41550",
        "jobs": [
        "/jobFlowScheduling/jobs/97f24da6-2ee1-4c56-ad20-35a20752b2d0",
        "/jobFlowScheduling/jobs/f9cbcd09-17f3-4ac3-9001-1ec458231cf9",
        "/jobFlowScheduling/jobs/f56b989d-8f84-4268-b9bb-2cb0144dc070",
        "/jobFlowScheduling/jobs/c3f41e26-5be0-4b4b-857a-57ef895554ed"

     ```

   So for our selected flow, we need to also export the following job actions:

    ```log
    "/jobFlowScheduling/jobs/97f24da6-2ee1-4c56-ad20-35a20752b2d0",
    "/jobFlowScheduling/jobs/f9cbcd09-17f3-4ac3-9001-1ec458231cf9",
    "/jobFlowScheduling/jobs/f56b989d-8f84-4268-b9bb-2cb0144dc070",
    "/jobFlowScheduling/jobs/c3f41e26-5be0-4b4b-857a-57ef895554ed"
    ```


### Export Job Flow and its Components

1.  Create a request file containing all of the URIs.

    ```bash
    tee /tmp/request_jobflow.json > /dev/null <<EOF
    {
    "version": 1,
    "name": "hrflow",
    "description": "HR Flow and Dependent Objects",
    "items": [
        "/jobExecution/jobRequests/22c6cc7d-def4-4cc4-84ac-f2b2034129db",
        "/jobExecution/jobRequests/3542cb95-60cc-4f61-a326-52b14fd0806c",
        "/jobExecution/jobRequests/7503d138-1ed7-4e99-a65f-020a7189a82d",
        "/jobExecution/jobRequests/568be1c9-a797-4d55-bce7-11fc906ad85c",
        "/jobFlowScheduling/flows/a521a725-d895-439d-99e6-4a9041b1eaa5",
        "/jobFlowScheduling/jobs/97f24da6-2ee1-4c56-ad20-35a20752b2d0",
        "/jobFlowScheduling/jobs/f9cbcd09-17f3-4ac3-9001-1ec458231cf9",
        "/jobFlowScheduling/jobs/f56b989d-8f84-4268-b9bb-2cb0144dc070",
        "/jobFlowScheduling/jobs/c3f41e26-5be0-4b4b-857a-57ef895554ed"
        ]
    }
    EOF
    ```

1. Now you can use the `sas-admin transfer` CLI with the -**-request** parameter to create an export package containing the objects defined in `/tmp/request_jobflow.json`.

    ```bash
    sas-admin --output text transfer export --request @/tmp/request_jobflow.json
    ```
    Expected output:
    ```log
    Name                                     ContentType                                     State       Message
    HRAnalysysProject_3_LoadFormatsInSAS     application/vnd.sas.job.execution.job.request   completed   Resource exported successfully
    HRAnalysysProject_4_LoadDataInCAS        application/vnd.sas.job.execution.job.request   completed   Resource exported successfully
    HRAnalysysProject_1_CreateFormatsInSAS   application/vnd.sas.job.execution.job.request   completed   Resource exported successfully
    HRAnalysysProject_2_CreateDataInSAS      application/vnd.sas.job.execution.job.request   completed   Resource exported successfully
    HRAnalysysProject_4_LoadDataInCAS        jobAction                                       completed   Resource exported successfully
    HRAnalysysProject_3_LoadFormatsInSAS     jobAction                                       completed   Resource exported successfully
    HRAnalysysProject_1_CreateFormatsInSAS   jobAction                                       completed   Resource exported successfully
    HRAnalysysProject_Job_Flow               jobFlow                                         completed   Resource exported successfully
    HRAnalysysProject_2_CreateDataInSAS      jobAction                                       completed   Resource exported successfully

    The package with the ID 16f08c5b-0af4-4744-8fe3-a0d8ce2c012f was created.
    ```

1. Store the package ID in a variable for use in downloading the package file. Verify that the value matches the package ID reported from your previous output.

    ```bash
    packageid=$(sas-admin --output json transfer list --name hrflow | jq | jq -r '.items[]["id"]')
    ```

1. Download the transfer package to a file named `/tmp/viyapackages/jobflow.json`.

    ```bash
    echo "Download the package with id" $packageid
    sas-admin transfer download --file /tmp/viyapackages/jobflow.json --id $packageid
    echo "package with id" $packageid "downloaded to jobflow.json"
    ```



## Verify Transfer Packages

1. Before moving on, verify that you have at least the following JSON files in `/tmp/viyapackages`.

    ```sh
    ls -al /tmp/viyapackages/*.json
    ```

    Expected output:
    
    ```log
    rw-r--r-- 1 root root 119641 Dec  8 12:02 /tmp/viyapackages/HRAnalysysProject_Job_Flow_001.json
    -rw-r--r-- 1 root root   5864 Dec  8 11:41 /tmp/viyapackages/hrcasauths.json
    -rw-r--r-- 1 root root    288 Dec  8 11:36 /tmp/viyapackages/hrcaslib.json
    -rw-r--r-- 1 root root  69458 Dec  8 12:05 /tmp/viyapackages/HREmployeeSatisfactionFlow.json
    -rw-r--r-- 1 root root  21234 Dec  8 11:24 /tmp/viyapackages/modelers.json
    -rw-r--r-- 1 root root   5690 Dec  8 11:41 /tmp/viyapackages/salescasauths.json
    -rw-r--r-- 1 root root    297 Dec  8 11:34 /tmp/viyapackages/salescaslib.json
    -rw-r--r-- 1 root root 123384 Dec  8 11:17 /tmp/viyapackages/SalesContent.json
    ```

1. You have completed the export process.

## Wrap Up

In this practice you exported content from SAS Viya using SAS Environment manager and the transfer plug-in of the sas-admin CLI.


![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

# Import Content  <!-- omit in toc -->
- [Introduction](#introduction)
- [Setup](#setup)
- [Make Package Files Available](#make-package-files-available)
- [Import Configuration and Data](#import-configuration-and-data)
  - [Make User-defined Formats Available](#make-user-defined-formats-available)
  - [Import Identity Information](#import-identity-information)
  - [Import CAS Libraries](#import-cas-libraries)
  - [Import CASLIB Authorization](#import-caslib-authorization)
- [Import Content](#import-content)
  - [Import HR Content using SAS Environment Manager](#import-hr-content-using-sas-environment-manager)
  - [Import Sales Content using CLI](#import-sales-content-using-cli)
  - [Automated Import from a Directory with pyviyatools](#automated-import-from-a-directory-with-pyviyatools)
  - [Import Sales Model Repository and Models in EV (OPTIONAL)](#import-sales-model-repository-and-models-in-ev-optional)
  - [Import the Job Flow in EV (OPTIONAL)](#import-the-job-flow-in-ev-optional)
- [Wrap-up](#wrap-up)

## Introduction 

In this exercise you will import content into the edu environment using both SAS Environment Manager as well as the sas-viya CLI.

## Setup

1. In a Remote Desktop Manager session on **server**, initialize environment variables to refer to the target environment and authenticate so we can use the `sas-viya` CLI.

    <!---
    ```bash
    source  /home/cloud-user/.bashrc
    ```
    --->

    ```bash
    gel_setCurrentNamespace target
    export SAS_CLI_PROFILE=${current_namespace}
    export SSL_CERT_FILE=~/.certs/${current_namespace}_trustedcerts.pem
    export REQUESTS_CA_BUNDLE=${SSL_CERT_FILE}
    /opt/pyviyatools/loginviauthinfo.py
    ```

   Make sure you are logged in on the target system which is in the **target** namespace.

    ```log
    Logging in with profile:  target
    Getting Credentials for: target.pdcesx03180.race.sas.com
    Enter credentials for https://target.pdcesx03180.race.sas.com:
    Login succeeded. Token saved.
    ```


## Make Package Files Available

The export packages you created in earlier exercises reside in either the browser's download directory on the Windows client or on **server35** as JSON files in `/tmp/viyapackages`.  When preparing to import package files, their location depends on the method you use. If you import through SAS Environment Manager, the package files must reside on the same machine as your browser. If you import using the sas-viya CLI, the package files must on the same machine as the sas-viya CLI.

1. Using Remote Desktop Manager connect `sasclient` to copy packages from the server to the client download directory.

    ```sh
    
    pscp -pw Student1 root@server35:/tmp/viyapackages/*.json C:\Users\student\Downloads\

    ```

1. Using Remote Desktop Manager connect `sasclient` Copy all files from the downloads directory to the Viya 4 Server

    ```sh
    cp -r  c:/Users/student/Downloads/*.json \\server\workshop\viyapackages
    ```
    
1. Check that packages are on the Viya 4 server
   

    ```sh
    ls -al /workskop/viyapackages
    -rwxr--r--  1 student    student    119641 Dec  8 18:26 HRAnalysysProject_Job_Flow_001.json
    -rwxr--r--  1 student    student      5864 Dec  8 18:26 hrcasauths.json
    -rwxr--r--  1 student    student       288 Dec  8 18:26 hrcaslib.json
    -rwxr--r--  1 student    student    324028 Dec  8 16:14 HRContent.json
    -rwxr--r--  1 student    student     69458 Dec  8 18:26 HREmployeeSatisfactionFlow.json
    -rwxr--r--  1 student    student     21234 Dec  8 18:26 modelers.json
    -rwxr--r--  1 student    student      5690 Dec  8 18:26 salescasauths.json
    -rwxr--r--  1 student    student       297 Dec  8 18:26 salescaslib.json
    -rwxr--r--  1 student    student    123384 Dec  8 18:26 SalesContent.json
    -rwxr--r--  1 student    student     62967 Dec  8 16:15 VAResources.json
    ```
## Import Configuration and Data

Before importing content, you should import identities, configuration, format and any data that the content depend upon.

### Make User-defined Formats Available

Several files in the HR and Sales data make use of custom SAS formats so you need to load the format definitions into CAS.  You will do this using the sas-viya CLI.

The sas-viya CLI will load the formats from a SASHDAT file that was saved from the source deployment.

1. In a Remote Desktop Manager session on `server`, load HR format files to CAS.

   ```bash
   sas-viya cas format-libraries create --server cas-shared-default --format-library hrfmts --search-order append --source-path /gelcontent/gelcorp/hr/formats/HRFORMATS.sashdat --caslib formats --su --force
   ```

2. In a Remote Desktop Manager session on **server**, load Sales format files to CAS.

   ```basg
   sas-viya cas format-libraries create --server cas-shared-default --format-library slformats --search-order append --source-path /gelcontent/gelcorp/sales/formats/SLFORMATS.sashdat --caslib formats --su --force
   ```
   Expected output:
   ```log
   The SAS format library "hrfmts" was successfully created and was appended to the end of the SAS format search order.
   ```

3. Create an autoexec to make data libraries and formats available to compute sessions.  The autoexec will be used for all compute sessions and all contexts. In later releases of Viya the compute server has lockdown enabled, add the /gelcontent path to the allowlist. This version of Viya stores autoexec files in the SAS Web Infrastructure Data Server instead of on the file system.  Just for reference, you can also create autoexecs from the Configuration page in SAS Environment Manager.

    ```bash
    tee /tmp/compute-autoexec.json > /dev/null << EOF
    {
    "items": [
    {
            "version": 1,
            "metadata": {
                "isDefault": false,
                "services": [
                "compute"
                ],
                "mediaType": "application/vnd.sas.configuration.config.sas.compute.server+json;version=1"
            },
            "name": "autoexec_code",
            "contents": "/*formats*/ \n libname slfmts '/gelcontent/gelcorp/sales/formats'; \n libname hrfmts '/gelcontent/gelcorp/hr/formats'; \n options fmtsearch=(slfmts hrfmts); \n /* autoexec code */\n libname findata '/gelcontent/gelcorp/finance/data/';\n  libname hrlib '/gelcontent/gelcorp/hr/data/';\n   libname saleslib '/gelcontent/gelcorp/sales/data/';\n /*Allow List*/  \n lockdown path='/gelcontent'; \n "
    }
    ],
    "version": 2
    }
    EOF

    sas-viya configuration configurations update --file /tmp/compute-autoexec.json
    ```
    Expected output:
    ```log
    "PATCH" "/configuration/configurations" complete from "/tmp/compute-autoexec.json".
    ```


### Import Identity Information

The first thing we will import are the identities of users and groups.  These must be present before importing rules and authorization settings. You can use the SAS Environment Manager import facility to import objects that do not exist in folders.

1. Open the `Import` page in SAS Environment Manager.

1. From the `Import` tab, open the `C:\Users\student\Downloads\modelers.json` import file.

1. You should see two custom groups listed from the package.

1. Select `Mapping`. In this case, there is nothing to map.

1. Select `Preview` and review the import summary.

1. Select `Import` to execute the import process.

1. On the `Results` screen, expand `Import Details`. In the table, add the **URI** column to the display and move it up to follow the Path column.

   > NOTE: Adding the URI column to the display helps in identifying the Viya content that is created by the import process.

   ![Import details](images/05_06_001.png)

1. Open the `Users` page and verify that the imported custom groups have been created and that the two groups have members.  In the GELCorp company, all HR users have names beginning with 'H' and all Sales users have names beginning with 'S'.  Relying on this pattern, does it look like the **HR Modelers** and **Sales Modelers** groups have appropriate members?

### Import CAS Libraries

The next thing you will import will be the CAS libraries.  The actual data files are located in persistent volumes that have been attached to the CAS Server pods.  This step will import the CAS library definitions that allow CAS to access the physical data files.

1. In Remote Desktop Manager session on `server`, import the `/tmp/viya4packages/hrcaslib.json` package file containing the HR CAS library definition.

    ```bash
    sas-viya cas caslibs create path --source-file /tmp/viya4packages/hrcaslib.json
    ```
    Expected output:
    ```log
    The requested caslib "hrdl" has been added successfully.

    Caslib Properties
    Name                hrdl
    Server              cas-shared-default
    Description         gelcontent hrdl
    Source Type         PATH
    Path                /gelcontent/gelcorp/hr/data/
    Scope               global

    Caslib Attributes
    active              true
    personal            false
    subDirs             false
    ```

1. Repeat the process to import the Sales CAS library.

    ```bash
    sas-viya cas caslibs create path --source-file /tmp/viya4packages/salescaslib.json
    ```
    Expected output:
    ```log
    Caslib Properties
    Name                salesdl
    Server              cas-shared-default
    Description         gelcontent salesdl
    Source Type         PATH
    Path                /gelcontent/gelcorp/sales/data/
    Scope               global

    Caslib Attributes
    active              true
    personal            false
    subDirs             false
    ```

1. Run the following to confirm that the **hrdl** and **salesdl** CAS libraries exist.

    ```sh
    sas-viya --output text cas caslibs list --server=* --path-contains /gelcontent
    ```
    Expected output:
    ```log
    NOTE: All CAS servers will be processed because the following was specified: --server=*

    Server               Name      Source Type   Description          Scope    Path
    cas-shared-default   hrdl      PATH          gelcontent hrdl      global   /gelcontent/gelcorp/hr/data/
    cas-shared-default   salesdl   PATH          gelcontent salesdl   global   /gelcontent/gelcorp/sales/data/
    ```

### Import CASLIB Authorization

Now that the CAS libraries exist, you can import CAS authorization rules.

1. To import caslib authorizations, use the `replace-controls` parameter on the command to overwrite the access controls for the caslibs with the settings from the JSON files.

    ```bash
    sas-viya cas caslibs replace-controls --server cas-shared-default --name "hrdl" --force --source-file /tmp/viya4packages/hrcasauths.json
    ```
    Expected output:
    ```log
    The specified direct access controls have successfully replaced the existing direct access controls on the caslib "hrdl"
    ```
    
    Do the same for salesdl.

    ```bash
    sas-viya cas caslibs replace-controls --server cas-shared-default --name  "salesdl" --force --source-file /tmp/viya4packages/salescasauths.json
    ```
    Expected output:
    ```log
    The specified direct access controls have successfully replaced the existing direct access controls on the caslib "salesdl".
    ```

1. Open the `Data` page and from the `Data Sources` list, right-click on `hrdl` and select `View authorization`.  Confirm that HR users have `Select` and **Promote** permissions and that Sales users do not have **Select** permission.

   ![hrdl authorizations](images/05_06_004.png)

1. Done with import of configuration and data.

## Import Content

With identities, CAS libraries, and authorizations in place, you can now import folders and other content.

### Import HR Content using SAS Environment Manager

1. Open the `Import` page and select the `Import` tab.

1. Select the `Source` panel.

1. If the name of the previous import package is still displayed, click the `Reset` button.

1. Open the `C:\Users\student\Downloads\HRContent.json` import file.

1. On the `Source` panel, review the content contained in the package. Select each item to see its type in the `Properties` pane and its dependent items.

   * Folder
   * Authorization Rule
   * File
   * Report
   * SAS Studio Flow
   * SAS Studio Query

1. Select the `Mapping` panel and review the mapped values. Switch to the `Tables` tab and verify that all tables are mapped. You may need to expand the **hrdl** CAS library to see invididual tables.  If any tables are unmapped, map them to like-named tables that should already exist in the CAS library.

    > NOTE: there appears to be some new problems in 2021.2.2 in this process. Ignore the HRLIB caslib and the items in the **Other** panel.

1. When the mappings are complete, click the `Save` button to save the mapped values to the **System Default** mapping set.

1. Select the `Preview` panel and review the content that will be imported.

    ![Import details](images/05_06_002.png)

1. Click the `Import` button to import the HR content.

1. On the `Results` panel, expand `Import Details` and add the **URI** column to the table display.

   > NOTE: Adding the URI column to the display helps to identify the Viya content that is created by the import process.

1. Review the import details. Compare the **Type** and **URI** columns to help understand which services manage which objects.

    ![Import details](images/05_06_003.png)

### Import Sales Content using CLI

You could repeat the same steps to import the Sales content but in this next section, you are going to use the `sas-viya transfer` CLI to import content.  The net results are exactly the same but in some cases, it might be advantageous to use the CLI approach, especially if you want to automate the import of content.

1. In the preparation step you uploaded the `SalesContent.json` package to the SAS Web Infrastructure Data Server. In a Remote Deskstop Manager session on **server**, find the id of the Sales package and then store it in a variable as you will need the id when using the CLI for import.  Verify that the variable value matches the id of the SalesContent package.

1. Find the package in the SAS Infrastructure Data Server.

    ```bash
    sas-viya --output text transfer list --filter "startsWith(name,SalesContent)"
    ```
    Expected output:
    ```log
    Id                                     Name                                               CreatedBy   CreationTimeStamp          ResourceCount
    123b19a6-4955-40ea-b842-ddb2261baf93   SalesContent1dc3e68a-80e1-4b30-9aab-2abdc51d3615   geladm      2021-01-28T02:50:28.747Z   23
    ```

1. Store the package id in a variable

    ```bash
    importpackageid=$(sas-viya --output json transfer list --filter "startsWith(name,SalesContent)" | jq | jq -r '.items[]["id"]' )
    ```

1. Import the package.

    ```bash
    echo "The Sales package id is: " $importpackageid
    sas-viya --output text transfer import --id $importpackageid
    ```
    Expected output:
    ```log
    All tasks have been completed
    Summary results of import:

            Total tasks: 23
            Succeeded: 23
            Failed: 0
            Completed with errors: 0
            Completed with warnings: 0
            Skipped: 0

    Num   Name                                   ContentType                                   State       Result
    1     Sales Forecast                         report                                        Completed   /reports/reports/6b5d36a5-ba71-4a92-9711-7ec1cc35ae5d
    2     TemperaturevSales                      report                                        Completed   /reports/reports/99e26154-f6b4-439e-adde-1ba3909be24e
    3     gelcontent                             folder                                        Completed   /folders/folders/f8f0a233-3cf1-4b28-b048-f17091067540
    4     Work in Progress                       folder                                        Completed   /folders/folders/f102b9f3-8f0a-4cc0-8bb3-da48ca3b0916
    5     Sales                                  folder                                        Completed   /folders/folders/1558657c-1831-4aaf-82d4-648f487d0131
    6     031ca063-62b0-4233-b960-2903792b1043   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/031ca063-62b0-4233-b960-2903792b1043
    7     SalesFlow.flw                          dataFlow                                      Completed   /dataFlows/dataFlows/5b1061bb-0c4f-4fd2-b6c0-0b88dfaef311
    8     Sales Correlation                      report                                        Completed   /reports/reports/c997e5a2-7ccb-4552-b1a5-d8b0a3cb1af6
    9     7a141448-0e0b-4d91-900e-27b844909464   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/7a141448-0e0b-4d91-900e-27b844909464
    10    fb3e44b8-02ac-427d-8d4b-6cfd023f0042   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/fb3e44b8-02ac-427d-8d4b-6cfd023f0042
    11    0ca20d9c-2a81-4ad8-9093-8d5001ae1f78   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/0ca20d9c-2a81-4ad8-9093-8d5001ae1f78
    12    9b70e6e9-03eb-42f5-a457-e187b41fa74f   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/9b70e6e9-03eb-42f5-a457-e187b41fa74f
    13    162583eb-529d-4811-a9c3-81e9c00b9181   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/162583eb-529d-4811-a9c3-81e9c00b9181
    14    3eee9a37-9b8d-4d51-8acc-529e206d29df   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/3eee9a37-9b8d-4d51-8acc-529e206d29df
    15    Sales Regression Analysis              report                                        Completed   /reports/reports/43de1f98-d7ef-4490-bb46-cc177f995052
    16    Sales Overview                         report                                        Completed   /reports/reports/81eeafe6-d832-4162-b716-6831c541104e
    17    HolidaySales.cqy                       application/vnd.sas.file+json                 Completed   /files/files/93087a04-ab36-4e9f-8da4-5d3f931e82d4
    18    summarize_salesmaster.sas              application/vnd.sas.file+json                 Completed   /files/files/82f1b739-8da4-4dca-bf6d-983bec412e90
    19    Analyses                               folder                                        Completed   /folders/folders/ab7dea39-4500-4326-b7f9-5e9c45b40a87
    20    Data Plans                             folder                                        Completed   /folders/folders/e132b86a-434c-4593-81bc-18d8f40744d0
    21    Reports                                folder                                        Completed   /folders/folders/22ce95a0-08bb-4736-80ee-9b1d9cd827b8
    22    GELCorp                                folder                                        Completed   /folders/folders/91037eb7-77a8-42bb-8379-c7c283aa135c

    Enter a number to view details or q to quit.
    ```

1. Notice that you can view details for any of the tasks.  View the details for a couple of tasks by typing in a task number.  When you are finished, type **q** to quit.

### Automated Import from a Directory with pyviyatools

 [pyviyatools](https://github.com/sassoftware/pyviyatools) provides an easy way to import content. The [importpackages.py](https://github.com/sassoftware/pyviyatools/blob/master/importpackages.py) tool will import all packages stored in a directory. You can use this tool to import the final packages, or skip this step and import using Environment Manager.

1. Copy remaining packages to import to a directory

    ```sh
    mkdir -p /tmp/mypackages
    cp /tmp/viya4packages/SalesModelRepository.json /tmp/mypackages/
    cp /tmp/viya4packages/jobflow.json /tmp/mypackages
    cp /tmp/viya4packages/VAResources.json  /tmp/mypackages
    ```

1. Import all packages in the directory

    ```sh
    /opt/pyviyatools/importpackages.py -d /tmp/mypackages/ -q
    ```
    Expected output:
    ```log
    Partial output...
    4     SAS Visual Analytics                   folder                                        Completed   /folders/folders/f865778e-db27-4b4a-be3d-6322bd4ff81d
    5     275dab06-4855-46ba-98bf-d16c0a0699b7   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/275dab06-4855-46ba-98bf-d16c0a0699b7
    6     Products                               folder                                        Completed   /folders/folders/6ca2fcaa-49ae-496a-9150-43e43f328051
    7     713be3d3-1345-4f69-bf97-5a884945e2ad   application/vnd.sas.authorization.rule+json   Completed   /authorization/rules/713be3d3-1345-4f69-bf97-5a884945e2ad
    8     SALESMASTER_View_1                     reportDataView                                Completed   /reportTemplates/dataViews/06a52a62-ea2e-48a0-b44e-87e09685316e

    NOTE: Viya content imported from json files in /tmp/mypackages/
    ```
1. You have completed the import process

### Import Sales Model Repository and Models in EV (OPTIONAL)

Return to SAS Environment Manager to import the Sales Model Repository and models.

1. Open the `Import` page and select the `Import` tab.

2. Select the `Source` panel.

3. If the name of the previous import package is still displayed, click the `Reset` button.

4. Open the file `C:\Users\student\Downloads\SalesModelRepository.json`.

5. What type of objects are included in the Sales Model Repository?

6. Select the `Mapping` panel.  For this package, there is not content that requires mapping.

7. Select the `Preview` panel and then click the `Import` button.

8. TEMPORARY: Import of **Authorization rules** does not complete. If all other content types are complete, click **STOP** and continue with the hands-on.

9. Review the results of the import. There may be one conflict for a folder that already exists but you can ignore that for now.

10. Open the `Content` page and verify that the Sales model repository has been created in `/SAS Content/Model Repositories`.

### Import the Job Flow in EV (OPTIONAL)

The final task will be to import the job flow you exported from the source environment.  You will use SAS Environment Manager for this step.

1. Open the `Import` page and select the `Import` tab.

2. Select the `Source` panel.

3. If the name of the previous import package is still displayed, click the **Reset** button.

4. Open the file `C:\Users\student\Downloads\jobflow.json`.

5. What type of objects are included in the package?

6. Select the `Mapping` panel.  For this package, there is not content that requires mapping.

7. 1. Select the `Preview` panel and then click the `Import` button.

8. Review the results of the import.  Click the `View log` button to scan the log messages from the import job.

9. Open the `Jobs and Flows` page and use the `Scheduling` tab to verify that the Job Flow and Job Requests were created.
   
    <!---
    ```bash
    mkdir -p /tmp/mypackages
    cp /tmp/viya4packages/SalesModelRepository.json /tmp/mypackages/
    cp /tmp/viya4packages/jobflow.json /tmp/mypackages
    cp /tmp/viya4packages/VAResources.json  /tmp/mypackages
    cp /tmp/viya4packages/modelers.json /tmp/mypackages
    cp /tmp/viya4packages/HRContent.json /tmp/mypackages
    cp /tmp/viya4packages/SalesContent.json /tmp/mypackages
    /opt/pyviyatools/importpackages.py -d /tmp/mypackages/ -q
    ```
    -->

## Wrap-up
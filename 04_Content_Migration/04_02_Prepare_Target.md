![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

# Prepare the Target System for Importing Content

- [Prepare the Target System for Importing Content](#prepare-the-target-system-for-importing-content)
  - [Introduction](#introduction)
  - [Setup](#setup)
  - [Run an Inventory Scan](#run-an-inventory-scan)
  - [Make User-defined Formats Available](#make-user-defined-formats-available)
  - [Make Package Files Available](#make-package-files-available)
    - [Download packages to use with the Environment Manager UI](#download-packages-to-use-with-the-environment-manager-ui)
    - [Upload one package to use with the sas-viya transfer CLI](#upload-one-package-to-use-with-the-sas-viya-transfer-cli)

## Introduction

In this exercise, you will prepare the target system for importing content from the source system.

## Setup

1. In a Remote Desktop Manager session on **sasnode01**, initialize environment variables to refer to the target environment and authenticate so we can use the `sas-viya` CLI.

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

## Run an Inventory Scan

In order to validate the migration you will run a scan job to generate the data that supports the SAS Viya 4 Inventory Report and Viya Conparison. A scan before import will create a baseline set of data that we can you to compare with post-migration results. 

1. The Viya inventory scan can can be run from a cronjob. In this step run the job and then follow the log until the job completes.
   
    ```bash
    kubectl set env cronjob/sas-inventory-collector COMPARISON-
    kubectl create job --from=cronjob/sas-inventory-collector sas-inventory-collector-job-target-before
    sleep 20
    kubectl logs -l job-name=sas-inventory-collector-job-target-before -f | gel_log
    ```
     <details><summary>Click here to see the expected output</summary>

    ```log
    NFO  2022-08-22 18:04:47.469 +0000 [sas-inventory-collector] - 9000 inventory items collected
    INFO  2022-08-22 18:04:49.668 +0000 [sas-inventory-collector] - 10000 inventory items collected
    INFO  2022-08-22 18:04:51.889 +0000 [sas-inventory-collector] - 11000 inventory items collected
    INFO  2022-08-22 18:04:54.165 +0000 [sas-inventory-collector] - 12000 inventory items collected
    INFO  2022-08-22 18:04:56.461 +0000 [sas-inventory-collector] - 13000 inventory items collected
    INFO  2022-08-22 18:04:58.803 +0000 [sas-inventory-collector] - 14000 inventory items collected
    INFO  2022-08-22 18:05:01.354 +0000 [sas-inventory-collector] - 15000 inventory items collected
    INFO  2022-08-22 18:05:03.824 +0000 [sas-inventory-collector] - 16000 inventory items collected
    INFO  2022-08-22 18:05:06.077 +0000 [sas-inventory-collector] - 17000 inventory items collected
    INFO  2022-08-22 18:05:08.575 +0000 [sas-inventory-collector] - 18000 inventory items collected
    INFO  2022-08-22 18:05:11.066 +0000 [sas-inventory-collector] - 19000 inventory items collected
    INFO  2022-08-22 18:05:13.646 +0000 [sas-inventory-collector] - 20000 inventory items collected
    INFO  2022-08-22 18:05:16.211 +0000 [sas-inventory-collector] - 21000 inventory items collected
    INFO  2022-08-22 18:05:19.225 +0000 [sas-inventory-collector] - 22000 inventory items collected
    INFO  2022-08-22 18:05:22.157 +0000 [sas-inventory-collector] - 23000 inventory items collected
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 23727 inventory items collected
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 23727 inventory items found in /audit/entries
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 26841  Total inventory items found
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 132 callable services were found in this deployment and 88 of them are defined in services.yml
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - Collecting inventory on 88 services
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 88 Services called
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 50 Services have inventory
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - 38 Services have no inventory
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - Completed the inventory process of SAS Viya services content
    INFO  2022-08-22 18:05:24.061 +0000 [sas-inventory-collector] - Beginning the inventory process of SAS Viya CAS content
    INFO  2022-08-22 18:05:31.197 +0000 [sas-inventory-collector] - CAS server cas-shared-default found
    INFO  2022-08-22 18:05:31.262 +0000 [sas-inventory-collector] - CAS server cas-shared-default validation success
    INFO  2022-08-22 18:05:33.190 +0000 [sas-inventory-collector] - Loading table SASVIYAINVENTORY4
    INFO  2022-08-22 18:05:33.190 +0000 [sas-inventory-collector] - Reading file /inventory/_inventory.csv
    INFO  2022-08-22 18:05:34.708 +0000 [sas-inventory-collector] - Successfully loaded table SASVIYAINVENTORY4
    INFO  2022-08-22 18:05:34.708 +0000 [sas-inventory-collector] - Saving table SASVIYAINVENTORY4
    INFO  2022-08-22 18:05:36.628 +0000 [sas-inventory-collector] - Successfully saved table SASVIYAINVENTORY4
    INFO  2022-08-22 18:05:36.670 +0000 [sas-inventory-collector] - Created CSV file /inventory/_cas_server_details.csv
    INFO  2022-08-22 18:05:37.166 +0000 [sas-inventory-collector] - Completed the inventory process of SAS Viya CAS content
    INFO  2022-08-22 18:05:37.185 +0000 [sas-inventory-collector] - CAS server cas-shared-default found
    INFO  2022-08-22 18:05:37.265 +0000 [sas-inventory-collector] - CAS server cas-shared-default validation success
    INFO  2022-08-22 18:05:39.214 +0000 [sas-inventory-collector] - Loading table SASVIYAINVENTORY4_CASSVRDETAILS
    INFO  2022-08-22 18:05:39.214 +0000 [sas-inventory-collector] - Reading file /inventory/_cas_server_details.csv
    INFO  2022-08-22 18:05:40.144 +0000 [sas-inventory-collector] - Successfully loaded table SASVIYAINVENTORY4_CASSVRDETAILS
    INFO  2022-08-22 18:05:40.144 +0000 [sas-inventory-collector] - Saving table SASVIYAINVENTORY4_CASSVRDETAILS
    INFO  2022-08-22 18:05:41.215 +0000 [sas-inventory-collector] - Successfully saved table SASVIYAINVENTORY4_CASSVRDETAILS
    INFO  2022-08-22 18:05:41.248 +0000 [sas-inventory-collector] - Inventory collector job COMPLETED SUCCESSFULLY
    ```
    </details>


## Make User-defined Formats Available

Several files in the HR and Sales data make use of custom SAS formats so you need to load the format definitions into CAS.  You will do this using the sas-viya CLI.

The sas-viya CLI will load the formats from a SASHDAT file that was saved from the source deployment.

1. In a Remote Desktop Manager session on **sasnode01**, load HR format files to CAS.

   ```bash
   sas-viya cas format-libraries create --server cas-shared-default --format-library hrfmts --search-order append --source-path /gelcontent/gelcorp/hr/formats/HRFORMATS.sashdat --caslib formats --su --force
   ```

1. In a Remote Desktop Manager session on **sasnode01**, load Sales format files to CAS.

   ```basg
   sas-viya cas format-libraries create --server cas-shared-default --format-library slformats --search-order append --source-path /gelcontent/gelcorp/sales/formats/SLFORMATS.sashdat --caslib formats --su --force
   ```
   Expected output:
   ```log
   The SAS format library "hrfmts" was successfully created and was appended to the end of the SAS format search order.
   ```

1. Create an autoexec to make data libraries and formats available to compute sessions.  The autoexec will be used for all compute sessions and all contexts. In later releases of Viya the compute server has lockdown enabled, add the /gelcontent path to the allowlist. This version of Viya stores autoexec files in the SAS Web Infrastructure Data Server instead of on the file system.  Just for reference, you can also create autoexecs from the Configuration page in SAS Environment Manager.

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

## Make Package Files Available

The export packages you created in earlier exercises reside in either the browser's download directory on the Windows client or on **sasnode01** as JSON files in `~/packages`.  When you get ready to import the package files, you will need the package files to be on the same machine as your browser if you import using SAS Environment Manager or you will need the package files to be stored in the SAS Web Infrastructure Data Server (Postgres) if you import using the sas-viya CLI.

The following steps will copy all of the JSON package files from **sasnode01** to the Windows client machine.  You will then upload one of the package files to the SAS Web Infrastructure Data Server so you can have it available to use the sas-viya CLI.

### Download packages to use with the Environment Manager UI

1. In a Remote Desktop Manager session on **sasclient**, download all of the JSON package files to the browser's download directory on the Windows machine. You can store the files anywhere on the client but we are copying to the downloads directory simply to consolidate all package files in one place.  You need the files to be resident on the Windows machine because the SAS Environment Manager interface expects the packages to available on the machine that the browser is running on. We will also copy packages in download to the server, now we have them in both places.

   ```sh
   sshpass -p lnxsas scp -r cloud-user@sasnode01:/tmp/viya4packages/*.json /drives/c/Users/student/Downloads
   sshpass -p lnxsas scp -r  /drives/c/Users/student/Downloads/*.json cloud-user@sasnode01:/tmp/viya4packages/
   ls -al /drives/c/Users/student/Downloads/*.json
   ```

### Upload one package to use with the sas-viya transfer CLI

Later, you are going to use the sas-viya CLI to import content so we are going to upload one package file for that purpose now.

1. In a Remote Desktop Manager session on **sasnode01** upload the `SalesContent.json` package file to the target environment's SAS Web Infrastructure Data Server.  When importing using the sas-viya CLI, the transfer package is expected to be resident in the SAS Web Infrastructure Data Server.

1. Upload the `/tmp/via4packages/SalesContent.json` package file and store the Id of the uploaded package in a variable for use later.

    ```bash
    packageid=$(/opt/sas/viya/home/bin/sas-viya --output json transfer upload --file /tmp/viya4packages/SalesContent.json | jq | jq -r '.["id"]')
    ```

1. Examine the contents of the uploaded package to make sure it looks like the Sales content we expect to see. If prompted, answer **y** to see all details from the package.

    ```bash
    echo "View the package with id" $packageid
    sas-viya --output text transfer show --details --id $packageid
    ```
    Expected output:
    ```log
    Name                                   ContentUri                                                  ContentType
    031ca063-62b0-4233-b960-2903792b1043   /authorization/rules/031ca063-62b0-4233-b960-2903792b1043   application/vnd.sas.authorization.rule+json
    0ca20d9c-2a81-4ad8-9093-8d5001ae1f78   /authorization/rules/0ca20d9c-2a81-4ad8-9093-8d5001ae1f78   application/vnd.sas.authorization.rule+json
    162583eb-529d-4811-a9c3-81e9c00b9181   /authorization/rules/162583eb-529d-4811-a9c3-81e9c00b9181   application/vnd.sas.authorization.rule+json
    3eee9a37-9b8d-4d51-8acc-529e206d29df   /authorization/rules/3eee9a37-9b8d-4d51-8acc-529e206d29df   application/vnd.sas.authorization.rule+json
    7a141448-0e0b-4d91-900e-27b844909464   /authorization/rules/7a141448-0e0b-4d91-900e-27b844909464   application/vnd.sas.authorization.rule+json
    9b70e6e9-03eb-42f5-a457-e187b41fa74f   /authorization/rules/9b70e6e9-03eb-42f5-a457-e187b41fa74f   application/vnd.sas.authorization.rule+json
    Analyses                               /folders/folders/ab7dea39-4500-4326-b7f9-5e9c45b40a87       folder
    Data Plans                             /folders/folders/e132b86a-434c-4593-81bc-18d8f40744d0       folder
    GELCorp                                /folders/folders/91037eb7-77a8-42bb-8379-c7c283aa135c       folder
    HolidaySales.cqy                       /files/files/93087a04-ab36-4e9f-8da4-5d3f931e82d4           application/vnd.sas.file+json
    Reports                                /folders/folders/22ce95a0-08bb-4736-80ee-9b1d9cd827b8       folder
    Sales                                  /folders/folders/1558657c-1831-4aaf-82d4-648f487d0131       folder
    Sales Correlation                      /reports/reports/c997e5a2-7ccb-4552-b1a5-d8b0a3cb1af6       report
    Sales Forecast                         /reports/reports/6b5d36a5-ba71-4a92-9711-7ec1cc35ae5d       report
    Sales Overview                         /reports/reports/81eeafe6-d832-4162-b716-6831c541104e       report
    Sales Regression Analysis              /reports/reports/43de1f98-d7ef-4490-bb46-cc177f995052       report
    SalesFlow.flw                          /dataFlows/dataFlows/5b1061bb-0c4f-4fd2-b6c0-0b88dfaef311   dataFlow
    TemperaturevSales                      /reports/reports/99e26154-f6b4-439e-adde-1ba3909be24e       report
    Work in Progress                       /folders/folders/f102b9f3-8f0a-4cc0-8bb3-da48ca3b0916       folder
    fb3e44b8-02ac-427d-8d4b-6cfd023f0042   /authorization/rules/fb3e44b8-02ac-427d-8d4b-6cfd023f0042   application/vnd.sas.authorization.rule+json
    gelcontent                             /folders/folders/f8f0a233-3cf1-4b28-b048-f17091067540       folder
    summarize_salesmaster.sas              /files/files/82f1b739-8da4-4dca-bf6d-983bec412e90           application/vnd.sas.file+json
    ```

1. For a package like this one that contains folders and content, it can be interesting to view the package contents in tree format. Notice the type of content that is included in the package.

    ```bash
    sas-viya --output text transfer show --tree --id $packageid
    ```
    Expected output:
    ```log
    |—— gelcontent
    |  |—— GELCorp
    |  |  |—— Sales
    |  |  |  |—— Work in Progress
    |  |  |  |—— Reports
    |  |  |  |  |—— Sales Correlation
    |  |  |  |  |—— Sales Forecast
    |  |  |  |  |—— Sales Overview
    |  |  |  |—— Data Plans
    |  |  |  |—— Analyses
    |  |  |  |  |—— Sales Regression Analysis
    |  |  |  |  |—— TemperaturevSales
    |—— 162583eb-529d-4811-a9c3-81e9c00b9181
    |—— 031ca063-62b0-4233-b960-2903792b1043
    |—— 9b70e6e9-03eb-42f5-a457-e187b41fa74f
    |—— fb3e44b8-02ac-427d-8d4b-6cfd023f0042
    |—— 3eee9a37-9b8d-4d51-8acc-529e206d29df
    |—— 0ca20d9c-2a81-4ad8-9093-8d5001ae1f78
    |—— 7a141448-0e0b-4d91-900e-27b844909464
    ```

1. You have completed the preparation.
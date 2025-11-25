![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

 #  Plan the Migration from Viya 3.5 <!-- omit in toc -->

- [Assess the Source Environment](#assess-the-source-environment)
  - [Install and run System Evaluation and Inventory](#install-and-run-system-evaluation-and-inventory)
  - [Install and run Code Check](#install-and-run-code-check)
- [Review the Reports](#review-the-reports)
  - [System Evaluation](#system-evaluation)
  - [Inventory](#inventory)
  - [Code Check](#code-check)
- [Wrap Up](#wrap-up)


## Assess the Source Environment

### Install and run System Evaluation and Inventory

 SAS Viya 3 Content Assessment is designed to help organizations evaluate and prepare their SAS Viya 3 environment for migration to SAS Viya 4. There are currently two applications available in SAS Viya 3 Content Assessment: `Inventory` and `System Evaluation`. In this section we will run those applications.

1. In Remote Desktop Manager connect to `server35.demo.sas.com` using the connection `server35 - SSH`.

1. Check the version on the sas-admin inventory plug-in. It should be higher than ?????

   ```sh
   sas-admin inventory --version
   ``` 

2. As the `root` user use the sas-admin inventory cli to generate the Ansible playbook that will be used to scan and package the source environment.

    ```sh
    mkdir -p /tmp/inventory-playbook
    sas-admin inventory generate-playbook --output-location /tmp/inventory-playbook
    ```

     >NOTE: You must use Ansible to migrate to SAS Viya 4. Using Ansible automates the commands that migrate your content, and enables you to control what content is migrated. The user who executes these steps must have super user (sudo) or root access and must be the same user account that is used to download the sas-admin CLI and install the plug-ins

3. Create a credentials file for the playbook. The user is required to be an administrator in the Viya 3.5 environment.


    ```sh
    tee /root/.sas/viya_credentials.txt > /dev/null << EOF
    SAS_ADMIN_USER=geladm
    SAS_ADMIN_PASS=lnxsas
    EOF
    ```

2. Update the settings in the `viya_plan_backup_vars.yml`. This file controls how the scan and backup are performed. Review the contents of the file.

    ```sh
    \cp -rf /tmp/inventory-playbook/viya_plan_backup_vars.yml /tmp/inventory-playbook/viya_plan_backup_vars.yml.orig
    tee /tmp/inventory-playbook/viya_plan_backup_vars.yml > /dev/null << EOF

    ---
    # viya-plan-backup.yml required variables
    #
    # http://<serverFQDN> or https://<serverFQDN>:<port>
        # http://sasviya02.sas.com
        # https://sasviya02.sas.com:443
    endpointServer: http://server35.demo.sas.com
    # Customer label to be used in the data.
    # Could be GelCorp, ACME...
    customerId: gelcorp
    # An identifying label for a single deployment to be used in the data.
    # This label is used in reporting to distinguish each SAS deployment
    # data. Could be Production, Test, Development...
    deploymentLabel: production
    # This flag indicates whether the deployment is multi-tenant or not.# The value should be: single or multiple.
    deploymentType: single
    # For non-tenant based systems, the default (viya) should be used.
    sas_tenant: viya
    # A directory to store the various inventory results. Sub-directories
    # will be created in this location to organize:
    # allScansResults - a centralized set of scan results,
    # publishedCSVFiles - published CSV files to be imported into CAS
    # contentSelection - editable content selection used to direct backup
    inventoryResultsLocation: /gelcontent/gelcorp/inventory/
    # Specify the file including the path that contains additional
    # paths to scan. If no file is specified, only the file systems used by
    # SAS Viya are scanned.

    # A directory to store the various system evaluation results. Sub-directories
    evaluateResultsLocation: /gelcontent/gelcorp/evaluate

    pathListFile: /tmp/additional_paths.txt
    # CAS controller machine from the inventory.ini file where the inventory
    # results CSV files have to be published
    reportCASServer: cas-shared-default
    # The version of report packages to include in the publish. The valid
    # values are 3.4 and 3.5.
    inventoryReportVersion: 3.5
    # A filesystem space used for local execution to store temporary files
    # and program execution results. This location must exist on every machine
    # in the deployment and have sufficient disk space to store potentially
    # gigabytes of data.
    temporaryDirectory: /tmp
    # A mounted directory location to store the migration package. It should
    # be accessible from the consul host and will be accessible as a
    # persisted volume for the Viya 4.0.1 environment.
    migrationPackageLocation: /gelcontent/gelcorp/migration-package
    # A unique directory location to store the migration package within
    # the <migrationPackageLocation>.
    SAS_BACKUP_ID: gelcorp_2020
    # Any network location for storing the backups from all tiers. This
    # value should match the sharedVault property in the Backup service
    # configuration.
    sharedVaultLocation:  /BackupCentral
    # The number of retries for backup status before giving up. The count of
    # 60 second intervals to wait for the backup to complete.
    # Default: 720, or 12 hours.
    WaitForBackupCount: 720

    #NEW PARAMATERS
    sasExecutionHost: deployTarget
    temporaryDirectory: /tmp

    COLLECT_PARENT_FOLDER: true
    prepareUploads: false
    uploadsLocation: /opt/sas/viya/uploads

    EOF
    ```


3. Create a path list file with additional paths to scan


    ```sh
    tee /tmp/additional_paths.txt > /dev/null << EOF
    /gelcontent/gelcorp
    EOF
    ```

4. The playbook will use the inventory.ini file that was used to deploy Viya 3.5. Copy backup playbook to the install playbook directory.
   
     ```sh
    export SSL_CERT_FILE=/opt/sas/viya/config/etc/SASSecurityCertificateFramework/cacerts/trustedcerts.pem
    cd /tmp/inventory-playbook/
    cp *.yml  /root/viya/sas_viya_playbook/
    cp *.sh  /root/viya/sas_viya_playbook/
    cp *.sas  /root/viya/sas_viya_playbook/
    cp *.json  /root/viya/sas_viya_playbook/
    
    ```
5. Run system evaluation on the Viya 3.5 system.The evaluate play performs two key functions. Firstly, it checks if the source environment is eligible for migration. The SAS Viya 3.5 environment must be at release 24W44 to be eligible for migration to SAS Viya 4. Secondly, the evaluate play provides the recommended target release of SAS Viya 4 for your migration.

    
    ```sh
    cd  /root/viya/sas_viya_playbook/
    ansible-playbook viya-plan-backup.yml --tags 'evaluate'

    ```
    
    Expected output:
    
    ```log
    Thursday 20 March 2025  13:25:41 -0400 (0:00:00.165)       0:01:17.827 ********
    ===============================================================================
    Import published system evaluation results to specified CAS server ----------------------------------------------------------------------------------------- 26.42s
    Centralize all system evaluation output files on the Ansible machine ---------------------------------------------------------------------------------------- 7.97s
    Run system evaluation on each host ( /opt/sas/spre/home/SASFoundation ) ------------------------------------------------------------------------------------- 6.66s
    Gathering Facts --------------------------------------------------------------------------------------------------------------------------------------------- 6.60s
    Gathering Facts --------------------------------------------------------------------------------------------------------------------------------------------- 6.26s
    Gathering Facts --------------------------------------------------------------------------------------------------------------------------------------------- 5.91s
    Copy required system evaluation scripts on each machine ----------------------------------------------------------------------------------------------------- 3.74s
    Eval: Create a profile on localhost and logon --------------------------------------------------------------------------------------------------------------- 1.48s
    Search for all system evaluation output files to centralize on the Ansible machine -------------------------------------------------------------------------- 1.03s
    Gather list of content in the temporary directory structure on each machines -------------------------------------------------------------------------------- 0.89s
    Copy sas-admin plugins to temporary local directory for system evaluation ----------------------------------------------------------------------------------- 0.66s
    Create temporary system evaluation directory structure on host ---------------------------------------------------------------------------------------------- 0.66s
    Delete temporary directory structure ------------------------------------------------------------------------------------------------------------------------ 0.62s
    Delete temporary sas file ----------------------------------------------------------------------------------------------------------------------------------- 0.58s
    Eval: Logout of the profile on localhost  ------------------------------------------------------------------------------------------------------------------- 0.56s
    Compare version with desired minimum ------------------------------------------------------------------------------------------------------------------------ 0.54s
    Set SASHome ------------------------------------------------------------------------------------------------------------------------------------------------- 0.51s
    Publish system evaluation results --------------------------------------------------------------------------------------------------------------------------- 0.48s
    Compare version with desired minimum ------------------------------------------------------------------------------------------------------------------------ 0.45s
    Evaluate: Clean local temporary directory for plugins ------------------------------------------------------------------------------------------------------- 0.39s
    [root@intviya01 sas_viya_playbook]#

    ``` 

6.  Run an inventory scan of the Viya system. The scan will generate data to support VA reports which will help in planning the migration and yaml files that will allow you to customize what will be migrated. NOTE: this step will take 3-4 minutes to run.
    
    ```sh
    cd  /root/viya/sas_viya_playbook/
    ansible-playbook viya-plan-backup.yml --tags 'inventoryScan'
    ```

    Expected output:
    
    ```log
    Tuesday 09 February 2021  15:40:04 -0500 (0:00:00.341)       0:04:18.378 ******
    ===============================================================================
    sas-admin inventory scan services ----------------------------------------------------------------------------------- 56.66s
    Execute inventory scan cas only on CAS primary controllers hosts ---------------------------------------------------- 52.84s
    Import published inventory scans results to specified CAS server ---------------------------------------------------- 37.05s
    Centralize all scan outputfiles on the Ansible machine -------------------------------------------------------------- 10.53s
    Copy sas-admin plugins to each machine ------------------------------------------------------------------------------ 10.32s
    Gathering Facts ------------------------------------------------------------------------------------------------------ 7.71s
    Gathering Facts ------------------------------------------------------------------------------------------------------ 7.64s
    Gathering Facts ------------------------------------------------------------------------------------------------------ 6.91s
    Create a profile on each machine and logon --------------------------------------------------------------------------- 4.05s
    Copy required scripts on each machine -------------------------------------------------------------------------------- 3.90s
    Update profile as root on each machine and logon --------------------------------------------------------------------- 2.89s
    Create a profile as root on each machine and logon ------------------------------------------------------------------- 2.79s
    Create a profile as root on leader machine(s) and logon -------------------------------------------------------------- 1.84s
    Logout profile on each machine --------------------------------------------------------------------------------------- 1.75s
    Update profile on consul machine and logon --------------------------------------------------------------------------- 1.70s
    Collect all content selection files on the Ansible machine ----------------------------------------------------------- 1.70s
    Create a profile on localhost and logon ------------------------------------------------------------------------------ 1.64s
    Copy sas-admin plugins to temporary local directory ------------------------------------------------------------------ 1.62s
    Execute inventory scan filesystem ------------------------------------------------------------------------------------ 1.62s
    Check sas-backup-cli version for minimum: 1.6.3 ---------------------------------------------------------------------- 1.52s

    ```

### Install and run Code Check

Code check examines SAS code for compatibility with SAS Viya. The statements in your SAS programs are analyzed, and information is provided about incompatibilities, library engines, warnings, and hardcoded paths.

1. Unpack the application
   
    ```sh
    tar -xvf /mnt/workshop_files/viya3contentassessment/SASViya3ContentAssessment.tgz -C /root/viya/sas_viya_playbook/
    ```

1.  Update the configuration

    ```sh
    \cp /root/viya/sas_viya_playbook/viya3_ca_vars.yml //root/viya/sas_viya_playbook/viya3_ca_vars.yml.orig

    tee /root/viya/sas_viya_playbook/viya3_ca_vars.yml > /dev/null << EOF
    # A directory to store the various content assessment results in ca_results/.
    # Sub-directories will be created in this location to organize:
    #   ca_results/<datamart_type> - contains the report for this datamart_type
    caResultsLocation: /gelcontent/gelcorp/

    # The target host is defined in the ComputeServer or Programming host groups within the inventory.ini
    # file. This is the host where SAS will be executed. Content Assessment requires all data be
    # centralized on one host to create a published, or merged, data set. This process will consume
    # additional resources on this host. Depending on the data size, this process may consume additional
    # resources on the host.
    sasPublishHost: deployTarget

    # Content Assessment Applications
    # The following is the list of SAS Viya 3 Content Assessment applications that will be
    # executed by default. In the event you do not wish to execute every application
    # shown below, you can change the corresponding environment variable value to false.
    runCodeCheck: true
    EOF

1.  Run the playbook.

    ```sh
    cd /root/viya/sas_viya_playbook
    ansible-playbook viya3-content-assessment.yml

    ```

    Expected output:

    ```log
    TASK [content-assessment/roles/clean_local_host : Delete transcient gather directory] ************************************************
    changed: [localhost]

    TASK [content-assessment/roles/clean_local_host : Delete temporary v3ca-timestamp file] **********************************************
    changed: [localhost]

    PLAY RECAP ***************************************************************************************************************************
    deployTarget               :ok=39changed=24 unreachable=0    failed=0skipped=16 rescued=0    ignored=0
    localhost                  :ok=32changed=6 unreachable=0    failed=0skipped=23 rescued=0    ignored=0

    ```



## Review the Reports

1. Import the report to SAS Viya 3.5.  The inventory report is delivered by the inventory cli as a SAS Viya transfer package. The System Evaluation report is included with the playbook. he code check report is delivered is included with the download. In this step the reports are imported to Viya 3.5.

    ```sh
    /opt/pyviyatools/loginviauthinfo.py
   
    # system evaluation report
    /opt/pyviyatools/importpackages.py -d /gelcontent/gelcorp/inventory/viya/publishedCSVFiles/ -q

    # codecheck report
    /opt/pyviyatools/importpackages.py -d /gelcontent/gelcorp/ca_results/codecheck -q

     # inventory report
    /opt/pyviyatools/importpackages.py -d /tmp/inventory-playbook/ -q
    ```

    Expected output(partial):
    
    ```log
    All tasks have been completed
    Summary results of import:

    Total tasks: 4
    Succeeded: 4
    Failed: 0
    Completed with errors: 0
    Completed with warnings: 0
    Skipped: 0

    Num   Name                      ContentType   State       Result
    1     SAS Environment Manager   folder        Completed   /folders/folders/ac7814c4-eb57-45fd-ae8a-d3add0b57075
    2     Products                  folder        Completed   /folders/folders/1653b380-b957-463b-b6a6-f805fcc42852
    3     SAS Viya Inventory        report        Completed   /reports/reports/054e3857-2410-4f14-8150-c8e9e4e53b23
    4     Dashboard Items           folder        Completed   /folders/folders/16d6016b-ca0a-438a-b502-538742bef506

    NOTE: Viya content imported from json files in /gelcontent/gelcorp/inventory/viya/publishedCSVFiles/
    ```

    >NOTE: the `importpackages.py` pyviyatools automates the import of all SAS Viya transfer packages from a directory. The packages could also have been imported with the SAS Environment Manager user interface or the transfer plug-in of the sas-admin CLI. You can find the pyviyatools at https://github.com/sassoftware/pyviyatools


1. On the Windows desktop click on `SASViyaLinks` and select `Viya 3.5 SAS Drive` and logon as `geladm:lnxsas`. Opt in to the Assumable group.
   
### System Evaluation

1. Select **Share and Collaborate** and navigate `SAS Content > Products > SAS Environment Manager > Dashboard Items`

3. Select the **SAS Viya 3.x System Evaluation** report and select `Open`.

4. Navigate each tab of the report and review the content. 

5. Open the **Migration Status**. this page indicates whether the source system is at the baseline for full system migration to SAS Viya. The baseline is 24w44. The SPRE build date of the source system is used to determine if the baseline requirement is met.
   
    ![](../images/sys_eval_001.png)

6. Navigate each tab of the report and review the content. Answer the questions below. The questions are designed to make you think about the reports and how they can be used to plan the migration.


### Inventory

1. Navigate SAS Content to `SAS Content > Products > SAS Environment Manager > Dashboard Items` and select the **SAS Viya Inventory** report and select `Open`.

1. The `Status` tab gives an overview of the SAS artifacts processed by the inventory scan, categorizing the counts by service artifacts stored in the infrastructure data server, CAS artifacts stored in the CAS server and Filesystem artifacts stored on the file system.

2. Select the `What’s Being Used` tab. This tab provides an overview of the licensed Software by Portfolio and offering and a counts the content item by selected Portfolio. 

    ![](../images/inventory_001.png)
    
    This tab can help in planning what software needs to be licensed in SAS Viya 4.

3. Select the `CAS Inventory` tab. This tab  documents CAS libraries and CAS tables providing counts and volume of data, allowing insights into data distribution and storage utilization 
    
4.  From the the `CAS Inventory` tab answer the following questions.

    * Which CAS library has the highest volume of data?
    * Which CAS library has the most tables?
    * What is the largest CAS table?
  
    ![](../images/inventory_002.png)

5. Select the `Filesystem Inventory` tab. This tab helps understand SAS files in the filesystem and reveals how data is stored and utilized. Filtering by filesystem and extension reveals file paths, helping you identify file types, locations, and sizes within the environment. 
    
    ![](../images/inventory_003.png)

6. Select the `What's Being Accessed` tab. Hot, Warm, and Cold descriptors represent how recently files were used by a SAS program or application. The Last Accessed On date tells you the most recent time the file was opened, read, or otherwise used. It does not mean the content changed - just that someone looked at it or a system read it.  Only files with last accessed date values are shown in the tables and filters. You can change thresholds tfor the classification of hot, warm and cold files. This report can help you identify what files are being used and any that are not, so that you can prioritize the migration.

    > NOTE: In the course environment where the data is dynamically added as the machine starts this  data is not accurate. 

    ![](../images/inventory_004.png)

7. Select the `What's Being Modified` tab. Hot, Warm, and Cold descriptors represent how recently files were modified. The report is based on the last modified data of a file which identifies the last time the file was changed, including edited, updated, or overwritten. This report can help you identify what files are being used and any that are not, so that you can prioritize the migration.


8. Select the `Object Inventory` tab. This tab provides an inventory of SAS Viya content created by users and SAS Viya services. The object inventory can help you identify the type and volume of content in preparation for a migration to SAS Viya 4.

    ![](../images/inventory_005.png)

    Select the `Internal Objects` Filter

    * What has the largest volume of internal objects?

    Select the `Customer Objects` filter

    * What has the largest volume of objects?
    * For the files service what type of object is stored? Do we want to move this to Viya 4?


6. Select the `Deployment Provisioning` tab. The tab describes the environment, including CAS topology and layout, SAS Infrastructure Data Server size, and minimum resource requirements. This information allows you to estimate the resource requirements for the SAS Viya 4 target environment.
   
    Answer the following questions.

     ![](../images/inventory_006.png)

    * What is the total number of CPUs and cores that CAS is using?
    * Is the environment configured with a backup controller?
    * How much memory is available to the CAS server?
    * Select `Infrastructure Provisioning`. How much space is needed by PostGres?
    * Select `Fileystem Provsioning`. How much space is needed on the file system?
    * What is the minimum amount of space needed in the target environment environment?

7. Select the `CAS Backup Planning` tab. This tab identifies critical CAS libraries and the volume of data in each library. Answer the following questions.

    ![](../images/inventory_007.png)

    * What CAS libraries does SAS recommend for backup?
    * How many CAS libraries are supported for backup?
    * A quirk of the RACE environment results in more CASlibs than expected being flagged. However, the path that starts with **/gelcontent** is NFS mounted. Think about whether you want to package this data with the tools, or use another method to access it in the target environment.

8.  Select the `File System Backup Planning` tab. Notice this tab shows the physical machine where the files are located.

    ![](../images/inventory_008.png)


### Code Check

## Wrap Up
SAS Viya 3.5 Content Assessment is designed to help organizations evaluate and prepare their SAS Viya 3 environment for migration to SAS Viya 4.

The inventory plug-in of the sas-admin CLI delivers the ansible plan and backup playbook. You use Ansible to migrate to SAS Viya 4. Using Ansible automates the commands that migrate your content, and enables you to control what content is migrated. In this practice you ran the playbook to evaluate and inventory the SAS Viya 3.5 system and reviewed the results. 

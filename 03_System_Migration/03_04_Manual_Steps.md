![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

#  Manual Steps <!-- omit in toc -->


After the restore is complete, there are some tasks that are not performed automatically by the tools. In this hands-on we will perform these tasks.

- [Introduction](#introduction)
- [Restore Customizations to Server Startup files](#restore-customizations-to-server-startup-files)
  - [View files in the migration package](#view-files-in-the-migration-package)
  - [Update the Compute Server Startup using the Configurations CLI](#update-the-compute-server-startup-using-the-configurations-cli)
  - [OPTIONAL: Update the Compute Autoexec in SAS Environment Manager](#optional-update-the-compute-autoexec-in-sas-environment-manager)
- [Make Formats available to CAS](#make-formats-available-to-cas)
- [File Permissions](#file-permissions)
- [Wrap Up](#wrap-up)

## Introduction

1. Set Environment Variables

    <!---
    ```bash
    source  /home/cloud-user/.bashrc
    ```
    --->

    ```bash
    gel_setCurrentNamespace edu
    export SAS_CLI_PROFILE=${current_namespace}
    export SSL_CERT_FILE=~/.certs/${current_namespace}_trustedcerts.pem
    export REQUESTS_CA_BUNDLE=${SSL_CERT_FILE}
    /opt/pyviyatools/loginviauthinfo.py
    export PACKAGEDIR=/workshop/package
    ```

## Restore Customizations to Server Startup files


In SAS Viya 3.5 usermod files used to customize server startup were stored in files on the filesystem. In SAS Viya 4 that is no longer the case.

The usermod files are stored included in the migration package but not migrated automatically. You can get the usermods files from the package, but you should review them to determine if they are still valid, as paths to resources like data and files may be different in the target environment.

### View files in the migration package

1. In the planning stage we identified two usermods files that were not empty `casstartup_usermods.lua` and the `autoexec_usermods.sas` from the compute server.

1. In this step review the contents of `casstartup_usermods.lua`. The file has been saved to the migration package. This startup file made user-defined formats available to the CAS Server in SAS Viya 3.5.

    ```bash
    # make sure cloud-user can read the files
    sudo chmod -R 777 ${PACKAGEDIR}/customerData/
    tar -xvf ${PACKAGEDIR}/customerData/viya/server35.demo.sas.com-opt-sas-viya-config-etc.tgz --strip-components=2 -C /tmp cas/default/casstartup_usermods.lua; cat /tmp/casstartup_usermods.lua
    ```
    Expected output:
    ```log
    ------------------------------------------------------------------------
    -- USERMODS Lua Startup file for Cloud Analytic Services
    ------------------------------------------------------------------------

    -- Add User Defined Formats permanently and reloadable
    ------------------------------------------------------
    ---- Additional User formats
    s:sessionProp_addFmtLib{caslib="Formats",
                            fmtLibName="HRFORMATS",
                            name="HRFORMATS.sashdat",
                            promote=true
                        }

    ---- Create the new custom format library list
    newFmtLibs = " HRFORMATS"

    ---- Prepend the new library to the FmtSearch list
    newFmtSearch = (newFmtLibs .. " " .. (cas.fmtsearch or ""))

    ---- Set the new global format search list
    s:configuration_setServOpt{fmtsearch=newFmtSearch}


    -- Add HR tables to be reloaded at CAS Server start
    ---------------------------------------------------
    ---- Load HR summary table
    s:table_loadTable{caslib="hrdl",
                        casOut={caslib="hrdl",replication=0.0},
                        path="hr_summary.csv",
                        promote=true
                    }

    ---- Load HR data table
    s:table_loadTable{caslib="hrdl",
                        casOut={caslib="hrdl",replication=0.0},
                        path="hrdata.sas7bdat",
                        promote=true
                    }
    ```

1.  In this step review the contents of the file` autoexec_usermods.sas` from the Viya 3.5 compute server. This file set some options and defined libraries. The file has been saved to the migration package

    ```bash
    sudo tar -xvf ${PACKAGEDIR}/customerData/viya/server35.demo.sas.com-opt-sas-viya-config-etc.tgz --strip-components=2 -C /tmp compsrv/default/autoexec_usermods.sas; sudo chmod 777 /tmp/autoexec_usermods.sas; cat /tmp/autoexec_usermods.sas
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

1. Run the following code and review the list of all the usermods files stored in the migration package.

    ```sh
    gunzip < ${PACKAGEDIR}/customerData/viya/server35.demo.sas.com-opt-sas-viya-config-etc.tgz | tar tf - | grep -E 'usermods|sas' > /tmp/server35-config.txt
    cat  /tmp/server35-config.txt
    ```
    Expected output:
    ```log
    batchserver/default/autoexec.sas
    batchserver/default/autoexec_deployment.sas
    batchserver/default/autoexec_usermods.sas
    batchserver/default/batchserver_usermods.sh
    batchserver/default/sasv9_usermods.cfg
    cas/default/cas_usermods.settings
    cas/default/casconfig_usermods.lua
    cas/default/casstartup_usermods.lua
    cas/default/node_usermods.lua
    compsrv/default/autoexec.sas
    compsrv/default/autoexec_usermods.sas
    compsrv/default/sasv9_usermods.cfg
    evmsvrops/autoexec.sas
    evmsvrops/autoexec_sas_studio.sas
    spawner/default/spawner_usermods.sh
    sysconfig/cas/default/sas-cas-usermods
    sysconfig/compsrv/default/sas-compsrv
    workspaceserver/default/autoexec.sas
    workspaceserver/default/autoexec_deployment.sas
    workspaceserver/default/autoexec_usermods.sas
    workspaceserver/default/sasv9_usermods.cfg
    workspaceserver/default/workspaceserver_usermods.sh

    ```

1. Restore the usermods files to a directory. This step creates all the usermods files in a sub-directory of the current directory.

    ```sh
    mkdir -p /tmp/server35myfiles
    cd /tmp/server35myfiles
    sudo gunzip < ${PACKAGEDIR}/customerData/viya/server35.demo.sas.com-opt-sas-viya-config-etc.tgz | tar xf - --files-from=/tmp/server35-config.txt
    ls -alR /tmp/server35myfiles/
    ```
    Expected output:
    ```log

    /tmp/intviay02myfiles/workspaceserver/default:
    total 20
    drwxr-xr-x 2 cloud-user cloud-user  147 Aug 20 14:57 .
    drwxr-xr-x 3 cloud-user cloud-user   21 Feb 17  2020 ..
    -rw-r--r-- 1 cloud-user cloud-user  500 Feb 17  2020 autoexec_deployment.sas
    -rw-r--r-- 1 cloud-user cloud-user 1661 Aug 18  2019 autoexec.sas
    -rwxr-xr-x 1 cloud-user cloud-user  288 Aug 18  2019 autoexec_usermods.sas
    -rwxr-xr-x 1 cloud-user cloud-user  376 Aug 18  2019 sasv9_usermods.cfg
    -rwxr-xr-x 1 cloud-user cloud-user  266 Aug 18  2019 workspaceserver_usermods.sh
    ```


### Update the Compute Server Startup using the Configurations CLI

In SAS Viya 4, server startup configuration files for CAS and Compute sessions are no longer stored and maintained in operating system files. Instead they are persisted in the SAS Configuration server (Consul) and read from that location when the server is launched. In this section we will update the files in the SAS Viya configuration with the content from the migration package. [Modifying Server Startup Configuration in SAS Viya](https://communities.sas.com/t5/SAS-Communities-Library/Modifying-Server-Startup-Configuration-in-SAS-Viya/ta-p/726824)

1. Use the configuration plug-in of the sas-viya CLI to get existing autoexec code from SAS Viya 4 into a file and review the content.

    ```bash
    sas-viya configuration configurations download -d sas.compute.server -s compute | jq -r '.items[] | select(.name=="autoexec_code") | .contents' > /tmp/compute_current_autoexec.sas; cat /tmp/compute_current_autoexec.sas
    ```


1. Append the autoexec from the package to the existing autoexec and add the contents to an Environment Variable. We need to also add new line characters because of the way the code is stored in the infrastructure data server.


    ```bash
    cat /tmp/compute_current_autoexec.sas /tmp/autoexec_usermods.sas > /tmp/compute_autoexec.sas

    # escape double quotes and add lf
    sed -i 's/"/\\"/g' /tmp/compute_autoexec.sas
    sed -i 's/$/\\n/' /tmp/compute_autoexec.sas
    COMPUTE_AUTOEXEC=$(cat /tmp/compute_autoexec.sas)
    COMPUTE_AUTOEXEC="${COMPUTE_AUTOEXEC//$'\n'/ }"
    ```

1. Lets see what we will add to the compute autoexec.

    ```bash
    cat /tmp/compute_autoexec.sas
    ```

    ```log
    /* \n
    * This configuration instance contains SAS code to be executed at the startup of the Compute session in the SAS Compute Server.\n
    */\n
    \n
    \n
    /*\n
    * Copyright (c) 2017, SAS Institute Inc., Cary, NC, USA, All Rights Reserved\n
    *\n
    * autoexec_usermods.sas\n
    *\n
    *    This autoexec file extends autoexec.sas.  Place your site-specific include\n
    *    statements in this file.\n
    *\n
    *    Do NOT modify the autoexec.sas file.\n
    *\n
    */\n
    \n
    \n
    # print all resolved code\n
    \n
    options MPRINT;\n
    \n
    /*formats*/ \n
    libname slfmts '/gelcontent/gelcorp/sales/formats';\n
    libname hrfmts '/gelcontent/gelcorp/hr/formats';\n
    options fmtsearch=(slfmts hrfmts);\n
    \n
    /* autoexec code */\n
    libname findata '/gelcontent/gelcorp/finance/data/';\n
    libname hrlib '/gelcontent/gelcorp/hr/data/';\n
    libname saleslib '/gelcontent/gelcorp/sales/data/';\n
    \n
    \n
    ```

1. Create a JSON file to update compute autoexec using the configuration  plugin of the sas-viya CLI. The content of the file is in the environment variable.

    ```bash
    MEDIATYPE=$( sas-viya configuration configurations download -d sas.compute.server -s compute | jq -r '.items[] | select(.name=="autoexec_code") .metadata.mediaType')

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
                "mediaType": "$MEDIATYPE"
            },
            "name": "autoexec_code",
            "contents": "${COMPUTE_AUTOEXEC}"
        }
    ],
    "version": 2
    }
    EOF

    sas-viya  configuration configurations update --file /tmp/compute-autoexec.json
    ```

### OPTIONAL: Update the Compute Autoexec in SAS Environment Manager

In the previous step we used the configuration CLI. This step is **optional** and is provided here to show you how you would update the compute autoexec in SAS Environment Manager.

1. Run the command below to generate a link for SAS Environment Manager. Click on the link in the terminal window

    ```sh
    gellow_urls | grep "${current_namespace} \|SAS Environment Manager"
    ```

1. Sign in to SAS Environment manager as **geladm:lnxsas**.
1. In SAS Environment Manager, select Manage Environment (under ADMINISTRATION) in the Applications menu (Applications menu)
1. In the vertical navigation bar, select Configuration
1. Using the View: drop-down list, choose Definitions and **Select** sas.compute.server

1. Click the edit button next to **Compute service:autoexec_code**

    ![](images/04_05_001.png)

1. Copy the text from inside the corresponding user-modified file that you reviewed, and paste it into the Contents field of the configuration instance, completely replacing the original default text. Click Save.

    ![](images/04_05_002.png)


## Make Formats available to CAS

The main purpose of the CAS startup usermods file was to make user-defined formats available when CAS starts. In Viya 4, when a format library is added by an administrator, the code to recreate it is persisted to the CAS permstore. With this change there is no need to update the usermods file. All we need to do now is make the format libraries available and they are persisted across server restarts.

1. We will make the HR formats available using the cas plugin of the sas-viya cli. You could do this in the formats area of EV.

    ```bash
    sas-viya cas format-libraries create --server cas-shared-default --caslib formats --format-library hrformats --search-order append --source-path /gelcontent/gelcorp/hr/formats/HRFORMATS.sashdat --su
    ```
    Expected output:
    ```log
    The SAS format library "hrformats" was successfully created and was appended to the end of the SAS format search order.
    ```

1. Lets look in the CAS permstore to see what happened. To do that we will exec into the cas container in the CAS controller pod. A lua file was created with the cas format library definition.

    ```sh
    kubectl exec -it sas-cas-server-cas-shared-default-controller -c sas-cas-server -- bash -c "cat /cas/permstore/primaryctrl/addfmtlibs_startup.lua"
    ```
    Expected output:
    ```log
    --------
    -- Format Library persistence file #1, Version 1.0
    --------

    log.info('----------------------------------------')
    log.info('Lua: Running add_fmt_libs.lua')
    log.info('----------------------------------------')

    s:sessionProp_addFmtLib{caslib="casFormatTmp8d09961e-55f9-4b7f-9c84-b3866381f734",fmtLibName="HRFORMATS",name="HRFORMATS.sashdat",replace=true,promote=true}

    s:sessionProp_addFmtLib{caslib="FORMATS",fmtLibName="HRFORMATS",name="HRFORMATS.sashdat",replace=true,promote=true}
    ```

## File Permissions

For the HR data CASLIB, during packaging we set the gatherTables attribute which allowed the migration process to transfer the data. The directory(data) was created during restore with the permissions of the cas service account. Compare that to data_old.

1. View the permissions.

    ```bash
    sudo ls -al /workshop/gelcontent/gelcorp/hr
    ```

    Notice the the ownership and permissions are different.


    ```log
    drwxrws--- 9 sas HR       102 Jul 15 07:45 .
    drwxrwsrwx 8 sas sasusers 100 Jul 15 07:30 ..
    drwxrws--- 2 sas HR        30 Sep  8  2017 code
    drwxr-s--- 2 cas HR       115 Jul 15 07:45 data
    drwxrws--- 2 sas HR       115 Jan 10  2020 data_old
    drwxrws--- 2 sas HR        55 Oct  7  2020 formats
    drwxrws--- 2 sas HR         6 Apr  9  2017 html
    drwxrws--- 2 sas HR         6 Mar 22  2020 models
    drwxrws--- 2 sas HR       173 Sep  6  2017 srcdata
    ```

 2. Fix the ownership and permissions on the directory and its content.

    ```bash
    sudo chown -R sas:HR /workshop/gelcontent/gelcorp/hr/data
    sudo chmod -R 775 /workshop/gelcontent/gelcorp/hr/data
    sudo ls -al /workshop/gelcontent/gelcorp/hr
    ```
    Expected output:
    ```log
    drwxrwsrwx 8 sas sasusers 100 Jul 15 07:30 ..
    drwxrws--- 2 sas HR        30 Sep  8  2017 code
    drwxrwsr-x 2 sas HR       115 Jul 15 07:45 data
    drwxrws--- 2 sas HR       115 Jan 10  2020 data_old
    drwxrws--- 2 sas HR        55 Oct  7  2020 formats
    drwxrws--- 2 sas HR         6 Apr  9  2017 html
    drwxrws--- 2 sas HR         6 Mar 22  2020 models
    drwxrws--- 2 sas HR       173 Sep  6  2017 srcdata
    ```

## Wrap Up

In this section you performed the manual steps required after the migration:

* updated server startup settings
* made formats available to the CAS server
* fixed permissions on restored caslib directories





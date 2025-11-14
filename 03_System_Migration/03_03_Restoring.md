![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

# Restore to Viya on Kubernetes <!-- omit in toc -->

- [Preliminary steps](#preliminary-steps)
- [Build the manifests for the migration restore](#build-the-manifests-for-the-migration-restore)
  - [Build Step 1 Create a manifest file with CAS configuration from the package (01-site.yaml)](#build-step-1-create-a-manifest-file-with-cas-configuration-from-the-package-01-siteyaml)
  - [Build Step 2 create a manifest file to finalize migration and restore CAS configuration and content (03-site-migration.yaml)](#build-step-2-create-a-manifest-file-to-finalize-migration-and-restore-cas-configuration-and-content-03-site-migrationyaml)
  - [Build step 3 create a manifest file to initialize migration and restore the configuration server and the infrastructure data server (02-site-migration-initial.yaml)](#build-step-3-create-a-manifest-file-to-initialize-migration-and-restore-the-configuration-server-and-the-infrastructure-data-server-02-site-migration-initialyaml)
- [Apply the manifests to run the migration restore](#apply-the-manifests-to-run-the-migration-restore)
  - [Apply step 1 site-migration-initial.yaml](#apply-step-1-site-migration-initialyaml)
  - [Apply step 2 site-migration.yaml](#apply-step-2-site-migrationyaml)
- [Post-migration steps](#post-migration-steps)
  - [Restore the kustomization.yaml and site.yaml for future maintenance](#restore-the-kustomizationyaml-and-siteyaml-for-future-maintenance)
- [Wrap Up](#wrap-up)

## Overview  <!-- omit in toc -->

The restore task will need to be performed by a Kubernetes administrator. The process consists of:

* create custom resource definitions for any migrated CAS servers
* create and apply overlays to run the restore job (postgres/consul)
* create and apply overlays to restore CAS content on CAS server startup
* validate that the restore runs succesfully


## Preliminary steps

1. In the course environment we have made the data that Viya will access available to VIya 4 in a persistent volume. This is one approach to making the data available without using the Viya migration package. In this step we rename the **hrdl** folder that we included in the package. We do this so that we can see the alternate approach of including the customer data in the package and having the tools restore it.

    ```bash
    # move hr content to test restore from the package
    sudo mv /workshop/gelcontent/gelcorp/hr/data /workshop/gelcontent/gelcorp/hr/data_old
    ```



1. OPTIONAL: if you skipped creating the package do this.
   
    ```sh
    mkdir -p /workshop/package
    tar -xvf /mnt/shared/server35-migrationpackage/server35-package.tar.gz -C /workshop/package --strip-components 2
    
    ```


2. Set Environment Variables.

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

## Build the manifests for the migration restore

1. Keep a copy of the original manifests.

    <!---
    ```bash
    source  /home/cloud-user/.bashrc
    ```
    --->


    ```bash
    cd ~/project/deploy/${current_namespace}/
    # lets just backup the deploy assets for now
    kustomize build -o site.yaml
    cp -rf  ~/project/deploy/${current_namespace}/ /tmp
    cp site.yaml 00-site.yaml
    cp kustomization.yaml 00-kustomization.yaml
    ```


### Build Step 1 Create a manifest file with CAS configuration from the package (01-site.yaml)

This step will:

   * Replace the default CAS Custom Resource Definition with a "migrated" version, the migrated version is created from the source CAS server definition which has been stored in the migration package.
   * The new CAS Custom Resource Definition contains a volume mount to the migration package.

1. Create a migration directory in the project directory. This directory will hold the yaml files that will support the restore part of the migration process.

    ```bash
    mkdir -p ~/project/deploy/${current_namespace}/site-config/edu/migration
    ```

2. Create the CAS Custom Resource Definition.  The migration package contains a YAML file that provides information about the source system CAS servers. This file is passed to a script that converts it into a Viya 4 CAS Deployment Custom Resource Definition. Additionally, the script copies some other YAML files from sas-bases to site-config.

    * The files are stored under a migration directory {$current_namespace}/site-config/edu/migration
    * The custom resource definition is output in the site-config/edu directory.
    * Additional yaml files required by the process are copied

    ```bash
    export PACKAGEDIR=/workshop/package
    cd ~/project/deploy/${current_namespace}/sas-bases/examples/migration/cas
    chmod 755 *.sh
    ./sas-migration-cas-converter.sh -f  ${PACKAGEDIR}/gelcorp_2020/__default__/cas-shared-default/cas-shared-default.yml -o ~/project/deploy/${current_namespace}/site-config/edu/migration

    # workaround files are not writeable
    chmod -R 755  ~/project/deploy/${current_namespace}/site-config/edu/migration
    cd ~/project/deploy/${current_namespace}

    ```

    Review the output, notice the summary of the CAS configuration.

    ```log
    Thu 13 Nov 2025 02:55:53 PM UTC - running create_variables...
    Thu 13 Nov 2025 02:55:53 PM UTC - backupControllers = 0
    Thu 13 Nov 2025 02:55:53 PM UTC - numberOfNodes = 1
    Thu 13 Nov 2025 02:55:53 PM UTC - copy the cr template to /home/cloud-user/project/deploy/edu/site-config/edu
    Thu 13 Nov 2025 02:55:53 PM UTC - Converting /workshop/package/gelcorp_2020/__default__/cas-shared-default/cas-shared-default.yml into cas-shared-default-migration-cr.yaml...
    Thu 13 Nov 2025 02:55:53 PM UTC - ..................
    Thu 13 Nov 2025 02:55:53 PM UTC - _________________________________________________
    Thu 13 Nov 2025 02:55:53 PM UTC - | sas-migration-cas-converter.sh - complete!     |
    Thu 13 Nov 2025 02:55:53 PM UTC - |________________________________________________|

    ```

3. The new CAS Deployment definition should be reviewed to make sure the generated values make sense for the target environment.

    ```sh
    cat  ~/project/deploy/${current_namespace}/site-config/edu/migration/cas-shared-default-migration-cr.yaml
    ```
    <details><summary> View the Output</summary>

    ```log
    apiVersion: viya.sas.com/v1alpha1
        kind: CASDeployment
        metadata:
        annotations:
            sas.com/sas-access-config: "true"
            sas.com/sas-kerberos-config: "true"
            sas.com/config-init-mode: "initcontainer"
        labels:
            app: sas-cas-operator
            app.kubernetes.io/instance: "cas-shared-default"
            app.kubernetes.io/name: "cas"
            app.kubernetes.io/managed-by: sas-cas-operator
            sas.com/admin: "namespace"
            workload.sas.com/class: cas
        name: "cas-shared-default"
        spec:
        controllerTemplate:
            spec:
            tolerations:
            - key: "workload.sas.com/class"
                operator: "Equal"
                value: "cas"
                effect: "NoSchedule"
            initContainers:
            - image: sas-config-init
                imagePullPolicy: IfNotPresent
                name: sas-config-init
                env: []
                envFrom:
                - configMapRef:
                    name: sas-go-config
                - configMapRef:
                    name: sas-shared-config
                - configMapRef:
                    name: sas-access-config
                - secretRef:
                    name: sas-consul-client
                volumeMounts:
                - mountPath: /cas/config/
                    name: cas-default-config-volume
                - mountPath: /opt/sas/viya/home/commonfiles
                    name: commonfilesvols
                resources:
                limits:
                    memory: 2Gi
                    cpu: 1
                securityContext:
                allowPrivilegeEscalation: false
                capabilities:
                    drop:
                    - ALL
                privileged: false
                readOnlyRootFilesystem: true
            containers:
            - name: cas  # required name for the CAS container
                readinessProbe:
                failureThreshold: 3
                httpGet:
                    path: /internal/state
                    port: 8777
                initialDelaySeconds: 5
                periodSeconds: 10
                #args:  # change the command so we can manually run the entrypoint script and debug cas
                #- while true; do sleep 30; done;
                #command:
                #- /bin/bash
                #- -c
                #- --
                env:
                - name: CASCFG_MODE
                value: "MPP"
                - name: CONSUL_HTTP_ADDR
                value: http://localhost:8500
                - name: CASENV_CONSUL_NAME
                value: "cas-shared-default"
                - name: CASENV_CAS_VIRTUAL_PATH
                value: "/cas-shared-default-http"
                - name: OLD_PERMSTORE_PATH
                value: "/opt/sas/viya/config/etc/cas/default/permstore"
                - name: OLD_DATA_PATH
                value: "/opt/sas/viya/config/data/cas/default"
                - name: CASCFG_MACHINELIST
                value: "/dev/null"
                - name: CASENV_CONSUL_TOKEN
                value: ""
                - name: CASENV_CAS_CONSUL_TOKENLOC
                value: "/opt/sas/viya/config/etc/SASSecurityCertificateFramework/tokens/consul/default/client.token"
                - name: CASENV_CAS_USE_CONSUL
                value: "true"
                - name: SAS_LICENSE
                valueFrom:
                    secretKeyRef:
                    key: SAS_LICENSE
                    name: sas-cas-license
                envFrom:
                - configMapRef:
                    name: sas-shared-config
                - configMapRef:
                    name: sas-java-config
                - configMapRef:
                    name: sas-access-config
                - configMapRef:
                    name: sas-cas-config
                - configMapRef:
                    name: sas-deployment-metadata
                - secretRef:
                    name: sas-consul-client
                image: sas-cas-server
                imagePullPolicy: IfNotPresent
                resources:
                requests:
                    memory: "Ki"
                    cpu: "000m"
                securityContext:
                allowPrivilegeEscalation: false
                privileged: false
                readOnlyRootFilesystem: true
                capabilities:
                    drop:
                    - ALL
                volumeMounts:
                - name: cas-default-permstore-volume
                mountPath: /cas/permstore
                - name: cas-default-data-volume
                mountPath: /cas/data
                - name: cas-default-cache-volume
                mountPath: /cas/cache
                - name: cas-default-config-volume
                mountPath: /cas/config
                - name: cas-tmp-volume
                mountPath: /tmp
                subPath: tmp
                - name: cas-license-volume
                mountPath: /cas/license
                - name: commonfilesvols
                mountPath: /opt/sas/viya/home/commonfiles
                readOnly: true
                - name: podinfo
                mountPath: /etc/podinfo
            imagePullSecrets:
            - name: sas-image-pull-secrets
            serviceAccountName: sas-cas-server
            volumes:
            - name: podinfo
                downwardAPI:
                items:
                    - path: "labels"
                    fieldRef:
                        fieldPath: metadata.labels
            - name: cas-default-permstore-volume
                persistentVolumeClaim:
                claimName: cas-default-permstore
            - name: cas-default-data-volume
                persistentVolumeClaim:
                claimName: cas-default-data
            - name: cas-default-cache-volume
                emptyDir: {}
            - name: cas-default-config-volume
                emptyDir: {}
            - name: cas-tmp-volume
                emptyDir: {}
            - name: cas-license-volume
                secret:
                secretName: sas-cas-license
                items:
                - key: SAS_LICENSE
                    path: license.sas
            - name: commonfilesvols
                persistentVolumeClaim:
                claimName: sas-commonfiles
                readOnly: true
        workers: 2
        backupControllers: 0
        workerTemplate:
            #podSpec - optional worker template
        publishHTTPIngress: true
        routeTemplate:
            spec:
            host: $(INGRESS_HOST)
            metadata:
            annotations: {}
            labels: {}
        ingressTemplate:
            spec:
            rules:
            - host: $(INGRESS_HOST)
            metadata:
            annotations:
                nginx.ingress.kubernetes.io/proxy-body-size: 2048m
                nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
                nginx.ingress.kubernetes.io/proxy-buffer-size: "16k"
            labels: {}
        appendCASAllowlistPaths: []
    ```
    </details>


1.  Edit the new CAS custom resource definition and update the resource values that came from the source system.

    ```bash
    yq eval  -i '.spec.controllerTemplate.spec.containers[0].resources.requests.memory="2Gi"' ~/project/deploy/${current_namespace}/site-config/edu/migration/cas-shared-default-migration-cr.yaml
    yq eval  -i '.spec.controllerTemplate.spec.containers[0].resources.requests.cpu="250m"' ~/project/deploy/${current_namespace}/site-config/edu/migration/cas-shared-default-migration-cr.yaml
    ```

1. Make the migration overlays available in kustomization.yaml. Run this command to update your kustomization.yaml file using the yq tool.

    ```bash
    yq eval -i '.resources += ["site-config/edu/migration"]' ~/project/deploy/${current_namespace}/kustomization.yaml
    ```

    Alternatively, you can add the following line to the resources section of the file::

    ```yaml
    [...]
    resources:
      [... previous resource items ...]
      - site-config/edu/migration
    [...]
    ```

1. The migration directory contains a kustomization.yaml edit it to make the new CAS Custom Resource definition available to the deployment .  Run this command to update your kustomization.yaml file using the yq tool.


    ```bash
    yq eval -i '.resources += ["cas-shared-default-migration-cr.yaml"]' ~/project/deploy/${current_namespace}/site-config/edu/migration/kustomization.yaml
    ```

     Alternatively, you can add the following lines to the resources section of the file:

    ```yaml
    [...]
    resources:
      [... previous resource items ...]
      - site-config/edu/migration/cas-shared-default-migration-cr.yaml
    [...]
    ```

1. The CAS server will require access to the migration package when it starts. In this step mount the package location in the CASDeployment. Add the NFS server and provide the path in the NFS server where the migration package is located  in the` ${current_namespace}/site-config/edu/migration/cas-components/cas-migration-nfs.yaml` file:

    ```bash
    NFS_PATH=/workshop/package
    NFS_SERVER=server.demo.sas.com

    # File to update
    FILE="/home/cloud-user/project/deploy/${current_namespace}/site-config/edu/migration/cas-components/cas-migration.yaml"

    sed -i "s/{{ NFS-MOUNT-PATH }}/\/workshop\/package/g" "$FILE"
    sed -i "s/{{ NFS-SERVER }}/server.demo.sas.com/g" "$FILE"

    echo "Updated $FILE with NFS path: $NFS_PATH and server: $NFS_SERVER"
    ```
    


2. SAS Viya currently has a default CAS Deployment definition. In this step remove the default CASDeployment definition from the `${current_namespace}/kustomization.yaml` file.

    Run this command to update your kustomization.yaml file using the yq tool:

    ```bash
    yq eval  -i 'del(.resources.[] | select (. == "sas-bases/overlays/cas-server"))' ~/project/deploy/${current_namespace}/kustomization.yaml
    ```

3. Using kustomize build the manifest file site.yaml. This will be the kustomization.yaml that will be restored at the end of the process. To this point we have migrated the CAS configuration to SAS Viya so that the CAS server is configured the same in the target environment as it was in the source Viya 3.5 environment.

    ```bash
    cd ~/project/deploy/$current_namespace
    kustomize build -o 01-site.yaml
    cp kustomization.yaml 01-kustomization.yaml
    ```

4. Compare the manifest before and after the changes. The comparison should show that the CAS CRD is changed and includes the mount of the migration package.

    ```sh
    icdiff 00-site.yaml 01-site.yaml
    ```

### Build Step 2 create a manifest file to finalize migration and restore CAS configuration and content (03-site-migration.yaml)

This manifest file will be used in the last step of the restore to trigger the startup of CAS deployment in migration mode. In this mode the CAS content will be restored from the migration package.


1. Edit `{$current_namespace}/kustomization.yaml` file add the following in the configMapGenerator section. (NOTE the SAS_LOG_LEVEL is optional and the log level will be INFO if you do not change it). The configmap provides the **SAS_BACKUP_ID** of the Viya 3.5 package and sets the CAS startup mode to **MIGRATION**.

    Run this command to update your kustomization.yaml file using the yq tool.

     ```bash
     yq eval -i '.configMapGenerator += [{
        "name": "sas-restore-job-parameters",
        "behavior": "merge",
        "literals": [
            "SAS_BACKUP_ID=gelcorp_2020",
            "SAS_DEPLOYMENT_START_MODE=MIGRATION",
            "SAS_LOG_LEVEL=DEBUG"
        ]
        }]' ~/project/deploy/${current_namespace}/kustomization.yaml
     
     ```

     Alternatively, you can add the following line(s) to the resources section of the file:

     ```yaml
     [...]
     configMapGenerator:
       [... previous resource items ...]
       - name: sas-restore-job-parameters
         behavior: merge
         literals:
           - SAS_BACKUP_ID=gelcorp_2020
           - SAS_DEPLOYMENT_START_MODE=MIGRATION
           - SAS_LOG_LEVEL=DEBUG
       [...]
      ```


1. Generate the manifest

    ```bash
    cd ~/project/deploy/${current_namespace}
    kustomize build -o site-migration.yaml
    cp kustomization.yaml 03-kustomization.yaml
    ```

1. Compare the manifest before and after the changes. The configmap with the restore job parameters is added.

    ```sh
    icdiff 01-site.yaml site-migration.yaml
    ```


### Build step 3 create a manifest file to initialize migration and restore the configuration server and the infrastructure data server (02-site-migration-initial.yaml)

In this step the migration package is made available to the migration job. The manifest already contains the ID of the package and the restore mode of migration.

1. Modify `{$current_namespace}/kustomization.yaml` again for the initial phase of migration. Run this command to update your kustomization.yaml file using the yq tool.

    ```bash
    yq eval -i '.resources += ["sas-bases/overlays/migration"]' ~/project/deploy/${current_namespace}/kustomization.yaml
    ```

    Alternatively, you can add the following line to the resources section of the file::

    ```yaml
    [...]
    resources:
        [... previous resource items ...]
        - sas-bases/overlays/migration
    [...]
    ```


1.  Make migration package available to the migration job. From the examples copy the overlay for the nfs volume mount and update the required values.

    ```bash
    cp ~/project/deploy/${current_namespace}/sas-bases/examples/migration/migration-job-nfs-volume.yaml  ~/project/deploy/${current_namespace}/site-config/edu/

    NFS_PATH=/workshop/package
    NFS_SERVER=server.demo.sas.com

    # File to update
    FILE="/home/cloud-user/project/deploy/${current_namespace}/site-config/edu/migration-job-nfs-volume.yaml"

    sed -i "s/{{ NFS-PATH }}/\/workshop\/package/g" "$FILE"
    sed -i "s/{{ NFS-SERVER }}/server.demo.sas.com/g" "$FILE"

    echo "Updated $FILE with NFS path: $NFS_PATH and server: $NFS_SERVER"
    ```


1.  Edit `{$current_namespace}/kustomization.yaml` to add the NFS volume mount overlay to the kustomization.yaml. Run this command to update your kustomization.yaml file using the yq tool.

    ```bash
    yq eval -i '.transformers += ["site-config/edu/migration-job-nfs-volume.yaml"]' ~/project/deploy/${current_namespace}/kustomization.yaml
    ```

    Alternatively, you can add the following line to the resources section of the file::

    ```yaml
    [...]
    transformers:
      [... previous transformers items ...]
      - site-config/edu/migration-job-nfs-volume.yaml
    [...]
    ```


1. Generate the manifest.

    ```bash
    cd ~/project/deploy/${current_namespace}
    kustomize build -o site-migration-initial.yaml
    cp kustomization.yaml 02-kustomization.yaml
    ```

1. Compare the mainfest before and after the changes. The migration restore job is added to the` site-migration-initial.yaml`.

    ```sh
    icdiff site-migration.yaml site-migration-initial.yaml
    ```


## Apply the manifests to run the migration restore


### Apply step 1 site-migration-initial.yaml

This manifest contains the migration config map and the migration job. The process will:

* Mount the migration package into the migration job
* Run the migration job
* Delete the existing CAS Custom Resource Definitions in the namespace

1. Apply the manifest

    ```bash
    cd ~/project/deploy/${current_namespace}
    kubectl apply --selector="sas.com/admin in (cluster-api,cluster-wide,cluster-local,namespace)" \
    -f site-migration-initial.yaml --server-side --force-conflicts
    ```

1. Check the results. View the status of the migration job (it may take a few seconds for the pod to start before you can see the logs)

    ```sh
    kubectl describe job sas-migration-job
    kubectl logs -l "job-name=sas-migration-job" -c sas-migration-job | gel_log
    ```

    If you want to watch process via the logs.

    ```sh
    kubectl logs -f -l "job-name=sas-migration-job" -c sas-migration-job | gel_log
    ```

    When the job is done you should see a number of POD's being restarted:

    ```log

    DEBUG 2022-09-13 19:42:47.443 +0000 [sas-restorejob] - Restarting deployment sas-workflow-manager-app
    DEBUG 2022-09-13 19:42:47.656 +0000 [sas-restorejob] - Default list of StatefulSets to restart sas-workload-orchestrator
    DEBUG 2022-09-13 19:42:47.656 +0000 [sas-restorejob] - List of StatefulSets to restart : sas-workload-orchestrator
    DEBUG 2022-09-13 19:42:47.656 +0000 [sas-restorejob] - NAMESPACE: edu
    DEBUG 2022-09-13 19:42:47.841 +0000 [sas-restorejob] - A StatefulSet with the name sas-workload-orchestrator doesn't exist in this deployment. Not restarting.
    INFO  2022-09-13 19:42:47.841 +0000 [sas-restorejob] - Restore job finished with status Completed.
    ```

1. Check the log for a succesful restore message.

    ```sh
    kubectl logs -f -l "job-name=sas-migration-job" -c sas-migration-job \
                        --tail 1000 | gel_log | grep "restore job completed successfully" -B 3 -A 1
    ```
    
    Expected output:

    ```log
    DEBUG 2021-11-18 13:29:32.752 +0000 [sas-restorejob] - Number of 'casdeployments' found in this deployment: 1
    INFO  2021-11-18 13:29:32.785 +0000 [sas-restorejob] - Successfully deleted custom resources of type casdeployments in edu namespace
    INFO  2021-11-18 13:29:32.785 +0000 [sas-restorejob] - Successfully completed post-restore operations to enable CAS restore.
    INFO  2021-11-18 13:29:32.785 +0000 [sas-restorejob] - The restore job completed successfully.
    DEBUG 2021-11-18 13:29:32.785 +0000 [sas-restorejob] - NMT Restore Status Completed
    ```

1. Check the status of the restore job

    ```sh
    kubectl get jobs -l "sas.com/backup-job-type=migration" \
                     -L "sas.com/sas-backup-id,sas.com/backup-job-type,sas.com/sas-restore-status"
    ```
    
    Expected output:
    
    ```log
    NAME                COMPLETIONS   DURATION   AGE     SAS-BACKUP-ID   BACKUP-JOB-TYPE   SAS-RESTORE-STATUS
    sas-migration-job   1/1           3m29s      6m50s   gelcorp_2020    migration         Completed
    ```

    <!--
    ```bash
    # wait for the restore job to complete
    kubectl wait --for=condition=complete --timeout=1800s job/sas-migration-job
    ``` -->

###  Apply step 2 site-migration.yaml

This manifest will start the CAS Server where data and config will be migrated during startup

1. In order to perform the CAS restore file system migration requires a clean volume. Delete the persistent volume claims.
   
    > NOTE: the step below that deletes the casdeployment should not be required, as the casdeployment should be deleted by the restore job. This step is included for the occasional times when the job fails to delete the cas deployment. If you get an error you can ignore it, this indicates that the job has already deleted the cas deployment,

    ```bash
    kubectl get pvc -l 'sas.com/backup-role=provider,app.kubernetes.io/part-of=cas'
    kubectl delete casdeployment default
    kubectl delete pvc -l 'sas.com/backup-role=provider,app.kubernetes.io/part-of=cas'
    ```

<!---
1. Before the next step stop the Viya Environment. Run the following code to stop Viya and wait for it to stop.
   
    ```sh
    kubectl create job sas-stop-all-`date +%s` --from cronjobs/sas-stop-all
    RUNNING_PODS=$(kubectl get pods  --field-selector=status.phase=Running  -o go-template='{{len .items}}')
    until [ $RUNNING_PODS -lt 2 ]; do  \
          sleep 5; echo Running Pods: $RUNNING_PODS; \
          RUNNING_PODS=$(kubectl get pods  --field-selector=status.phase=Running  -o go-template='{{len .items}}'); \
    done
    ```
--->


2. Apply the manifest. It may take around 20 to 30 minutes for all your pods to start, however you should be able to continue and check the CAS logs.

    ```bash
    cd ~/project/deploy/${current_namespace}
    kubectl apply --selector="sas.com/admin in (cluster-api,cluster-wide,cluster-local,namespace)" \
                  -f site-migration.yaml --server-side --force-conflicts 
    #kubectl create job --from=cronjob/sas-start-all sas-start-all-`date +%s`
    ```


3. Check the results. Check the CAS log for restore messages (it may take a few seconds for the pod to start before you can see the logs)

    ```sh
    sleep 20
    kubectl wait --for condition=established --timeout=60s crd/casdeployments.viya.sas.com
    kubectl wait --for=condition=READY --timeout=300s pod/sas-cas-server-cas-shared-default-controller
    kubectl logs sas-cas-server-cas-shared-default-controller -c sas-cas-server
    ```
    Expected output:
    ```log
    running sas-inventory-cli...
    2020-06-02T22:25:29.23828699Z restoreContent.go:82: Beginning the restore process for SAS Viya archived content: [2020-06-02T22:25:29.238Z]
    2020-06-02T22:25:29.238314742Z restoreContent.go:89: Processing /gelcontent/gelcorp/migration-package/gelcorp_2020/__default__/data
    2020-06-02T22:25:29.239689287Z restoreContent.go:135: Processing /gelcontent/gelcorp/migration-package/gelcorp_2020/__default__/data: SUCCESS
    2020-06-02T22:25:29.239713292Z restoreContent.go:142: Processing cas-shared-default_AppData.dat
    2020-06-02T22:25:29.24134243Z restoreContent.go:185: The caslib "AppData" was not selected to have its contents restored. However, the path for the caslib will be created.
    2020-06-02T22:25:29.241378086Z restoreContent.go:189: Creating the path "/opt/sas/viya/config/data/cas/default/appData/" for the caslib "AppData".
    2020-06-02T22:25:29.241452908Z restoreContent.go:233: No content was archived. Nothing will be extracted but the path for the caslib was created.
    2020-06-02T22:25:29.241473994Z restoreContent.go:244: Processing cas-shared-default_AppData.dat: SUCCESS
    2020-06-02T22:25:29.241483458Z restoreContent.go:142: Processing cas-shared-default_Financial Data.dat
    2020-06-02T22:25:29.243123134Z restoreContent.go:185: The caslib "Financial Data" was not selected to have its contents restored. However, the path for the caslib will be created.
    2020-06-02T22:25:29.24317003Z restoreContent.go:189: Creating the path "/gelcontent/gelcorp/finance/data/" for the caslib "Financial Data".
    2020-06-02T22:25:29.243231937Z restoreContent.go:197: Unable to create the path "/gelcontent/gelcorp/finance/data/" for the caslib "Financial Data": mkdir /gelcontent/gelcorp: permission denied
    ```

4. Check the log to see if migration started. The message should show CAS starting in migration mode and the migration package being located and read.

    ```sh
    kubectl logs sas-cas-server-cas-shared-default-controller -c sas-cas-server | grep -B 1 -A 11 SAS_DEPLOYMENT_START_MODE | gel_log
    ```
    Expected output:
    ```log
    INFO  2021-04-07 21:21:23.167 +0000 [cas-shared-default] - SAS_BACKUP_ID = gelcorp_2020
    INFO  2021-04-07 21:21:23.255 +0000 [cas-shared-default] - SAS_DEPLOYMENT_START_MODE = MIGRATION
    INFO  2021-04-07 21:21:23.342 +0000 [cas-shared-default] - Migration content will be restored.
    INFO  2021-04-07 21:21:23.426 +0000 [cas-shared-default] - setting CAS_MIGRATION_BACKUP_LOCATION to /casbackup/gelcorp_2020/__default__
    INFO  2021-04-07 21:21:23.536 +0000 [cas-shared-default] - migration_complete* breadcrumb does not exist.  This CAS Server has not yet been migrated
    INFO  2021-04-07 21:21:23.620 +0000 [cas-shared-default] - setting MIGRATION_CLI path...
    INFO  2021-04-07 21:21:23.717 +0000 [cas-shared-default] - Migration source permstore found at /casbackup/gelcorp_2020/__default__/cas-shared-default/permstore.
    INFO  2021-04-07 21:21:23.802 +0000 [cas-shared-default] - creating /cas/permstore/primaryctrl
    mkdir: created directory '/cas/permstore/primaryctrl'
    mode of '/cas/permstore/primaryctrl' changed from 0755 (rwxr-xr-x) to 0700 (rwx------)
    INFO  2021-04-07 21:21:23.917 +0000 [cas-shared-default] - copying permstore...
    '/casbackup/gelcorp_2020/__default__/cas-shared-default/permstore/0000eb35-564f-fc4c-bf3b-27f2adaea3a0.casitm' -> '/cas/permstore/primaryctrl/0000eb35-564f-fc4c-bf3b-27f2adaea3a0.casitm'
    '/casbackup/gelcorp_2020/__default__/cas-shared-default/permstore/0c71aed2-4ce9-6740-a84a-3aaeb8e33066.casitm' -> '/cas/permstore/primaryctrl/0c71aed2-4ce9-6740-a84a-3aaeb8e33066.casitm'
    ```
5. Check the log to see if migration includes the archive data restore.

    ```sh
    kubectl logs sas-cas-server-cas-shared-default-controller -c sas-cas-server | grep -A 16 "Beginning the restore process" | gel_log
    ```
    Expected output:
    ```log
    2020-10-06T00:40:17.993755002Z restoreContent.go:82: Beginning the restore process for SAS Viya archived content: [2020-10-06T00:40:17.993Z]
    2020-10-06T00:40:17.993787279Z restoreContent.go:89: Processing /casbackup/gelcorp_2020/__default__/data
    2020-10-06T00:40:17.999017909Z restoreContent.go:135: Processing /casbackup/gelcorp_2020/__default__/data: SUCCESS
    2020-10-06T00:40:17.999047912Z restoreContent.go:142: Processing cas-shared-default_AppData.dat
    2020-10-06T00:40:18.009132245Z restoreContent.go:208: The caslib "AppData" was not selected to have its contents restored. However, the path for the caslib will be created.
    2020-10-06T00:40:18.009181409Z restoreContent.go:212: Creating the path "/cas/data/caslibs/appData" for the caslib "AppData".
    2020-10-06T00:40:18.013618049Z restoreContent.go:256: No content was archived. Nothing will be extracted but the path for the caslib was created.
    2020-10-06T00:40:18.013660721Z restoreContent.go:267: Processing cas-shared-default_AppData.dat: SUCCESS
    2020-10-06T00:40:18.013675368Z restoreContent.go:142: Processing cas-shared-default_Formats.dat
    2020-10-06T00:40:18.022733592Z restoreContent.go:276: The content was archived and is being prepared for extraction.
    2020-10-06T00:40:18.035704207Z archiveContent.go:196: Extracting /cas/data/caslibs/formats/HRFORMATS.sashdat
    2020-10-06T00:40:18.04766585Z archiveContent.go:196: Extracting /cas/data/caslibs/formats/SLFORMATS.sashdat
    2020-10-06T00:40:18.053621353Z archiveContent.go:196: Extracting /cas/data/caslibs/formats/hrformats.sashdat
    2020-10-06T00:40:18.062228819Z archiveContent.go:196: Extracting /cas/data/caslibs/formats/sassuppliedformats.sashdat
    2020-10-06T00:40:18.068798126Z restoreContent.go:461: Processing cas-shared-default_Formats.dat: SUCCESS
    2020-10-06T00:40:18.068828041Z restoreContent.go:142: Processing cas-shared-default_ModelPerformanceData.dat
    2020-10-06T00:40:18.075824441Z restoreContent.go:208: The caslib "ModelPerformanceData" was not selected to have its contents restored. However, the path for the caslib will be created.

    ```

6. Review the CAS Startup log and check what happened with the restore of content from Viya 3.x

    ```sh
    kubectl logs sas-cas-server-cas-shared-default-controller -c sas-cas-server | grep -i  'restoreContent\|archiveContent' | gel_log
    ```

    * what happened to the public caslib?
    * what happend to the caslib salesdl?
    * what happened to the hrdl caslib and its data?
    * what happened to the formats caslib and its data?

7. Check Status of all pods in the environment.

    ```sh
     gel_ReadyViya4 -n edu
    ```

    Expected output:

    ```log
    NOTE: POD labeled sas-readiness in namespace edu is sas-readiness-f9db65997-jvnqp
    NOTE: Viya namespace edu is running Stable 2025.01 : 20250319.1742377621023
    NOTE: All checks passed. Marking as ready. The first recorded failure was 4m6s ago.

    ```

## Post-migration steps

**IMPORTANT** make sure you reset the files or the migration steps will attempt to run again the next time you do a kuztomize and build.

### Restore the kustomization.yaml and site.yaml for future maintenance

1. Restore `kustomization.yaml` and `site.yaml` to the state that can be used to maintain the deployment. This step removes all the temporary changes required to perform the migration.

    ```bash
    cd ~/project/deploy/${current_namespace}
    rm kustomization.yaml
    rm site.yaml
    cp 01-kustomization.yaml kustomization.yaml
    cp 01-site.yaml site.yaml
    # copy the migration files to a different directory, just to keep the project directory clean
    mkdir -p ~/project/deploy/${current_namespace}/migrfiles
    mv *migration* ~/project/deploy/${current_namespace}/migrfiles
    mv 0*  ~/project/deploy/${current_namespace}/migrfiles
    
    ```
## Wrap Up

In this practice exercise you

* `Created a new CAS Custom Resource definition` for SAS Viya based on the CAS settings read from the source environment, and stored in the migration package.
* Ran the `migration restore job` to restores the infrastructure data server content, and configuration server content from the migration package.
* Started the CAS server in migration mode to restore the CAS content from the migration package.
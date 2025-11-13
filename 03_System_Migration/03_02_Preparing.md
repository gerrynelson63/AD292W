![Global Enablement & Learning](https://gelgitlab.race.sas.com/GEL/utilities/writing-content-in-markdown/-/raw/master/img/gel_banner_logo_tech-partners.jpg)

#  Prepare  <!-- omit in toc -->

- [Check the status of the deployment](#check-the-status-of-the-deployment)
- [Create PVC for Migration Package](#create-pvc-for-migration-package)
- [Copy the migration package to the PVC](#copy-the-migration-package-to-the-pvc)
  - [Copy the Data to the Persistent Volume using a Kubernetes Job](#copy-the-data-to-the-persistent-volume-using-a-kubernetes-job)
- [Rename HRDL](#rename-hrdl)
- [Wrap Up](#wrap-up)

## Introduction  <!-- omit in toc -->

Planning and packaging is complete. The remaining steps are performed on the Viya target environment using Remote Desktop Manager to connect to `server35` as the `cloud-user` with the password `lnxsas`.

## Check the status of the deployment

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
    ```

1. In Remote Deskop Manager connect to `server - SSH` as cloud-user and check the status of the "edu" namespace.

    ```bash
    gel_ReadyViya4 -n $current_namespace -r 25
    ```

1. `gel_ReadyViya4`  will provide you with a status of the startup process.  It will continue to monitor your startup progress until all pods are responding or the timeout is reached.  At some point, you should see a set of messages like these that indicate you can move on.   As long as the number of PODS not respnding continues to decrease you are making progress.

    ```log
    NOTE: POD labeled sas-readiness in namespace edu is sas-readiness-99b7fdd56-tc8qg
    NOTE: All checks passed. Marking as ready. The first recorded failure was 35m58s ago.
    NOTE: Readiness detected.
    ```

## Create PVC for Migration Package


1. Create a persistent volume in the k8s cluster for the migration package. This task will most likely be performed by the k8s administrator.


    ```bash
    tee ~/project/deploy/${current_namespace}/site-config/edu/migration_package_pvc.yaml > /dev/null <<EOF

    apiVersion: v1
    kind: PersistentVolumeClaim
    metadata:
      name: sas-migration-package-volume
      labels:
        pvcname: sas-migration-package-volume
    spec:
      accessModes:
      - ReadWriteMany
      resources:
        requests:
          storage: 10Gi

    EOF
    ```
1.  Run this command to update your kustomization.yaml file using the yq tool. In the **resources** section add the line - site-config/edu/migration_package_pvc.yaml

    ```bash
    yq eval -i '.resources += ["site-config/edu/migration_package_pvc.yaml"]' ~/project/deploy/${current_namespace}/kustomization.yaml
    ```

    Alternatively, Using your favorite editor, modify the /${current_namespace}/kustomization.yaml in the current project directory to reference the new overlays.

    ```yaml
    [...]
    resources:
      [... previous resource items ...]
      - site-config/edu/migration_package_pvc.yaml
    [...]
    ```

2. Generate a new site.yaml and review the changes.

    ```bash
    cd ~/project/deploy/$current_namespace
    cp site.yaml sitebefore.yaml
    kustomize build -o site.yaml
    ```

3. Run the following command to view the changes in site.yaml. The changes are in green in the right column.

    ```sh
    icdiff sitebefore.yaml site.yaml
    ```

4. Apply the kustomization to build the manifests in site.yaml.

    ```bash
    cd ~/project/deploy/$current_namespace
    kubectl apply -f site.yaml -l pvcname=sas-migration-package-volume
    ```

    Expected output:

    ```log
    persistentvolumeclaim/sas-migration-package-volume created
    ```

5. Lets keep a backup of our project directory before we try the migration

    ```bash
    tar -cvf /tmp/${current_namespace}.tar.gz ~/project/deploy/$current_namespace
    ```

## Copy the migration package to the PVC


1. Check that the Persistent Volume was created.

    ```sh
     kubectl describe pvc sas-migration-package-volume
    ```

    Expected output:
    
    ```log
    Name:          sas-migration-package-volume
    Namespace:     edu
    StorageClass:  managed-nfs-storage
    Status:        Bound
    Volume:        pvc-084fd256-992c-45c6-b8e8-074691da55ea
    Labels:        pvcname=sas-migration-package-volume
                  sas.com/admin=cluster-local
                  sas.com/deployment=sas-viya
    Annotations:   pv.kubernetes.io/bind-completed: yes
                  pv.kubernetes.io/bound-by-controller: yes
                  volume.beta.kubernetes.io/storage-provisioner: edu/nfs
                  volume.kubernetes.io/storage-provisioner: edu/nfs
    Finalizers:    [kubernetes.io/pvc-protection]
    Capacity:      10Gi
    Access Modes:  RWX
    VolumeMode:    Filesystem
    Used By:       <none>
    Events:
      Type    Reason                 Age                From                                                                                  Message
      ----    ------                 ----               ----                                                                                  -------
      Normal  ExternalProvisioning   84s (x2 over 84s)  persistentvolume-controller                                                           Waiting for a volume to be created either by the external provisioner 'edu/nfs' or manually by the system administrator. If volume creation is delayed, please verify that the provisioner is running and correctly registered.
      Normal  Provisioning           84s                edu/nfs_nfs-client-provisioner-678cccf769-htqbw_c611b0aa-e074-4792-a88b-f64deb243ea6  External provisioner is provisioning volume for claim "edu/sas-migration-package-volume"
      Normal  ProvisioningSucceeded  84s                edu/nfs_nfs-client-provisioner-678cccf769-htqbw_c611b0aa-e074-4792-a88b-f64deb243ea6  Successfully provisioned volume pvc-084fd256-992c-45c6-b8e8-074691da55ea
   

    ```

### Copy the Data to the Persistent Volume using a Kubernetes Job

1. Copy the migration package. This simple job will copy the migration package from its source location on NFS to the Persistent Volume inside the kubernetes environment.

1. First lets copy the migration package from the mounted location on `server35` to the Viya NFS server.
    
    ```sh
    sudo cp  -r /mnt/migration/package /workshop
    sudo chmod -R 777 /workshop/package/
    ```

2. Create a Kubernetes ConfigMap with parameters for the job.

    ```bash
    # source directory all files will be copied
    _mysource=/workshop/package

    # target persistent volume claim
    _targetclaim=sas-migration-package-volume

    #target directory
    _targetdir=/

    tee ~/project/deploy/${current_namespace}/site-config/edu/gel-sas-copy-data-configmap.yaml > /dev/null << EOF
    ---
    apiVersion: v1
    data:
      _SOURCEDIR: ${_mysource}
      _TARGETCLAIM: ${_targetclaim}
      _TARGETDIR: ${_targetdir}
    kind: ConfigMap
    metadata:
      annotations: {}
      name: gel-copy-data-parameters
      namespace: ${current_namespace}

    EOF
    ```

3. Create the Kubernetes Job that will copy the package to the PVC.
   
    > NOTE: we are using a container image that exists in our registry and will support the OS commands that we need.

    ```bash
    _deploymentNodeFQDN=$(hostname -f)
    echo ${_deploymentNodeFQDN}

    tee ~/project/deploy/${current_namespace}/site-config/edu/gel-sas-copy-data.yaml > /dev/null << EOF

    apiVersion: batch/v1
    kind: Job
    metadata:
      name:  gel-sas-copy-data
      labels:
        app.kubernetes.io/name: gel-sas-copy-data
    spec:
        template:
          spec:
            containers:
            - name: copydata
              image: eduweb.exnet.sas.com:8443/edu/edu_ldapadmin
              envFrom:
              - configMapRef:
                  name: gel-copy-data-parameters
              command: ["/bin/sh","-c"]
              args:
                - echo Starting copy from \$(_SOURCEDIR) to PVC \$(_TARGETCLAIM) and directory \$(_TARGETDIR)  ;
                  mkdir -p /target_location\$(_TARGETDIR);
                  cp -rp /source_location/* /target_location\$(_TARGETDIR);
                  ls -al /target_location\$(_TARGETDIR);
                  echo Completed;
              volumeMounts:
                - name: viya-source-location
                  mountPath: /source_location
                - name: viya-target-location
                  mountPath: /target_location
            securityContext:
              fsGroup: 1001
              runAsGroup: 1001
              runAsUser: 1001
              supplementalGroups:
              - 2003
              - 3000
              - 3001
              - 3002
              - 3003
              - 3004
              - 3005
              - 3006
              - 3007
            volumes:
            - name: viya-source-location
              nfs:
                server: ${_deploymentNodeFQDN}
                path: "${_mysource}"
            - name: viya-target-location
              persistentVolumeClaim:
                claimName: ${_targetclaim}
            restartPolicy: Never

    EOF
    ```

4. Apply the manifest to start the Job.

    ```bash
    kubectl apply -f  ~/project/deploy/${current_namespace}/site-config/edu/gel-sas-copy-data-configmap.yaml
    kubectl apply -f  ~/project/deploy/${current_namespace}/site-config/edu/gel-sas-copy-data.yaml
    ```

5. Check if the job completed (1/1 Completions)

    ```sh
    kubectl wait --for=condition=Complete job/gel-sas-copy-data
    kubectl get job gel-sas-copy-data
    ```
    Expected output:
    ```log
    NAME                COMPLETIONS   DURATION   AGE
    gel-sas-copy-data   1/1           44s        44s
    ```

6. View the log of the job to check if the data has been copied to the PVC.

    ```sh
    kubectl logs -l job-name=gel-sas-copy-data
    ```

    ```log
    Starting copy from /workshop/package to PVC sas-migration-package-volume and directory /
    total 16
    drwxrwxrwx  4 root root 4096 Nov 13 14:25 .
    drwxr-xr-x  1 root root 4096 Nov 13 14:29 ..
    drwxrwxrwx+ 3 1001 1001 4096 Nov 13 13:48 customerData
    drwxrwxrwx+ 3 1001 1001 4096 Nov 13 13:48 gelcorp_2020
    Completed

    ```

7. Delete the job

    ```sh
    kubectl delete job gel-sas-copy-data
    ```

## Rename HRDL

1. In the course environment we have made the data that Viya will access available to VIya 4 in a persistent volume. This is one approach to making the data available without using the Viya migration package. In this step we rename the **hrdl** folder that we included in the package. We do this so that we can see the alternate approach of including the customer data in the package and having the tools restore it.

    ```bash
    # move hr content to test restore from the package
    sudo mv /workshop/gelcontent/gelcorp/hr/data /workshop/gelcontent/gelcorp/hr/data_old
    ```


## Wrap Up

In this practice exercise you:

* Created a PVC inside the SAS Viya edu namespace
* Copied the migration package to the PVC.

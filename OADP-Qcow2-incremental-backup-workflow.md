OADP glues the VirtualMachineBackup together.

High Level Steps:
* OADP DPA has kubevirt-datamover enabled
  kubevirt-datamover plugin (e.g. aws) 
1. user enables incremental backup on VM
  a. This in turn creates the target PV/PVC combo for backups.  VM restart required
  b. ConfigMap w/ VolumePolicy created w/
     policy: kubevirt, Not: skip, backup or fsbackup.
     With volume matching to the VM w/ label
 
2. An OADP / Velero Cr created
  a. ( opens question ) datamover = kubevirt
  b. SnapMoveData: true
  c. Backup cr specifies the  volumepolicy and has a match

3. Velero process the backup
   * kubevirt-datamover-plugin: 
   * checks the requisites, plugin will run on every vm instance in namespace
     * supported / prereqs?
     * volumepolicy matches PVC for VM.
     * dataUpload with spec, datamover = kubevirt
     * if all reqs are OK.. creates dataupload cr
4. KubeVirt DataMoverController 
 
   * OADP temporary PVC OADP_VMB_TEMP ( temp ) point to the VirtualMachineBackup, in the vmb spec
   * creates  VirtualMachineBackup that points to OADP_VMB_TEMP / Tracker ( if needed )
   * once the VMB is complete
5.  In the OADP DataMoverController 
   * Now OADP mounts PVC OADP_VMD_TEMP
   * Uploads: 
     * qcow2 snapshot
     * vmb cr, vmb-tracker or json w/ the data.
     * this could be stored as a json list of image names in s3 so OADP understands the incremental order
     * 

6. On incremental backup.. OADP checks the latestCheckpoint from S3
latestCheckpoint
The checkpoint of the latest backup, updated by the backup controller. This checkpoint will serve as the base for the next incremental backup when providing this tracker as a reference. This struct will consist of the needed information to redefine Libvirt's checkpoint XML and will consist of:

RESTORE: Scott has this :) 

References:
* Vep 25: https://github.com/kubevirt/enhancements/blob/main/veps/sig-storage/incremental-backup.md
* OADP: https://github.com/openshift/oadp-operator/pull/2037/
* Storage Agnostic CBT using qemu:  https://issues.redhat.com/browse/CNV-61530


```mermaid
sequenceDiagram
    autonumber
    participant OADP as OADP_Velero
    participant Backup as OADP_Backup
    participant kubevirt-datamover-plugin as kubevirt-datamover-plugin
    participant Controller as VMBackup_Controller
    participant Handler as Virt_Handler
    participant Launcher as Virt_Launcher
    participant Libvirt as Libvirt_QEMU
    participant DataMover as KubeVirt-DataMover
    participant S3 as S3_Storage

    Note over OADP, Libvirt: **Phase 1: OADP Backup with KubeVirt-Datamover (Push Mode)**
    OADP-->OADP_Backup: Backup Created
    OADP_Backup-->kubevirt-datamover-plugin: Check Volume Policy  
    kubevirt-datamover-plugin-->>OADP: Volume Policy Match Found
    OADP->>API: 2. Create VirtualMachineBackup VirtualMachineBackupTracker CR<br/>(ref: VM, Target PVC)
    API-->>Controller: 3. Watch Event: New VirtualMachineBackup CR

    Controller->>API: 4. Check VM & PVC Status
    Controller->>API: 5. Hot-plug Target PVC to Virt_Launcher
    API-->>Launcher: Mount PVC as directory

    Controller->>Handler: 6. Command: Start Backup
    Handler->>Launcher: Forward Backup Command
    
    Launcher->>Libvirt: 7. FSFreeze
    Libvirt-->>Launcher: Frozen
    
    Launcher->>Libvirt: 8. virDomainBackupBegin (Push Mode)<br/>Target: Mounted PVC Path
    activate Libvirt
    Libvirt->>Libvirt: 9. Create Checkpoint / Bitmap
    Libvirt-->>Launcher: Backup Job Started
    
    Launcher->>Libvirt: 10. FSThaw
    Libvirt-->>Launcher: Thawed
    
    Note right of Libvirt: QEMU writes changed blocks<br/>to the hot-plugged PVC
    Libvirt->>Libvirt: Streaming Data to PVC...
    
    Libvirt-->>Launcher: 11. Backup Job Completed
    deactivate Libvirt

    Launcher->>Handler: 12. Report Success
    Handler->>Controller: Update Status: Succeeded
    
    Controller->>API: 13. Update VirtualMachineBackup Status: Done
    Controller->>API: 14. Hot-unplug Target PVC

    Note over OADP, S3: **Phase 2: Offsite Backup (S3 Upload)**
    OADP->>API: 15. Get VirtualMachineBackup (Status: Done)
    
    Note right of OADP:  OADP Backup
    OADP->>API: 16. Get VirtualMachine CR
    OADP->>API: 17. Get VirtualMachineBackupTracker CR
    OADP->>API: 18. Get VirtualMachineBackup CR
    
    OADP->>S3: 19. Upload Manifest Bundle (VM, VMB, VMBT)
    
    Note right of OADP: Upload Data Volume (qcow2)
    OADP->>DataMover: 20. Trigger Volume Upload (Target PVC)
    DataMover->>API: 21. Mount Target PVC
    activate DataMover
    DataMover->>S3: 22. Stream qcow2 Data to S3
    S3-->>DataMover: Upload Complete
    deactivate DataMover
    DataMover->>OADP: 23. Report Upload Success
    
    OADP->>S3: 24. Finalize Backup Metadata
```

Related PR's:
* [VMBackup: support incremental backup](https://github.com/kubevirt/kubevirt/pull/16285)
* [Add checkpoint redefinition support for incremental backups after VM restart](https://github.com/kubevirt/kubevirt/pull/16448)
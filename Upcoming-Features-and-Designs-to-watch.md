# Features in discussion and under design or in progress

## Velero milestone v1.17
  * [v.1.17 tracker](https://github.com/vmware-tanzu/velero/milestone/58)

## Various improvements of b/r for CNV VM's
  * [Backup Storage Location Server](https://github.com/openshift/oadp-operator/pull/1830)
  * [managing Kopia repositories via BSL and new BSLR](https://github.com/openshift/oadp-operator/pull/1827)
  * Single file restore from an OADP backup - no posted design yet.
  * qcow2 based, storage agnostic [incremental backups for CNV VMs](https://hackmd.io/UX2J3KA2R2KrU7RUT2JkKw)

## RFE's and Design's we're watching
 * [CSI Change Block Tracking](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/3314-csi-changed-block-tracking/README.md)
 * [Enhancement: incremental backup with CBT](https://github.com/kubevirt/enhancements/pull/26)
 * [VEP #41: Object Graph API for VM Dependencies](https://github.com/alromeros/enhancements/blob/6587d68e05c33439aeccea2a30789641153f0043/veps/sig-storage/vm-object-graph.md) 

## OADP CLI
 * [OADP krew plugin](https://github.com/migtools/oadp-cli)
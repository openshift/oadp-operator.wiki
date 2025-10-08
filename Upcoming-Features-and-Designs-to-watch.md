# Features in discussion and under design or in progress

## How to test the latest changes
  * [Install & Build from Source (Non-OLM)](https://github.com/openshift/oadp-operator/blob/oadp-dev/docs/developer/install_from_source.md)

## Upstream content for OADP-1.6.0
  * [v.1.17 released](https://github.com/vmware-tanzu/velero/releases/tag/v1.17.0)
  * [v.1.18 milestone](https://github.com/vmware-tanzu/velero/milestone/59)

## Various improvements of b/r for CNV VM's
  * [Backup Storage Location Server](https://github.com/openshift/oadp-operator/pull/1830)
  * [managing Kopia repositories via BSL and new BSLR](https://github.com/openshift/oadp-operator/pull/1827)
  * Single file restore from an OADP backup - no posted design yet.
  * qcow2 based, storage agnostic [incremental backups for CNV VMs](https://hackmd.io/UX2J3KA2R2KrU7RUT2JkKw)

## Next Z Stream Release info
  * OADP-1.5.2 - est Oct 8 2025
  * OADP-1.4.6 - est 4th quarter 2025
  * OADP-1.3.8 - est 4th quarter 2025

## RFE's and Design's we're watching
 * [CSI Change Block Tracking](https://github.com/kubernetes/enhancements/blob/master/keps/sig-storage/3314-csi-changed-block-tracking/README.md)
 * [Enhancement: incremental backup with CBT](https://github.com/kubevirt/enhancements/pull/26)
 * [VEP #41: Object Graph API for VM Dependencies](https://github.com/alromeros/enhancements/blob/6587d68e05c33439aeccea2a30789641153f0043/veps/sig-storage/vm-object-graph.md) 

## OADP CLI
 * [OADP krew plugin](https://github.com/migtools/oadp-cli)
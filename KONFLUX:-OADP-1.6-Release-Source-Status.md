# OADP Release Source Comparison

**Branch:** `oadp-1.6` | **Generated:** 2026-04-23 13:04 EDT

## Sources

| Source | Repos | Detail |
|--------|------:|--------|
| Pyxis (oadp.yaml) | 15 | releng/pyxis-repo-configs @ main |
| ocp-build-data | 19 | openshift-eng/ocp-build-data @ oadp-1.6 |
| image-references | 19 | openshift/oadp-operator @ oadp-1.6 |
| Konflux stage | 20 | releng/konflux-release-data @ main  (oadp-advisory-stage-1-6) |
| Konflux prod | 20 | releng/konflux-release-data @ main  (oadp-advisory-prod-1-6) |
| **Union** | **19** | 7 skipped |

## Source Pipeline

```
ocp-build-data ───┬──→ Pyxis          (container catalog)
(build configs)   ├──→ image-refs     (operator bundle)
                  └──→ Konflux ───┬──→ Stage  (advisory)
                                  └──→ Prod   (advisory)
```

## Comparison Matrix

| # | Repository | Pyxis | Stage | Prod | OBD | Delivery | ImgRef | From |
|--:|------------|:-----:|:-----:|:----:|:---:|:--------:|:------:|------|
| 1 | `oadp/oadp-cli-binaries-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-cli-binaries:oadp-1.6` |
| 2 | `oadp/oadp-hypershift-velero-plugin-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/hypershift-oadp-plugin:oadp-1.6` |
| 3 | `oadp/oadp-kubevirt-datamover-controller-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/kubevirt-datamover-controller:oadp-1.6` |
| 4 | `oadp/oadp-kubevirt-datamover-plugin-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/kubevirt-datamover-plugin:oadp-1.6` |
| 5 | `oadp/oadp-kubevirt-velero-plugin-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/kubevirt-velero-plugin:oadp-1.6` |
| 6 | `oadp/oadp-mustgather-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-must-gather:oadp-1.6` |
| 7 | `oadp/oadp-non-admin-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-non-admin:oadp-1.6` |
| 8 | `oadp/oadp-rhel9-operator` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-operator:oadp-1.6` |
| 9 | `oadp/oadp-velero-plugin-for-aws-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/velero-plugin-for-aws:oadp-1.6` |
| 10 | `oadp/oadp-velero-plugin-for-gcp-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/velero-plugin-for-gcp:oadp-1.6` |
| 11 | `oadp/oadp-velero-plugin-for-legacy-aws-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/velero-plugin-for-legacy-aws:oadp-1.6` |
| 12 | `oadp/oadp-velero-plugin-for-microsoft-azure-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/velero-plugin-for-microsoft-azure:oadp-1.6` |
| 13 | `oadp/oadp-velero-plugin-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/openshift-velero-plugin:oadp-1.6` |
| 14 | `oadp/oadp-velero-rhel9` | — | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/velero:oadp-1.6` |
| 15 | `oadp/oadp-vm-file-restore-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-vm-file-restore:oadp-1.6` |
| 16 | `oadp/oadp-vmdp-binaries-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-vmdp-binaries:oadp-1.6` |
| 17 | `oadp/oadp-vmfr-access-filebrowser-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-vmfr-access-filebrowser:oadp-1.6` |
| 18 | `oadp/oadp-vmfr-access-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-vmfr-access:oadp-1.6` |
| 19 | `oadp/oadp-vmfr-access-sshd-rhel9` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | `quay.io/konveyor/oadp-vmfr-access-sshd:oadp-1.6` |

## Issues

**No issues found. All sources are in sync!** ✅

## Score

**19/19 repos in sync (100%)**


OADP Rebase Status: oadp-1.6
2026-03-31 08:32 MDT
══════════════════════════════════════════════════════════════════════

Wave 1 — Independent Dependencies
  Repo                  Rebase   Go       CI       Deps     Quay     Konflux
  ────────────────────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/kopia        ✅        1.25     —        ✅        —        —      
                        → project-velero/kopia @ v0.22.3-velero-patch
  openshift/restic      SKIP
  migtools/filebrowser  ✅        1.25     ✅        ✅        30m ago  rhel_9_golang_1.25
                        → filebrowser/filebrowser @ master
                        📦 oadp-vmfr-access-filebrowser: 30m ago
  migtools/oadp-vmdp    ✅        1.25.0   —        ✅        20h ago  rhel_9_golang_1.25
                        → migtools/kopia @ oadp-1.6
                        📦 oadp-vmdp-binaries: 20h ago

Wave 2 — Velero Integration
  Repo              Rebase   Go       CI       Deps     Quay     Konflux
  ────────────────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/velero  ✅        1.25.7   ✅        1/1      30m ago  rhel_9_golang_1.25
                    → vmware-tanzu/velero @ release-1.18
                    📦 velero: 30m ago

Wave 3 — Plugins and Operator
  Repo                                         Rebase   Go       CI       Deps     Quay     Konflux
  ───────────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/kubevirt-velero-plugin              ✅        1.25.7   ❌        1/1      0/1      rhel_9_golang_1.24
                                               → kubevirt/kubevirt-velero-plugin @ main
                                               📦 kubevirt-velero-plugin: missing :oadp-1.6
  openshift/hypershift-oadp-plugin             —        1.25.7   —        1/1      —        rhel_9_golang_1.25
                                                 ⚡ openshift/velero: 5ef912f438f6 → 
  openshift/oadp-operator                      ✅        1.25.7   ✅        1/2      30m ago  rhel_9_golang_1.25
                                               📦 oadp-operator: 30m ago
                                                 ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-aws              ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                               → vmware-tanzu/velero-plugin-for-aws @ v1.14.0
                                               📦 velero-plugin-for-aws: 30m ago
                                                 ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-legacy-aws       ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                               📦 velero-plugin-for-legacy-aws: 30m ago
                                                 ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-microsoft-azure  ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                               → vmware-tanzu/velero-plugin-for-microsoft-azure @ v1.14.0
                                               📦 velero-plugin-for-microsoft-azure: 30m ago
                                                 ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-gcp              ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                               → vmware-tanzu/velero-plugin-for-gcp @ v1.14.0
                                               📦 velero-plugin-for-gcp: 30m ago
                                                 ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Wave 4 — Downstream Controllers
  Repo                                    Rebase   Go       CI       Deps     Quay     Konflux
  ──────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/oadp-non-admin                 ✅        1.25.7   ✅        0/2      30m ago  rhel_9_golang_1.25
                                          📦 oadp-non-admin: 30m ago
                                            ⚡ openshift/oadp-operator: 55e2b151fd3d → 78e9e80c2239
                                            ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/openshift-velero-plugin       ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                          📦 openshift-velero-plugin: 30m ago
                                            ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/kubevirt-datamover-controller  ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                          📦 kubevirt-datamover-controller: 30m ago
                                            ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-vm-file-restore           ✅        1.25.7   ✅        0/1      30m ago  rhel_9_golang_1.25
                                          📦 oadp-vm-file-restore: 30m ago
                                          📦 oadp-vmfr-access: 30m ago
                                          📦 oadp-vmfr-access-sshd: 30m ago
                                            ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Wave 5 — Final Dependents
  Repo                                Rebase   Go       CI       Deps     Quay     Konflux
  ──────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/oadp-must-gather          ✅        1.25.7   ✅        0/3      30m ago  rhel_9_golang_1.25
                                      📦 oadp-must-gather: 30m ago
                                        ⚡ migtools/oadp-non-admin: 57d6de0bc09a → 9544aafe5ecd
                                        ⚡ openshift/oadp-operator: 55e2b151fd3d → 78e9e80c2239
                                        ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-cli                   ✅        1.25.7   ✅        3/4      ⚠️ 6d ago  ❌      
                                      📦 oadp-cli-binaries: 6d ago
                                        ⚡ openshift/oadp-operator: 5ab90032ec18 → 78e9e80c2239
  migtools/kubevirt-datamover-plugin  ✅        1.25.7   ✅        0/2      30m ago  rhel_9_golang_1.25
                                      📦 kubevirt-datamover-plugin: 30m ago
                                        ⚡ migtools/kubevirt-datamover-controller: 5aa68a3b0bae → e07bb531b5be
                                        ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Issues (3 errors, 1 warnings):
  ❌  migtools/kubevirt-velero-plugin           no ci-operator config for branch oadp-1.6 in openshift/release
  ❌  migtools/kubevirt-velero-plugin           no images found with tag oadp-1.6 on quay.io; push upstream images
  ❌  migtools/oadp-cli                         no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.6/images
  ⚠️   migtools/oadp-cli                         all 1 entries commented out in image-references; uncomment in https://github.com/openshift/oadp-operator/blob/oadp-1.6/bundle/image-references when ready

(12 additional dep/image errors shown inline above with ⚡ and 📦)

Score: 5/18 repos ready (27%)

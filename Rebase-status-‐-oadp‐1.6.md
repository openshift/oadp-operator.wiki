# OADP Rebase Status: oadp-1.6

OADP Rebase Status: oadp-1.6
2026-03-24 07:32 MDT
══════════════════════════════════════════════════════════════════════

Wave 1 — Independent Dependencies
  Repo                  Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/kopia        ✅        ✅        1.25     —        ✅        —        —      
                        → project-velero/kopia @ v0.22.3-velero-patch
  openshift/restic      SKIP
  migtools/filebrowser  ✅        ✅        1.25     ✅        ✅        rhel_9_golang_1.25  —      
                        → filebrowser/filebrowser @ master
  migtools/oadp-vmdp    ✅        ✅        1.25.0   —        ✅        —        0/1    
                        → migtools/kopia @ oadp-1.6
                        📦 oadp-vmdp: missing :oadp-1.6

Wave 2 — Velero Integration
  Repo              Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/velero  ✅        ✅        1.25.7   ✅        1/1      rhel_9_golang_1.25  31m ago
                    → vmware-tanzu/velero @ release-1.18

Wave 3 — Plugins and Operator
  Repo                                         Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ───────────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/oadp-operator                      ✅        ✅        1.25.7   ✅        1/2      rhel_9_golang_1.25  31m ago
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-aws              ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                               → vmware-tanzu/velero-plugin-for-aws @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-legacy-aws       ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-microsoft-azure  ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                               → vmware-tanzu/velero-plugin-for-microsoft-azure @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-gcp              ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                               → vmware-tanzu/velero-plugin-for-gcp @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Wave 4 — Downstream Controllers
  Repo                                    Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ──────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/oadp-non-admin                 ✅        ✅        1.25.7   ✅        0/2      rhel_9_golang_1.25  30m ago
                                          ⚡ openshift/oadp-operator: 55e2b151fd3d → 5ab90032ec18
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/openshift-velero-plugin       ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/kubevirt-datamover-controller  ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  31m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-vm-file-restore           ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.24  31m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
                                          📦 oadp-vm-file-restore: 31m ago
                                          📦 oadp-vmfr-access: 31m ago
                                          📦 oadp-vmfr-access-sshd: 31m ago
                                          📦 oadp-vmfr-access-filebrowser: 31m ago

Wave 5 — Final Dependents
  Repo                                Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ──────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/oadp-must-gather          ✅        ✅        1.25.7   ✅        0/3      rhel_9_golang_1.25  31m ago
                                      ⚡ migtools/oadp-non-admin: 57d6de0bc09a → 9544aafe5ecd
                                      ⚡ openshift/oadp-operator: 55e2b151fd3d → 5ab90032ec18
                                      ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-cli                   ✅        ✅        1.25.0   ✅        0/4      —        20h ago
                                      ⚡ migtools/oadp-non-admin: a9be4321819c → 9544aafe5ecd
                                      ⚡ openshift/oadp-operator: a21288a0f20b → 5ab90032ec18
                                      ⚡ openshift/velero: fbab83cfc995 → 216dd62a1caf
                                      ⚡ migtools/kopia: 20bfabbfc7a0 → b68c22afd36d
  migtools/kubevirt-datamover-plugin  ✅        ✅        1.25.7   ✅        0/2      —        31m ago
                                      ⚡ migtools/kubevirt-datamover-controller: 5aa68a3b0bae → e07bb531b5be
                                      ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Issues (13 errors, 0 warnings):

whayutin@fedora:~/OPENSHIFT/git/KONFLUX_ART/oadp-rebase/tools/resource ~/.bashrc^Cus 
whayutin@fedora:~/OPENSHIFT/git/KONFLUX_ART/oadp-rebase/tools/rebase-status$ ./rebase-status -hide-dependency-details oadp-1.6

OADP Rebase Status: oadp-1.6
2026-03-24 13:30 MDT
══════════════════════════════════════════════════════════════════════

Wave 1 — Independent Dependencies
  Repo                  Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/kopia        ✅        ✅        1.25     —        ✅        —        —      
                        → project-velero/kopia @ v0.22.3-velero-patch
  openshift/restic      SKIP
  migtools/filebrowser  ✅        ✅        1.25     ✅        ✅        rhel_9_golang_1.25  —      
                        → filebrowser/filebrowser @ master
  migtools/oadp-vmdp    ✅        ✅        1.25.0   —        ✅        —        0/1    
                        → migtools/kopia @ oadp-1.6
                        📦 oadp-vmdp: missing :oadp-1.6

Wave 2 — Velero Integration
  Repo              Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/velero  ✅        ✅        1.25.7   ✅        1/1      rhel_9_golang_1.25  29m ago
                    → vmware-tanzu/velero @ release-1.18

Wave 3 — Plugins and Operator
  Repo                                         Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ───────────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/oadp-operator                      ✅        ✅        1.25.7   ✅        1/2      rhel_9_golang_1.25  29m ago
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-aws              ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                               → vmware-tanzu/velero-plugin-for-aws @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-legacy-aws       ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-microsoft-azure  ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                               → vmware-tanzu/velero-plugin-for-microsoft-azure @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/velero-plugin-for-gcp              ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                               → vmware-tanzu/velero-plugin-for-gcp @ v1.14.0
                                               ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Wave 4 — Downstream Controllers
  Repo                                    Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ──────────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  migtools/oadp-non-admin                 ✅        ✅        1.25.7   ✅        0/2      rhel_9_golang_1.25  29m ago
                                          ⚡ openshift/oadp-operator: 55e2b151fd3d → 5ab90032ec18
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  openshift/openshift-velero-plugin       ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/kubevirt-datamover-controller  ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.25  29m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-vm-file-restore           ✅        ✅        1.25.7   ✅        0/1      rhel_9_golang_1.24  29m ago
                                          ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
                                          📦 oadp-vm-file-restore: 29m ago
                                          📦 oadp-vmfr-access: 29m ago
                                          📦 oadp-vmfr-access-sshd: 29m ago
                                          📦 oadp-vmfr-access-filebrowser: 29m ago

Wave 5 — Final Dependents
  Repo                                Rebase Cfg  Rebase   Go       Prow Cfg  Deps     Konflux  Image  
  ──────────────────────────────────  ───────  ───────  ───────  ───────  ───────  ───────  ───────
  openshift/oadp-must-gather          ✅        ✅        1.25.7   ✅        0/3      rhel_9_golang_1.25  29m ago
                                      ⚡ migtools/oadp-non-admin: 57d6de0bc09a → 9544aafe5ecd
                                      ⚡ openshift/oadp-operator: 55e2b151fd3d → 5ab90032ec18
                                      ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf
  migtools/oadp-cli                   ✅        ✅        1.25.7   ✅        4/4      —        1h ago 
  migtools/kubevirt-datamover-plugin  ✅        ✅        1.25.7   ✅        0/2      rhel_9_golang_1.25  29m ago
                                      ⚡ migtools/kubevirt-datamover-controller: 5aa68a3b0bae → e07bb531b5be
                                      ⚡ openshift/velero: b283a9b047e0 → 216dd62a1caf

Issues (12 errors, 0 warnings):

Score: 4/16 repos ready (25%)

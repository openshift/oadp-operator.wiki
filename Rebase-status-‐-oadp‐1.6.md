# OADP Rebase Status: oadp-1.6

_Generated 2026-03-31 16:33 CEST_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**5/18 repos ready (27%)** | 15 errors | 1 warnings

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-03-31](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | — | ✅ | [2026-03-30](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [release-1.18](https://github.com/vmware-tanzu/velero/tree/release-1.18) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-03-31](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (1/7)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [main](https://github.com/kubevirt/kubevirt-velero-plugin/tree/main) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | ❌ | 1/1 | ❌ | [rhel_9_golang_1.24](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | [1.25.7](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 1/1 | — | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | [2026-03-31](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/vmware-tanzu/velero-plugin-for-aws/tree/v1.14.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/vmware-tanzu/velero-plugin-for-microsoft-azure/tree/v1.14.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.0](https://github.com/vmware-tanzu/velero-plugin-for-gcp/tree/v1.14.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :package: [kubevirt-velero-plugin](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags): missing `:oadp-1.6`
- :x: no ci-operator config for branch oadp-1.6 in openshift/release
- :x: no images found with tag oadp-1.6 on quay.io; push upstream images

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `5ef912f438f6` → ``

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | [2026-03-31](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | [2026-03-31](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `55e2b151fd3d` → `78e9e80c2239`
  - [`3b96bb0b2809`](https://github.com/openshift/oadp-operator/commit/3b96bb0b2809f19604863fbdf683b2e8d6aebdb0) UPSTREAM: <carry>: Update image tags from latest to oadp-1.6
  - [`1bcef165c7ef`](https://github.com/openshift/oadp-operator/commit/1bcef165c7ef8579ddf5f8cb27fce34b249b391a) Merge pull request #2118 from mpryc/oadp-1.6-img-references
  - [`ffb20f90e792`](https://github.com/openshift/oadp-operator/commit/ffb20f90e79278f1c26871255c923e9368846d15) add konflux files
  - [`b16e9829c9d3`](https://github.com/openshift/oadp-operator/commit/b16e9829c9d34d67f34c22a179fcb5eaa9bf2c96) deploy CatalogSource in openshift-marketplace to allow reuse across namespaces
  - [`12f0913c8885`](https://github.com/openshift/oadp-operator/commit/12f0913c8885a019abc6f55a1cdf9bfdef30961f) Merge pull request #2123 from openshift-cherrypick-robot/cherry-pick-2119-to-oadp-1.6
  - [`221039653c97`](https://github.com/openshift/oadp-operator/commit/221039653c97a63e6ba7cef1bb8d74c66d2ea60c) Merge pull request #2120 from weshayutin/konflux-oadp16
  - [`13a72f5f1c2c`](https://github.com/openshift/oadp-operator/commit/13a72f5f1c2c6a0d64f55ef10c0eb7663b36e016) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`5ab90032ec18`](https://github.com/openshift/oadp-operator/commit/5ab90032ec18dbfc96cb8fb6ea43794afc5f14cd) set oadp-1.6 to the 1.6 bundle versions etc. (#2131)
  - [`a946aa926d9f`](https://github.com/openshift/oadp-operator/commit/a946aa926d9f400880e6dd384b2bda0c48c5f5d1) update art configuration for oadp-1.6 (#2132)
  - [`5904ffc7ceed`](https://github.com/openshift/oadp-operator/commit/5904ffc7ceedf4b26a43ca9a2ac0e85d83772316) kick out any repo not 100% ready to build
  - [`e67db6002b5f`](https://github.com/openshift/oadp-operator/commit/e67db6002b5fdec7ae0370b772143c1ce82b3884) Merge pull request #2137 from weshayutin/oadp16100
  - [`1427ccf391e1`](https://github.com/openshift/oadp-operator/commit/1427ccf391e1b7053af4a8338863ed9fca711a32) license has to be copied by konflux.Dockerfile (#2138)
  - [`b74f4102f18e`](https://github.com/openshift/oadp-operator/commit/b74f4102f18e13b38d099adf9c311f55fb577d1e) [WILL REVERT] remove all non-critical containers from 1.6 to get a build to stage (#2141)
  - [`6ff37ab480ec`](https://github.com/openshift/oadp-operator/commit/6ff37ab480ec046edad07f5c4e81384677b553af) Revert "[WILL REVERT] remove all non-critical containers from 1.6 to get a bu…"
  - [`152f440f9ace`](https://github.com/openshift/oadp-operator/commit/152f440f9ace1ee7403c4af32b4b3a14adc41d52) Merge pull request #2142 from openshift/revert-2141-revertme
  - [`78e9e80c2239`](https://github.com/openshift/oadp-operator/commit/78e9e80c2239fe976fe302a6f20255694a0e60e8) Fix image-references for oadp-1.6: add missing entries, uncomment all (#2145)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-03-31)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-03-31)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-03-31)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/3 | [2026-03-31](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 3/4 | [2026-03-24](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | ❌ |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-03-31](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `57d6de0bc09a` → `9544aafe5ecd`
  - [`9544aafe5ecd`](https://github.com/migtools/oadp-non-admin/commit/9544aafe5ecd0dcdb8a63a71298df9ee0d504b01) [oadp-1.6] add konflux.Dockerfile to dev (#332)
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `55e2b151fd3d` → `78e9e80c2239`
  - [`3b96bb0b2809`](https://github.com/openshift/oadp-operator/commit/3b96bb0b2809f19604863fbdf683b2e8d6aebdb0) UPSTREAM: <carry>: Update image tags from latest to oadp-1.6
  - [`1bcef165c7ef`](https://github.com/openshift/oadp-operator/commit/1bcef165c7ef8579ddf5f8cb27fce34b249b391a) Merge pull request #2118 from mpryc/oadp-1.6-img-references
  - [`ffb20f90e792`](https://github.com/openshift/oadp-operator/commit/ffb20f90e79278f1c26871255c923e9368846d15) add konflux files
  - [`b16e9829c9d3`](https://github.com/openshift/oadp-operator/commit/b16e9829c9d34d67f34c22a179fcb5eaa9bf2c96) deploy CatalogSource in openshift-marketplace to allow reuse across namespaces
  - [`12f0913c8885`](https://github.com/openshift/oadp-operator/commit/12f0913c8885a019abc6f55a1cdf9bfdef30961f) Merge pull request #2123 from openshift-cherrypick-robot/cherry-pick-2119-to-oadp-1.6
  - [`221039653c97`](https://github.com/openshift/oadp-operator/commit/221039653c97a63e6ba7cef1bb8d74c66d2ea60c) Merge pull request #2120 from weshayutin/konflux-oadp16
  - [`13a72f5f1c2c`](https://github.com/openshift/oadp-operator/commit/13a72f5f1c2c6a0d64f55ef10c0eb7663b36e016) Fix CLI E2E tests missing ReadyToStart backup/restore phase (#2129)
  - [`5ab90032ec18`](https://github.com/openshift/oadp-operator/commit/5ab90032ec18dbfc96cb8fb6ea43794afc5f14cd) set oadp-1.6 to the 1.6 bundle versions etc. (#2131)
  - [`a946aa926d9f`](https://github.com/openshift/oadp-operator/commit/a946aa926d9f400880e6dd384b2bda0c48c5f5d1) update art configuration for oadp-1.6 (#2132)
  - [`5904ffc7ceed`](https://github.com/openshift/oadp-operator/commit/5904ffc7ceedf4b26a43ca9a2ac0e85d83772316) kick out any repo not 100% ready to build
  - [`e67db6002b5f`](https://github.com/openshift/oadp-operator/commit/e67db6002b5fdec7ae0370b772143c1ce82b3884) Merge pull request #2137 from weshayutin/oadp16100
  - [`1427ccf391e1`](https://github.com/openshift/oadp-operator/commit/1427ccf391e1b7053af4a8338863ed9fca711a32) license has to be copied by konflux.Dockerfile (#2138)
  - [`b74f4102f18e`](https://github.com/openshift/oadp-operator/commit/b74f4102f18e13b38d099adf9c311f55fb577d1e) [WILL REVERT] remove all non-critical containers from 1.6 to get a build to stage (#2141)
  - [`6ff37ab480ec`](https://github.com/openshift/oadp-operator/commit/6ff37ab480ec046edad07f5c4e81384677b553af) Revert "[WILL REVERT] remove all non-critical containers from 1.6 to get a bu…"
  - [`152f440f9ace`](https://github.com/openshift/oadp-operator/commit/152f440f9ace1ee7403c4af32b4b3a14adc41d52) Merge pull request #2142 from openshift/revert-2141-revertme
  - [`78e9e80c2239`](https://github.com/openshift/oadp-operator/commit/78e9e80c2239fe976fe302a6f20255694a0e60e8) Fix image-references for oadp-1.6: add missing entries, uncomment all (#2145)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `5ab90032ec18` → `78e9e80c2239`
  - [`a946aa926d9f`](https://github.com/openshift/oadp-operator/commit/a946aa926d9f400880e6dd384b2bda0c48c5f5d1) update art configuration for oadp-1.6 (#2132)
  - [`5904ffc7ceed`](https://github.com/openshift/oadp-operator/commit/5904ffc7ceedf4b26a43ca9a2ac0e85d83772316) kick out any repo not 100% ready to build
  - [`e67db6002b5f`](https://github.com/openshift/oadp-operator/commit/e67db6002b5fdec7ae0370b772143c1ce82b3884) Merge pull request #2137 from weshayutin/oadp16100
  - [`1427ccf391e1`](https://github.com/openshift/oadp-operator/commit/1427ccf391e1b7053af4a8338863ed9fca711a32) license has to be copied by konflux.Dockerfile (#2138)
  - [`b74f4102f18e`](https://github.com/openshift/oadp-operator/commit/b74f4102f18e13b38d099adf9c311f55fb577d1e) [WILL REVERT] remove all non-critical containers from 1.6 to get a build to stage (#2141)
  - [`6ff37ab480ec`](https://github.com/openshift/oadp-operator/commit/6ff37ab480ec046edad07f5c4e81384677b553af) Revert "[WILL REVERT] remove all non-critical containers from 1.6 to get a bu…"
  - [`152f440f9ace`](https://github.com/openshift/oadp-operator/commit/152f440f9ace1ee7403c4af32b4b3a14adc41d52) Merge pull request #2142 from openshift/revert-2141-revertme
  - [`78e9e80c2239`](https://github.com/openshift/oadp-operator/commit/78e9e80c2239fe976fe302a6f20255694a0e60e8) Fix image-references for oadp-1.6: add missing entries, uncomment all (#2145)
- :x: no ocp-build-data config; add YAML to https://github.com/openshift-eng/ocp-build-data/tree/oadp-1.6/images
- :warning: all 1 entries commented out in image-references; uncomment in https://github.com/openshift/oadp-operator/blob/oadp-1.6/bundle/image-references when ready

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `5aa68a3b0bae` → `e07bb531b5be`
  - [`b6c57ed1ba22`](https://github.com/migtools/kubevirt-datamover-controller/commit/b6c57ed1ba22c12c983d883874e1113a06138d2b) first pass at konflux.dockerfile
  - [`e07bb531b5be`](https://github.com/migtools/kubevirt-datamover-controller/commit/e07bb531b5be002d05c78d4b810775571803980e) Merge pull request #37 from weshayutin/konfluxdockerfile16
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `b283a9b047e0` → `216dd62a1caf`
  - [`7c3d43deea92`](https://github.com/openshift/velero/commit/7c3d43deea922e50e25225b7755c1d2901580106) add konflux.Dockerfile to oadp-1.6
  - [`dede500be7d1`](https://github.com/openshift/velero/commit/dede500be7d1ca0ca6b262da6e3ba61815c5e2b7) Merge pull request #487 from weshayutin/konfluxdocker16
  - [`ea6ee3767138`](https://github.com/openshift/velero/commit/ea6ee37671385cd0f0f2675126291b147bf056f9) update velero version to 1.18.0
  - [`216dd62a1caf`](https://github.com/openshift/velero/commit/216dd62a1caff1bc14840f1a9685755ebf8e435a) Merge pull request #489 from weshayutin/velver

---

<details>
<summary>Column legend</summary>

| Column | Description |
| --- | --- |
| **Component** | Repository name (links to rebase PRs) |
| **Upstream** | Upstream repo and branch/tag being rebased from |
| **Rebase CI** | Prow rebasebot job status badge (links to job history) |
| **Rebase** | Rebase config + rebasebot scratch branch ready |
| **Go** | Go version detected in the repo |
| **CI** | CI operator config exists in openshift/release |
| **Deps** | Internal OADP dependency sync status |
| **Quay** | Upstream [quay.io](https://quay.io/organization/konveyor) image tag + [bundle/image-references](https://github.com/openshift/oadp-operator) entry |
| **Konflux** | Build pipeline: `konflux.Dockerfile` + [ocp-build-data](https://github.com/openshift-eng/ocp-build-data) config |

</details>

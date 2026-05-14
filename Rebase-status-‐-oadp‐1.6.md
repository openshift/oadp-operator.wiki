# OADP Rebase Status: oadp-1.6

_Generated 2026-05-14 11:57 EDT_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**15/18 repos ready (83%)** | 3 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-05-14](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0 (tc 1.25.4)](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-05-14](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.1-rc.2](https://github.com/velero-io/velero/tree/v1.18.1-rc.2) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 3 — Plugins and Operator (7/7)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | [1.25.7 (tc 1.25.8)](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | [2026-05-14](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1-rc.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1-rc.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1-rc.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1-rc.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1-rc.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1-rc.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `216dd62a1caf` → ``

## :white_check_mark: Wave 4 — Downstream Controllers (4/4)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 2/2 | [2026-05-14](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | [2026-05-14](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-05-14)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-05-14)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-05-14)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 0/3 | [2026-05-14](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.7 (tc 1.25.8)](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 0/4 | [2026-05-14](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-05-14](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `03ad3c0ae86b` → `4a3e1cbcc9f1`
  - [`ccf764463901`](https://github.com/migtools/oadp-non-admin/commit/ccf76446390115f0e43d3a9b0cb8dd77191c5a8f) [oadp-1.6] fix: pass logger to UpdateBackupStorageLocation (#337)
  - [`8f6a50410312`](https://github.com/migtools/oadp-non-admin/commit/8f6a504103120010cb47f9128eed154b724271f0) Merge https://github.com/migtools/oadp-non-admin:oadp-1.6 (ccf7644) into oadp-1.6 (#338)
  - [`756a2b2f9d7f`](https://github.com/migtools/oadp-non-admin/commit/756a2b2f9d7f4933e0e23250b6676fbcd7333886) Fix OADP-7562: handle wildcard in scoped excluded cluster resources
  - [`92f303d75a94`](https://github.com/migtools/oadp-non-admin/commit/92f303d75a9418d85a9680dc7ca704bddbab57f3) Add wildcard test cases and log warning on type assertion failure
  - [`35518f3cc5e4`](https://github.com/migtools/oadp-non-admin/commit/35518f3cc5e47b185129096598e34f3c1ee645c7) Merge pull request #340 from openshift-cherrypick-robot/cherry-pick-333-to-oadp-1.6
  - [`d67dc9c96cf5`](https://github.com/migtools/oadp-non-admin/commit/d67dc9c96cf5f563092aafee3d9c99df80597f0f) UPSTREAM: <drop>: Updating go modules
  - [`4a3e1cbcc9f1`](https://github.com/migtools/oadp-non-admin/commit/4a3e1cbcc9f100c2dd87a5553537a750a1d6ba19) Merge pull request #343 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `6428bd7263ff` → `97d7869ddc37`
  - [`03bc55dd5bb8`](https://github.com/openshift/oadp-operator/commit/03bc55dd5bb845e9b88ccb1443ac66b2faa2e501) Require region in BSL validation when s3Url is set
  - [`aaafb7be3884`](https://github.com/openshift/oadp-operator/commit/aaafb7be38847767ad544b01f57e93697a3d77a3) Update error message for missing region in AWS BackupStorageLocation configuration
  - [`ce1397a60c74`](https://github.com/openshift/oadp-operator/commit/ce1397a60c74f592406409ae236a94e7d6163872) Use context-specific error messages for missing BSL region
  - [`7e983a326691`](https://github.com/openshift/oadp-operator/commit/7e983a32669112a28fb1b4e720a61fed91b0e08c) Add logging support to UpdateBackupStorageLocation function
  - [`71e018031c89`](https://github.com/openshift/oadp-operator/commit/71e018031c8912f34b34eed592a0c4a0e38a6987) Fix nil config skipping AWS region auto-detection and checksumAlgorithm
  - [`e39eb6356e59`](https://github.com/openshift/oadp-operator/commit/e39eb6356e5945c1d0198a3808a3713a48a484da) Fix test expecting nil config after nil-config initialization
  - [`b739e831c4f9`](https://github.com/openshift/oadp-operator/commit/b739e831c4f9509342105b591ac27b426a6db46a) Fix infinite reconciliation loop in BSL region auto-detection
  - [`226a5c9f5c0a`](https://github.com/openshift/oadp-operator/commit/226a5c9f5c0a69c2f61377bf2014cf05657a03c5) OADP-7882: add dpa config to disable early csi polling interval (#2181)
  - [`3fa373056bd6`](https://github.com/openshift/oadp-operator/commit/3fa373056bd649c512bff1ab9514577667a91f6f) Merge pull request #2182 from openshift-cherrypick-robot/cherry-pick-2109-to-oadp-1.6
  - [`3e5093aaa29d`](https://github.com/openshift/oadp-operator/commit/3e5093aaa29dead543ad50cf19a47c2f1e12e886) UPSTREAM: <drop>: Updating go modules
  - [`37db61e60c88`](https://github.com/openshift/oadp-operator/commit/37db61e60c88988d2794950b1801b4955145d0f4) Merge pull request #2188 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8a3bca5943c2`](https://github.com/openshift/oadp-operator/commit/8a3bca5943c2a2954a6e39753da34ef37ea4572e) feat: add KubevirtDatamoverConfig to DPA for max incremental backups
  - [`aea619599717`](https://github.com/openshift/oadp-operator/commit/aea619599717182f68ca598f0e0f109365537c0e) fix: strengthen update-path test for --max-incremental-backups arg
  - [`10f46b534983`](https://github.com/openshift/oadp-operator/commit/10f46b534983812ef875979e9199e8bd2dde49aa) fix: align struct field formatting to pass gci lint
  - [`ed8395e40724`](https://github.com/openshift/oadp-operator/commit/ed8395e40724bb90073c86bd0dfe65c4c01a6856) Merge pull request #2189 from openshift-cherrypick-robot/cherry-pick-2179-to-oadp-1.6
  - [`c532b538ee45`](https://github.com/openshift/oadp-operator/commit/c532b538ee455a282316117ff15f38d0f2130dd5) feat: add podLabels and podAnnotations support for maintenance and data mover pods
  - [`19115f458638`](https://github.com/openshift/oadp-operator/commit/19115f458638a9466dadafb4469d851b9207ae05) fix: add /tmp emptyDir volume to KDM controller deployment
  - [`793a88f26e18`](https://github.com/openshift/oadp-operator/commit/793a88f26e1869b04ccfabda3c854949f253470f) test: verify /tmp emptyDir volume on KDM controller deployment
  - [`f25224edcea7`](https://github.com/openshift/oadp-operator/commit/f25224edcea7f564adb87ee3bac1152f1d43029b) Merge pull request #2197 from openshift-cherrypick-robot/cherry-pick-2191-to-oadp-1.6
  - [`c3b16b5ef027`](https://github.com/openshift/oadp-operator/commit/c3b16b5ef027ed582e8a92b2f40544824b35f345) Merge pull request #2192 from openshift-cherrypick-robot/cherry-pick-2190-to-oadp-1.6
  - [`9a8cfdd233d9`](https://github.com/openshift/oadp-operator/commit/9a8cfdd233d96e24e4d549c637aab4e86c77d104) UPSTREAM: <drop>: Updating go modules (#2199)
  - [`dd4d3e2ac024`](https://github.com/openshift/oadp-operator/commit/dd4d3e2ac024dab79ac924815e7254a0ad6c9c66) UPSTREAM: <drop>: Updating go modules
  - [`97d7869ddc37`](https://github.com/openshift/oadp-operator/commit/97d7869ddc37656a5be223eb187e7800081ea114) Merge pull request #2202 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `ea34d4d90057` → `1507da80091a`
  - [`77945d91762b`](https://github.com/openshift/velero/commit/77945d91762b48cb2786330f97478488bdc7ca38) [release-1.18] Add CI check for invalid characters in file paths (#9691)
  - [`4c91959f235b`](https://github.com/openshift/velero/commit/4c91959f235b3fc156e571feab03304669d37862) Backport PR #9693 and #9700 to Release-1.18 (#9731)
  - [`8f81ac101c97`](https://github.com/openshift/velero/commit/8f81ac101c974ebbc4f1a982a2164028212ded23) Fix wildcard expansion when includes is empty and excludes has wildcards (#9684)
  - [`640a33c8d482`](https://github.com/openshift/velero/commit/640a33c8d4821fa09496a06f325400818705db32) Merge pull request #9743 from Joeavaikath/cherrypick-9684
  - [`780f5518a511`](https://github.com/openshift/velero/commit/780f5518a511bfcdb92be3491f5098703ad67f99) Fix CVEs for v1.18.1
  - [`4a1f63331db9`](https://github.com/openshift/velero/commit/4a1f63331db92a80daed7476d80a84d7c2dbfb1d) Merge pull request #9748 from blackpiglet/1.18/1.18.1_cves
  - [`80cd737447de`](https://github.com/openshift/velero/commit/80cd737447de121070d094ccdbe8d8c008df051f) changelog for 1.18.1
  - [`c3b4ef518cc4`](https://github.com/openshift/velero/commit/c3b4ef518cc49438ffd12a93c1dac61b75e8e813) Merge pull request #9752 from Lyndon-Li/release-1.18
  - [`5c8d117ac156`](https://github.com/openshift/velero/commit/5c8d117ac156319bb21695047f2e80e420e54096) add concurrency limit to go-releaser
  - [`a43cd11060e5`](https://github.com/openshift/velero/commit/a43cd11060e5c06a1a4fd626d3dbee1adb19e4c0) Merge pull request #9756 from Lyndon-Li/release-1.18
  - [`ff706b0e9450`](https://github.com/openshift/velero/commit/ff706b0e94501ee06e7a7eaf272c58b72524017c) fix go-releaser upload error
  - [`32880613b9d3`](https://github.com/openshift/velero/commit/32880613b9d37912b03489a7dd845a7c99cfa794) Merge pull request #9758 from Lyndon-Li/release-1.18
  - [`a906ab3066f3`](https://github.com/openshift/velero/commit/a906ab3066f346c95f91053c2a39304d3d892026) Set permissions to the actions
  - [`552848c28635`](https://github.com/openshift/velero/commit/552848c28635090ae5fb2182fde08262b1a2f56f) Fix error in auto-request-review action
  - [`1005067c7b56`](https://github.com/openshift/velero/commit/1005067c7b5623ae2729c45fa71fa34559146eb1) Merge pull request #9755 from reasonerjt/cp-gitaction-fix-1.18
  - [`614674babafb`](https://github.com/openshift/velero/commit/614674babafb99173cd90bb6904eb960c9c2d4dc) fix docker hub push error
  - [`7832e3a2f026`](https://github.com/openshift/velero/commit/7832e3a2f026a30143c0d0a86c0571c3ed453592) Merge branch 'release-1.18' into release-1.18
  - [`7590359d7b48`](https://github.com/openshift/velero/commit/7590359d7b4856ef177d869f8909029a9a307de1) Merge pull request #9764 from Lyndon-Li/release-1.18
  - [`1c121619dbff`](https://github.com/openshift/velero/commit/1c121619dbfff1cfec01fd40b954e6ce95d1b90b) Bump Golang version for the Windows Dockerfile.
  - [`bd42e3633a72`](https://github.com/openshift/velero/commit/bd42e3633a723043d99e5e96b819149c62cbb44c) Merge pull request #9766 from blackpiglet/xj014661/1.18/update_windows_dockerfile
  - [`a7597dbf864f`](https://github.com/openshift/velero/commit/a7597dbf864fbcccce83d22a6af07d624a59147b) merge upstream/v1.18.1-rc.1 into oadp-1.6
  - [`85f6fe5765da`](https://github.com/openshift/velero/commit/85f6fe5765dab8a325d2fccc9308d876c7c07da9) skip subresource in resource discovery (#6688)
  - [`00d60e6c998f`](https://github.com/openshift/velero/commit/00d60e6c998f05f66bec5063531fe559f688cd82) fix issue 6753
  - [`4fc11d8002cf`](https://github.com/openshift/velero/commit/4fc11d8002cfa3599756ac7ee57324bca98a872c) Update restore controller logic for restore deletion (#6761)
  - [`ddc5b72b36a8`](https://github.com/openshift/velero/commit/ddc5b72b36a8f502f7a1498ac8d9cca6cab4d5b4) Fix #6752: add namespace exclude check.
  - [`8a744aa55012`](https://github.com/openshift/velero/commit/8a744aa550128f82ff5d0b2fc9db7f982ebf3a51) add csi snapshot data movement doc
  - [`5ae8851b0fd7`](https://github.com/openshift/velero/commit/5ae8851b0fd7c3adbfc520e0cf63bbaecbb495c4) Modify changelogs for v1.12
  - [`4b3a077d6f28`](https://github.com/openshift/velero/commit/4b3a077d6f28bbb35f0b0acdcf2251c731c6e82b) issue 6786:always delete VSC regardless of the deletion policy
  - [`f2f5cff7331e`](https://github.com/openshift/velero/commit/f2f5cff7331e1213b1668a0acc7c5173bfe41c7a) issue: move plugin depdending podvolume functions to util pkg
  - [`689a4429b33a`](https://github.com/openshift/velero/commit/689a4429b33ad99d4117bd8112be3b80194a4fd0) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`cd4178ed5bc4`](https://github.com/openshift/velero/commit/cd4178ed5bc47c16433653e6891338b1c21de847) changelog
  - [`5fa6c9756386`](https://github.com/openshift/velero/commit/5fa6c9756386239e4b9e5dfed99ba3d8c5ccd821) Add support for block volumes (#6680) (#6897)
  - [`05b45176be2e`](https://github.com/openshift/velero/commit/05b45176be2ef240f1759f25318f777fe415b6d1) Replace the base image with paketobuildpacks image
  - [`a2bf44b8ac55`](https://github.com/openshift/velero/commit/a2bf44b8ac55d63d08c03e957565172878e47e5e) issue 6734: spread backup pod evenly
  - [`7763408ab1fa`](https://github.com/openshift/velero/commit/7763408ab1fa3e53ea60d911393f7a55e411b042) Add doc links for new features to release note
  - [`e59db61a7786`](https://github.com/openshift/velero/commit/e59db61a7786a5ff713a8b650c471abbe1aa5835) fix issue 6647
  - [`811824c474ae`](https://github.com/openshift/velero/commit/811824c474ae9267798bf075bf211414f4f021a6) Perf improvements for existing resource restore
  - [`605ae2db4fb1`](https://github.com/openshift/velero/commit/605ae2db4fb12b499644f52de54f1268c402f2be) issue #6807: Retry failed create when using generateName
  - [`718e734cfa97`](https://github.com/openshift/velero/commit/718e734cfa975833b409c10826128fdb8d8e629e) Import auth provider plugins
  - [`47d0598259b5`](https://github.com/openshift/velero/commit/47d0598259b598c1cc5c11da79438fa023a16d71) Add v1.12.1 changelog
  - [`c40ce3738e16`](https://github.com/openshift/velero/commit/c40ce3738e16acad3882ffddca816ff909968edc) Make Windows build skip BlockMode code.
  - [`709f1ba4f827`](https://github.com/openshift/velero/commit/709f1ba4f82758ba38b618c81daaf660b131c43f) udmrepo use region specified in BSL when s3URL is empty
  - [`b2b1d00a92fd`](https://github.com/openshift/velero/commit/b2b1d00a92fd67ac4136328bc665594d977d8890) Change v1.12.1 changelog
  - [`255c328dedd1`](https://github.com/openshift/velero/commit/255c328dedd125d964015954d31487018f000f80) Dockerfile.ubi/travis local files
  - [`421295b1fd1f`](https://github.com/openshift/velero/commit/421295b1fd1f75396ae09bfa879dd3e5a4508024) Add BZ + Publish automation to repo (#82)
  - [`eec43c08b8c9`](https://github.com/openshift/velero/commit/eec43c08b8c9ec1ea3b333d1f24dec5273813feb) remove dependabot config from fork
  - [`14d71719eef6`](https://github.com/openshift/velero/commit/14d71719eef6696aa7f26ea67689e4494af2cc94) Create Makefile.prow
  - [`45c5c95cc88b`](https://github.com/openshift/velero/commit/45c5c95cc88bbbddeaf7a52e96b2643b0c576f9d) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`8bb5f0d337e5`](https://github.com/openshift/velero/commit/8bb5f0d337e592a653d91b7deb1d5f114ae10769) build velero-helper binary for datamover pod
  - [`a1423e98d4a8`](https://github.com/openshift/velero/commit/a1423e98d4a83d12307a90ee4e08d80933c059e5) restore: Use warning when Create IsAlreadyExist and Get error
  - [`3c4b258b1288`](https://github.com/openshift/velero/commit/3c4b258b128886b9dcd0c884727fe384a32b3438) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c2e4da6aa224`](https://github.com/openshift/velero/commit/c2e4da6aa224974ca794364df1b9a42623367976) use ubi9-latest to build
  - [`096f98bab081`](https://github.com/openshift/velero/commit/096f98bab08133711c0124fe90331e2431200751) OADP-4225: add tzdata to Dockerfile.ubi
  - [`260791f26ca0`](https://github.com/openshift/velero/commit/260791f26ca094e87f9ec26ed22b00fa1d541e31) fix: CI (#316)
  - [`ebf9a8040a1a`](https://github.com/openshift/velero/commit/ebf9a8040a1a15a777594e5e504f932452ff9db0) fix: ARM images (#332)
  - [`5182cc15198c`](https://github.com/openshift/velero/commit/5182cc15198c99e75c37e143910b435fb752c3cb) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`59f190120346`](https://github.com/openshift/velero/commit/59f190120346724acc5d06348fd58d492588fbb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`964707ed0348`](https://github.com/openshift/velero/commit/964707ed0348d2f3dedc16fa8e32b9c7c91a6a45) Downstream only: Rework of Makefile and incusion of lint
  - [`a01dc2182518`](https://github.com/openshift/velero/commit/a01dc2182518b72c98954ceb71b4afb99f3c945e) Downstream only - fix lint error in downtream change (#343)
  - [`7b813e2431a6`](https://github.com/openshift/velero/commit/7b813e2431a6eb01f6166032150eab49320e4925) run oadp-operator e2e test from the velero repo (#353)
  - [`9edfd8fabf17`](https://github.com/openshift/velero/commit/9edfd8fabf1729b410248f23a5d80183209673c2) DS Owners
  - [`88838f630b6e`](https://github.com/openshift/velero/commit/88838f630b6e369e7849ca7d44d323acd242389e) updated controller-gen version
  - [`cc24c49b0954`](https://github.com/openshift/velero/commit/cc24c49b0954141c4898479f42c1427497839c4e) Include velero-restore-helper binary in velero image (#374)
  - [`cae775976552`](https://github.com/openshift/velero/commit/cae775976552fa564877604b24a11d1950203096) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`7f5b150a1f51`](https://github.com/openshift/velero/commit/7f5b150a1f51f56aea008d2aed3557dedfe3a45a) UPSTREAM: <drop>: Updating go modules
  - [`d4d86737ff35`](https://github.com/openshift/velero/commit/d4d86737ff35b95ef513ab6aeea1f4cead3c52a2) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`f419aa266a26`](https://github.com/openshift/velero/commit/f419aa266a26218673cc20e490380601cb4a43bb) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`97532ab515fb`](https://github.com/openshift/velero/commit/97532ab515fb85fafafd7bd7d7a1c602c4159699) UPSTREAM: <drop>: Updating go modules
  - [`96beb758623b`](https://github.com/openshift/velero/commit/96beb758623bdec696014706849fba2d19c9f153) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`ec84d50a24f7`](https://github.com/openshift/velero/commit/ec84d50a24f70827ba34520e424786fdc23a6f6b) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4a2bc54ee4d2`](https://github.com/openshift/velero/commit/4a2bc54ee4d230b1b02f0ce977ff71c2f52ea996) add konflux.Dockerfile to oadp-1.6
  - [`df65c59035c7`](https://github.com/openshift/velero/commit/df65c59035c7869d80acfe73f48f10a29a55f506) update velero version to 1.18.0
  - [`d9a9c9045d7b`](https://github.com/openshift/velero/commit/d9a9c9045d7b957d241696ee92fece19737f2b48) UPSTREAM: <drop>: Updating go modules
  - [`06548221a6cb`](https://github.com/openshift/velero/commit/06548221a6cbe45a9cf656300821300e09669369) UPSTREAM: <drop>: Updating go modules
  - [`8ec246fd598f`](https://github.com/openshift/velero/commit/8ec246fd598f2ce65b2a4bfef7fb272448de1f50) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`5908f62089a3`](https://github.com/openshift/velero/commit/5908f62089a3dbbf51094d3bb6f646ce2ee49482) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8373027be9ec`](https://github.com/openshift/velero/commit/8373027be9ec89c448b0eac0e63705d66aeb210a) Merge pull request #503 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`d245d3b0d562`](https://github.com/openshift/velero/commit/d245d3b0d562aaf26235dc756ac23ad2bd0def34) Bump golang.net/x/net to 0.51.0 to fix CVE-2026-27141
  - [`383c796386cf`](https://github.com/openshift/velero/commit/383c796386cf6fb840b1d8a45ec124f1091124de) Merge pull request #9774 from blackpiglet/xj014661/1.18/CVE-2026-27141
  - [`cc3f2d419ef6`](https://github.com/openshift/velero/commit/cc3f2d419ef6821a832fc49adb7e0f87727c463e) merge upstream/v1.18.1-rc.2 into oadp-1.6
  - [`7482783755aa`](https://github.com/openshift/velero/commit/7482783755aa1fe81f853e502dba1b4b20b4edb4) skip subresource in resource discovery (#6688)
  - [`b066270ba517`](https://github.com/openshift/velero/commit/b066270ba517e2888526483bcdd7b0eb50ddfa02) fix issue 6753
  - [`c4252507a061`](https://github.com/openshift/velero/commit/c4252507a061bcf6f25e2c7bc9e586dbe6728b35) Update restore controller logic for restore deletion (#6761)
  - [`c19bf39a9fca`](https://github.com/openshift/velero/commit/c19bf39a9fca75ebb873e03186ad86c72578229a) Fix #6752: add namespace exclude check.
  - [`083d1a134ec4`](https://github.com/openshift/velero/commit/083d1a134ec41c8eeb105f565b09fe208b19edb7) add csi snapshot data movement doc
  - [`cd1acc2fe0d5`](https://github.com/openshift/velero/commit/cd1acc2fe0d5d278449e8d35cd3a3d378b0c214e) Modify changelogs for v1.12
  - [`ff5deb319b8e`](https://github.com/openshift/velero/commit/ff5deb319b8ec1fcce509fdd66bfadb381fb641f) issue 6786:always delete VSC regardless of the deletion policy
  - [`b36b2f1e1cb0`](https://github.com/openshift/velero/commit/b36b2f1e1cb0b3a5536c0cbf0f314f19dc8898d2) issue: move plugin depdending podvolume functions to util pkg
  - [`8f93574de224`](https://github.com/openshift/velero/commit/8f93574de2241f2daafe911caeee76ef50d5dc4e) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`70a2e1a5dcb2`](https://github.com/openshift/velero/commit/70a2e1a5dcb246625a8d5338cda29d67cb5f9603) changelog
  - [`5f4b36f6f606`](https://github.com/openshift/velero/commit/5f4b36f6f6068cb6e03639c05990deabd7c79b2e) Add support for block volumes (#6680) (#6897)
  - [`7ff69a833eab`](https://github.com/openshift/velero/commit/7ff69a833eab00d191de30d88c78913f70bd0c22) Replace the base image with paketobuildpacks image
  - [`62090cc316a7`](https://github.com/openshift/velero/commit/62090cc316a78990053d8e07091b6600a2394666) issue 6734: spread backup pod evenly
  - [`eef0e7492a29`](https://github.com/openshift/velero/commit/eef0e7492a2912a54b9b2ab2c6dbef427d3c9878) Add doc links for new features to release note
  - [`43243df828c4`](https://github.com/openshift/velero/commit/43243df828c47366251c12a2621fbbaef32c19ed) fix issue 6647
  - [`0f29db18db0d`](https://github.com/openshift/velero/commit/0f29db18db0d993427b0118b7c16ec1af433025a) Perf improvements for existing resource restore
  - [`b9cc69e3691c`](https://github.com/openshift/velero/commit/b9cc69e3691cc10c6a0257435b17294df843e555) issue #6807: Retry failed create when using generateName
  - [`055bebaccb79`](https://github.com/openshift/velero/commit/055bebaccb79b808206206f414e6d9a8a9d71bca) Import auth provider plugins
  - [`03a0ec1368e1`](https://github.com/openshift/velero/commit/03a0ec1368e1cf4244bd9f35f34da5a5a703246b) Add v1.12.1 changelog
  - [`766f70de6768`](https://github.com/openshift/velero/commit/766f70de67682399ce38ae5859cf0172fee0c7a3) Make Windows build skip BlockMode code.
  - [`1c9942679ada`](https://github.com/openshift/velero/commit/1c9942679ada784e24feb4c95221478db81ef30c) udmrepo use region specified in BSL when s3URL is empty
  - [`fd3cc2d632c8`](https://github.com/openshift/velero/commit/fd3cc2d632c82806514d53662a4457890e9b9f02) Change v1.12.1 changelog
  - [`be6b1ea4de39`](https://github.com/openshift/velero/commit/be6b1ea4de395858cfb357e47d8de0607d84cb99) Dockerfile.ubi/travis local files
  - [`715477b59724`](https://github.com/openshift/velero/commit/715477b59724b7af855bcd0cf67d754fb1d3eab0) Add BZ + Publish automation to repo (#82)
  - [`f140d4fbf74f`](https://github.com/openshift/velero/commit/f140d4fbf74f5a3ca3c19f71d3856e5797e6decd) remove dependabot config from fork
  - [`9c5e20f8b64d`](https://github.com/openshift/velero/commit/9c5e20f8b64df43698175be53c81e0b13fa4e316) Create Makefile.prow
  - [`6e9bc2218dce`](https://github.com/openshift/velero/commit/6e9bc2218dcec3d9ac8621f632b5b66c621ab1dc) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`de8f84adce37`](https://github.com/openshift/velero/commit/de8f84adce375c18cc3487467187d2e5857bab21) build velero-helper binary for datamover pod
  - [`a63ac5e10409`](https://github.com/openshift/velero/commit/a63ac5e10409bf33161f918c1f7b4f81892346bc) restore: Use warning when Create IsAlreadyExist and Get error
  - [`4d95c4f2969c`](https://github.com/openshift/velero/commit/4d95c4f2969cb7007473b1c5e3f1ce30074bf6f0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c37b37d9dbdb`](https://github.com/openshift/velero/commit/c37b37d9dbdb5f0c7136a516c5f94ce1fe4d9f43) use ubi9-latest to build
  - [`5c6d68e996f0`](https://github.com/openshift/velero/commit/5c6d68e996f0d058189f667d05a9598d42904dd2) OADP-4225: add tzdata to Dockerfile.ubi
  - [`ba10bf57d93d`](https://github.com/openshift/velero/commit/ba10bf57d93d46fbd3c9596ec79042f0a40f5f74) fix: CI (#316)
  - [`17858ee18a87`](https://github.com/openshift/velero/commit/17858ee18a870ca0b330c215cbfd060844060964) fix: ARM images (#332)
  - [`a80a81dd9d39`](https://github.com/openshift/velero/commit/a80a81dd9d3998e4d9319d3ae06b4441e0968e11) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`763f89b43ab0`](https://github.com/openshift/velero/commit/763f89b43ab084a7415ee870afeb4357185a0644) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`de2abbe6601d`](https://github.com/openshift/velero/commit/de2abbe6601dbe4d0c019eb42ddc232c120ba3e5) Downstream only: Rework of Makefile and incusion of lint
  - [`b7dbf9d73d39`](https://github.com/openshift/velero/commit/b7dbf9d73d391ca99b211fc2dcc0b4b36e70c39b) Downstream only - fix lint error in downtream change (#343)
  - [`116cc72f34c3`](https://github.com/openshift/velero/commit/116cc72f34c323c47c33ffa07efef104d9b699ad) run oadp-operator e2e test from the velero repo (#353)
  - [`639df8619613`](https://github.com/openshift/velero/commit/639df86196136b7fdd9106f7e6df7e895ff923b1) DS Owners
  - [`ff614dcb7916`](https://github.com/openshift/velero/commit/ff614dcb79162b0fb8f6938a6a162ebaf850cd98) updated controller-gen version
  - [`ee5bc2f8316f`](https://github.com/openshift/velero/commit/ee5bc2f8316fd97cb137d3a8e5c7a54ecaae2b11) Include velero-restore-helper binary in velero image (#374)
  - [`95fbd1ee979d`](https://github.com/openshift/velero/commit/95fbd1ee979dce01c75f99ffcc185bb7bdb19a89) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`8415dec71f7f`](https://github.com/openshift/velero/commit/8415dec71f7fcd856c4bc23d042bf0c105ff2f8f) UPSTREAM: <drop>: Updating go modules
  - [`877a469fd7de`](https://github.com/openshift/velero/commit/877a469fd7de1f896632aae92c7f62263d9026ad) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`59035748ccea`](https://github.com/openshift/velero/commit/59035748ccea1c1ba437abec86a51da5d11237c1) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`3bb55c014a9c`](https://github.com/openshift/velero/commit/3bb55c014a9cbaa01f14b1cd3ec750b96abe9c8e) UPSTREAM: <drop>: Updating go modules
  - [`d733c6d18d3a`](https://github.com/openshift/velero/commit/d733c6d18d3a620362eac068525b4ac9f998179b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a6ecadab6a91`](https://github.com/openshift/velero/commit/a6ecadab6a913e7b5d5ef01ea50dd9dba5f4216d) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ef887b17f1eb`](https://github.com/openshift/velero/commit/ef887b17f1eb4c867c872a40fbce75efba7137b0) add konflux.Dockerfile to oadp-1.6
  - [`e09032578354`](https://github.com/openshift/velero/commit/e090325783546cb63ec6e8bfb7dac34672a084f6) update velero version to 1.18.0
  - [`b5bf18bb8105`](https://github.com/openshift/velero/commit/b5bf18bb81055a44cb7daacc2bac9252c3cd3f8d) UPSTREAM: <drop>: Updating go modules
  - [`8a00505f9414`](https://github.com/openshift/velero/commit/8a00505f941458247b0f5299dbdf151df70cc2bc) UPSTREAM: <drop>: Updating go modules
  - [`a898ef631dcc`](https://github.com/openshift/velero/commit/a898ef631dcc578b7dccd1130091c427956a550b) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ad3688a0fb21`](https://github.com/openshift/velero/commit/ad3688a0fb2188aee698f7af23fa27b94fb0462a) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8f2bdc6c9cff`](https://github.com/openshift/velero/commit/8f2bdc6c9cff9fda09a213b02e6cedaab4827a24) UPSTREAM: <drop>: Updating go modules
  - [`1507da80091a`](https://github.com/openshift/velero/commit/1507da80091ac56e2c91211eed3b2244661e6a76) Merge pull request #504 from oadp-rebasebot/rebase-bot-oadp-1.6

**oadp-cli**
- :zap: [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/tree/oadp-1.6): `03ad3c0ae86b` → `4a3e1cbcc9f1`
  - [`ccf764463901`](https://github.com/migtools/oadp-non-admin/commit/ccf76446390115f0e43d3a9b0cb8dd77191c5a8f) [oadp-1.6] fix: pass logger to UpdateBackupStorageLocation (#337)
  - [`8f6a50410312`](https://github.com/migtools/oadp-non-admin/commit/8f6a504103120010cb47f9128eed154b724271f0) Merge https://github.com/migtools/oadp-non-admin:oadp-1.6 (ccf7644) into oadp-1.6 (#338)
  - [`756a2b2f9d7f`](https://github.com/migtools/oadp-non-admin/commit/756a2b2f9d7f4933e0e23250b6676fbcd7333886) Fix OADP-7562: handle wildcard in scoped excluded cluster resources
  - [`92f303d75a94`](https://github.com/migtools/oadp-non-admin/commit/92f303d75a9418d85a9680dc7ca704bddbab57f3) Add wildcard test cases and log warning on type assertion failure
  - [`35518f3cc5e4`](https://github.com/migtools/oadp-non-admin/commit/35518f3cc5e47b185129096598e34f3c1ee645c7) Merge pull request #340 from openshift-cherrypick-robot/cherry-pick-333-to-oadp-1.6
  - [`d67dc9c96cf5`](https://github.com/migtools/oadp-non-admin/commit/d67dc9c96cf5f563092aafee3d9c99df80597f0f) UPSTREAM: <drop>: Updating go modules
  - [`4a3e1cbcc9f1`](https://github.com/migtools/oadp-non-admin/commit/4a3e1cbcc9f100c2dd87a5553537a750a1d6ba19) Merge pull request #343 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `a866c9433157` → `97d7869ddc37`
  - [`2121a8503154`](https://github.com/openshift/oadp-operator/commit/2121a8503154f5048936940d4bf356be8115a6ea) OADP-7017: fix DPA error when podConfig has no nodeSelector with loadAffinity
  - [`b3dea484a3d9`](https://github.com/openshift/oadp-operator/commit/b3dea484a3d980357c38eecb9b819f8812e3fa61) Merge pull request #2148 from openshift-cherrypick-robot/cherry-pick-2125-to-oadp-1.6
  - [`079721e15d4c`](https://github.com/openshift/oadp-operator/commit/079721e15d4c03073278e63e0fcd1084637c4a66) Fix kubevert velero image tag (#2163)
  - [`89d292763b4e`](https://github.com/openshift/oadp-operator/commit/89d292763b4e6429cc445a1e27d342d07afadc10) Fix kubevirt-datamover controller using plugin image override
  - [`fd64d2d8fb74`](https://github.com/openshift/oadp-operator/commit/fd64d2d8fb743d401de13ee1c086fefd89fe67cc) Merge pull request #2168 from openshift-cherrypick-robot/cherry-pick-2167-to-oadp-1.6
  - [`64a5e4df1419`](https://github.com/openshift/oadp-operator/commit/64a5e4df14198fdc1e1bb30c6d368d648512c174) Rename to kubevirt-datamover-controller (#2169)
  - [`8aa8c3a9ebaf`](https://github.com/openshift/oadp-operator/commit/8aa8c3a9ebafed6ae598c8639f881b067c380540) OADP-7868: Skip CLI/VMDP download setup when Console CRD is absent
  - [`420acbd7dd8a`](https://github.com/openshift/oadp-operator/commit/420acbd7dd8acbbc3e5117e70850f1590a1d41fd) Move check to main.go
  - [`d0a31217a970`](https://github.com/openshift/oadp-operator/commit/d0a31217a970462f31cfa2f48dc086d107fe53a2) Merge pull request #2173 from openshift-cherrypick-robot/cherry-pick-2170-to-oadp-1.6
  - [`1ee3477371fc`](https://github.com/openshift/oadp-operator/commit/1ee3477371fc7ff708a91a43d5b9ff328cb479a9) Pass DATAMOVER_IMAGE env var to kubevirt-datamover-controller deployment
  - [`2670ae30afef`](https://github.com/openshift/oadp-operator/commit/2670ae30afefb17d5a050b5e667cbca36f767f76) Merge pull request #2177 from openshift-cherrypick-robot/cherry-pick-2172-to-oadp-1.6
  - [`52ee7ab5c70b`](https://github.com/openshift/oadp-operator/commit/52ee7ab5c70b4ffbe768cc8cd6c2186fd61b7856) OADP-7869: Fix stale resourceAnnotations/resourceLabels not removed after DPA patch
  - [`6428bd7263ff`](https://github.com/openshift/oadp-operator/commit/6428bd7263ff35d7e73d74a5dad8c7be38a5d227) Merge pull request #2180 from openshift-cherrypick-robot/cherry-pick-2176-to-oadp-1.6
  - [`03bc55dd5bb8`](https://github.com/openshift/oadp-operator/commit/03bc55dd5bb845e9b88ccb1443ac66b2faa2e501) Require region in BSL validation when s3Url is set
  - [`aaafb7be3884`](https://github.com/openshift/oadp-operator/commit/aaafb7be38847767ad544b01f57e93697a3d77a3) Update error message for missing region in AWS BackupStorageLocation configuration
  - [`ce1397a60c74`](https://github.com/openshift/oadp-operator/commit/ce1397a60c74f592406409ae236a94e7d6163872) Use context-specific error messages for missing BSL region
  - [`7e983a326691`](https://github.com/openshift/oadp-operator/commit/7e983a32669112a28fb1b4e720a61fed91b0e08c) Add logging support to UpdateBackupStorageLocation function
  - [`71e018031c89`](https://github.com/openshift/oadp-operator/commit/71e018031c8912f34b34eed592a0c4a0e38a6987) Fix nil config skipping AWS region auto-detection and checksumAlgorithm
  - [`e39eb6356e59`](https://github.com/openshift/oadp-operator/commit/e39eb6356e5945c1d0198a3808a3713a48a484da) Fix test expecting nil config after nil-config initialization
  - [`b739e831c4f9`](https://github.com/openshift/oadp-operator/commit/b739e831c4f9509342105b591ac27b426a6db46a) Fix infinite reconciliation loop in BSL region auto-detection
  - [`226a5c9f5c0a`](https://github.com/openshift/oadp-operator/commit/226a5c9f5c0a69c2f61377bf2014cf05657a03c5) OADP-7882: add dpa config to disable early csi polling interval (#2181)
  - [`3fa373056bd6`](https://github.com/openshift/oadp-operator/commit/3fa373056bd649c512bff1ab9514577667a91f6f) Merge pull request #2182 from openshift-cherrypick-robot/cherry-pick-2109-to-oadp-1.6
  - [`3e5093aaa29d`](https://github.com/openshift/oadp-operator/commit/3e5093aaa29dead543ad50cf19a47c2f1e12e886) UPSTREAM: <drop>: Updating go modules
  - [`37db61e60c88`](https://github.com/openshift/oadp-operator/commit/37db61e60c88988d2794950b1801b4955145d0f4) Merge pull request #2188 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`8a3bca5943c2`](https://github.com/openshift/oadp-operator/commit/8a3bca5943c2a2954a6e39753da34ef37ea4572e) feat: add KubevirtDatamoverConfig to DPA for max incremental backups
  - [`aea619599717`](https://github.com/openshift/oadp-operator/commit/aea619599717182f68ca598f0e0f109365537c0e) fix: strengthen update-path test for --max-incremental-backups arg
  - [`10f46b534983`](https://github.com/openshift/oadp-operator/commit/10f46b534983812ef875979e9199e8bd2dde49aa) fix: align struct field formatting to pass gci lint
  - [`ed8395e40724`](https://github.com/openshift/oadp-operator/commit/ed8395e40724bb90073c86bd0dfe65c4c01a6856) Merge pull request #2189 from openshift-cherrypick-robot/cherry-pick-2179-to-oadp-1.6
  - [`c532b538ee45`](https://github.com/openshift/oadp-operator/commit/c532b538ee455a282316117ff15f38d0f2130dd5) feat: add podLabels and podAnnotations support for maintenance and data mover pods
  - [`19115f458638`](https://github.com/openshift/oadp-operator/commit/19115f458638a9466dadafb4469d851b9207ae05) fix: add /tmp emptyDir volume to KDM controller deployment
  - [`793a88f26e18`](https://github.com/openshift/oadp-operator/commit/793a88f26e1869b04ccfabda3c854949f253470f) test: verify /tmp emptyDir volume on KDM controller deployment
  - [`f25224edcea7`](https://github.com/openshift/oadp-operator/commit/f25224edcea7f564adb87ee3bac1152f1d43029b) Merge pull request #2197 from openshift-cherrypick-robot/cherry-pick-2191-to-oadp-1.6
  - [`c3b16b5ef027`](https://github.com/openshift/oadp-operator/commit/c3b16b5ef027ed582e8a92b2f40544824b35f345) Merge pull request #2192 from openshift-cherrypick-robot/cherry-pick-2190-to-oadp-1.6
  - [`9a8cfdd233d9`](https://github.com/openshift/oadp-operator/commit/9a8cfdd233d96e24e4d549c637aab4e86c77d104) UPSTREAM: <drop>: Updating go modules (#2199)
  - [`dd4d3e2ac024`](https://github.com/openshift/oadp-operator/commit/dd4d3e2ac024dab79ac924815e7254a0ad6c9c66) UPSTREAM: <drop>: Updating go modules
  - [`97d7869ddc37`](https://github.com/openshift/oadp-operator/commit/97d7869ddc37656a5be223eb187e7800081ea114) Merge pull request #2202 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `ea34d4d90057` → `1507da80091a`
  - [`77945d91762b`](https://github.com/openshift/velero/commit/77945d91762b48cb2786330f97478488bdc7ca38) [release-1.18] Add CI check for invalid characters in file paths (#9691)
  - [`4c91959f235b`](https://github.com/openshift/velero/commit/4c91959f235b3fc156e571feab03304669d37862) Backport PR #9693 and #9700 to Release-1.18 (#9731)
  - [`8f81ac101c97`](https://github.com/openshift/velero/commit/8f81ac101c974ebbc4f1a982a2164028212ded23) Fix wildcard expansion when includes is empty and excludes has wildcards (#9684)
  - [`640a33c8d482`](https://github.com/openshift/velero/commit/640a33c8d4821fa09496a06f325400818705db32) Merge pull request #9743 from Joeavaikath/cherrypick-9684
  - [`780f5518a511`](https://github.com/openshift/velero/commit/780f5518a511bfcdb92be3491f5098703ad67f99) Fix CVEs for v1.18.1
  - [`4a1f63331db9`](https://github.com/openshift/velero/commit/4a1f63331db92a80daed7476d80a84d7c2dbfb1d) Merge pull request #9748 from blackpiglet/1.18/1.18.1_cves
  - [`80cd737447de`](https://github.com/openshift/velero/commit/80cd737447de121070d094ccdbe8d8c008df051f) changelog for 1.18.1
  - [`c3b4ef518cc4`](https://github.com/openshift/velero/commit/c3b4ef518cc49438ffd12a93c1dac61b75e8e813) Merge pull request #9752 from Lyndon-Li/release-1.18
  - [`5c8d117ac156`](https://github.com/openshift/velero/commit/5c8d117ac156319bb21695047f2e80e420e54096) add concurrency limit to go-releaser
  - [`a43cd11060e5`](https://github.com/openshift/velero/commit/a43cd11060e5c06a1a4fd626d3dbee1adb19e4c0) Merge pull request #9756 from Lyndon-Li/release-1.18
  - [`ff706b0e9450`](https://github.com/openshift/velero/commit/ff706b0e94501ee06e7a7eaf272c58b72524017c) fix go-releaser upload error
  - [`32880613b9d3`](https://github.com/openshift/velero/commit/32880613b9d37912b03489a7dd845a7c99cfa794) Merge pull request #9758 from Lyndon-Li/release-1.18
  - [`a906ab3066f3`](https://github.com/openshift/velero/commit/a906ab3066f346c95f91053c2a39304d3d892026) Set permissions to the actions
  - [`552848c28635`](https://github.com/openshift/velero/commit/552848c28635090ae5fb2182fde08262b1a2f56f) Fix error in auto-request-review action
  - [`1005067c7b56`](https://github.com/openshift/velero/commit/1005067c7b5623ae2729c45fa71fa34559146eb1) Merge pull request #9755 from reasonerjt/cp-gitaction-fix-1.18
  - [`614674babafb`](https://github.com/openshift/velero/commit/614674babafb99173cd90bb6904eb960c9c2d4dc) fix docker hub push error
  - [`7832e3a2f026`](https://github.com/openshift/velero/commit/7832e3a2f026a30143c0d0a86c0571c3ed453592) Merge branch 'release-1.18' into release-1.18
  - [`7590359d7b48`](https://github.com/openshift/velero/commit/7590359d7b4856ef177d869f8909029a9a307de1) Merge pull request #9764 from Lyndon-Li/release-1.18
  - [`1c121619dbff`](https://github.com/openshift/velero/commit/1c121619dbfff1cfec01fd40b954e6ce95d1b90b) Bump Golang version for the Windows Dockerfile.
  - [`bd42e3633a72`](https://github.com/openshift/velero/commit/bd42e3633a723043d99e5e96b819149c62cbb44c) Merge pull request #9766 from blackpiglet/xj014661/1.18/update_windows_dockerfile
  - [`a7597dbf864f`](https://github.com/openshift/velero/commit/a7597dbf864fbcccce83d22a6af07d624a59147b) merge upstream/v1.18.1-rc.1 into oadp-1.6
  - [`85f6fe5765da`](https://github.com/openshift/velero/commit/85f6fe5765dab8a325d2fccc9308d876c7c07da9) skip subresource in resource discovery (#6688)
  - [`00d60e6c998f`](https://github.com/openshift/velero/commit/00d60e6c998f05f66bec5063531fe559f688cd82) fix issue 6753
  - [`4fc11d8002cf`](https://github.com/openshift/velero/commit/4fc11d8002cfa3599756ac7ee57324bca98a872c) Update restore controller logic for restore deletion (#6761)
  - [`ddc5b72b36a8`](https://github.com/openshift/velero/commit/ddc5b72b36a8f502f7a1498ac8d9cca6cab4d5b4) Fix #6752: add namespace exclude check.
  - [`8a744aa55012`](https://github.com/openshift/velero/commit/8a744aa550128f82ff5d0b2fc9db7f982ebf3a51) add csi snapshot data movement doc
  - [`5ae8851b0fd7`](https://github.com/openshift/velero/commit/5ae8851b0fd7c3adbfc520e0cf63bbaecbb495c4) Modify changelogs for v1.12
  - [`4b3a077d6f28`](https://github.com/openshift/velero/commit/4b3a077d6f28bbb35f0b0acdcf2251c731c6e82b) issue 6786:always delete VSC regardless of the deletion policy
  - [`f2f5cff7331e`](https://github.com/openshift/velero/commit/f2f5cff7331e1213b1668a0acc7c5173bfe41c7a) issue: move plugin depdending podvolume functions to util pkg
  - [`689a4429b33a`](https://github.com/openshift/velero/commit/689a4429b33ad99d4117bd8112be3b80194a4fd0) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`cd4178ed5bc4`](https://github.com/openshift/velero/commit/cd4178ed5bc47c16433653e6891338b1c21de847) changelog
  - [`5fa6c9756386`](https://github.com/openshift/velero/commit/5fa6c9756386239e4b9e5dfed99ba3d8c5ccd821) Add support for block volumes (#6680) (#6897)
  - [`05b45176be2e`](https://github.com/openshift/velero/commit/05b45176be2ef240f1759f25318f777fe415b6d1) Replace the base image with paketobuildpacks image
  - [`a2bf44b8ac55`](https://github.com/openshift/velero/commit/a2bf44b8ac55d63d08c03e957565172878e47e5e) issue 6734: spread backup pod evenly
  - [`7763408ab1fa`](https://github.com/openshift/velero/commit/7763408ab1fa3e53ea60d911393f7a55e411b042) Add doc links for new features to release note
  - [`e59db61a7786`](https://github.com/openshift/velero/commit/e59db61a7786a5ff713a8b650c471abbe1aa5835) fix issue 6647
  - [`811824c474ae`](https://github.com/openshift/velero/commit/811824c474ae9267798bf075bf211414f4f021a6) Perf improvements for existing resource restore
  - [`605ae2db4fb1`](https://github.com/openshift/velero/commit/605ae2db4fb12b499644f52de54f1268c402f2be) issue #6807: Retry failed create when using generateName
  - [`718e734cfa97`](https://github.com/openshift/velero/commit/718e734cfa975833b409c10826128fdb8d8e629e) Import auth provider plugins
  - [`47d0598259b5`](https://github.com/openshift/velero/commit/47d0598259b598c1cc5c11da79438fa023a16d71) Add v1.12.1 changelog
  - [`c40ce3738e16`](https://github.com/openshift/velero/commit/c40ce3738e16acad3882ffddca816ff909968edc) Make Windows build skip BlockMode code.
  - [`709f1ba4f827`](https://github.com/openshift/velero/commit/709f1ba4f82758ba38b618c81daaf660b131c43f) udmrepo use region specified in BSL when s3URL is empty
  - [`b2b1d00a92fd`](https://github.com/openshift/velero/commit/b2b1d00a92fd67ac4136328bc665594d977d8890) Change v1.12.1 changelog
  - [`255c328dedd1`](https://github.com/openshift/velero/commit/255c328dedd125d964015954d31487018f000f80) Dockerfile.ubi/travis local files
  - [`421295b1fd1f`](https://github.com/openshift/velero/commit/421295b1fd1f75396ae09bfa879dd3e5a4508024) Add BZ + Publish automation to repo (#82)
  - [`eec43c08b8c9`](https://github.com/openshift/velero/commit/eec43c08b8c9ec1ea3b333d1f24dec5273813feb) remove dependabot config from fork
  - [`14d71719eef6`](https://github.com/openshift/velero/commit/14d71719eef6696aa7f26ea67689e4494af2cc94) Create Makefile.prow
  - [`45c5c95cc88b`](https://github.com/openshift/velero/commit/45c5c95cc88bbbddeaf7a52e96b2643b0c576f9d) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`8bb5f0d337e5`](https://github.com/openshift/velero/commit/8bb5f0d337e592a653d91b7deb1d5f114ae10769) build velero-helper binary for datamover pod
  - [`a1423e98d4a8`](https://github.com/openshift/velero/commit/a1423e98d4a83d12307a90ee4e08d80933c059e5) restore: Use warning when Create IsAlreadyExist and Get error
  - [`3c4b258b1288`](https://github.com/openshift/velero/commit/3c4b258b128886b9dcd0c884727fe384a32b3438) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c2e4da6aa224`](https://github.com/openshift/velero/commit/c2e4da6aa224974ca794364df1b9a42623367976) use ubi9-latest to build
  - [`096f98bab081`](https://github.com/openshift/velero/commit/096f98bab08133711c0124fe90331e2431200751) OADP-4225: add tzdata to Dockerfile.ubi
  - [`260791f26ca0`](https://github.com/openshift/velero/commit/260791f26ca094e87f9ec26ed22b00fa1d541e31) fix: CI (#316)
  - [`ebf9a8040a1a`](https://github.com/openshift/velero/commit/ebf9a8040a1a15a777594e5e504f932452ff9db0) fix: ARM images (#332)
  - [`5182cc15198c`](https://github.com/openshift/velero/commit/5182cc15198c99e75c37e143910b435fb752c3cb) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`59f190120346`](https://github.com/openshift/velero/commit/59f190120346724acc5d06348fd58d492588fbb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`964707ed0348`](https://github.com/openshift/velero/commit/964707ed0348d2f3dedc16fa8e32b9c7c91a6a45) Downstream only: Rework of Makefile and incusion of lint
  - [`a01dc2182518`](https://github.com/openshift/velero/commit/a01dc2182518b72c98954ceb71b4afb99f3c945e) Downstream only - fix lint error in downtream change (#343)
  - [`7b813e2431a6`](https://github.com/openshift/velero/commit/7b813e2431a6eb01f6166032150eab49320e4925) run oadp-operator e2e test from the velero repo (#353)
  - [`9edfd8fabf17`](https://github.com/openshift/velero/commit/9edfd8fabf1729b410248f23a5d80183209673c2) DS Owners
  - [`88838f630b6e`](https://github.com/openshift/velero/commit/88838f630b6e369e7849ca7d44d323acd242389e) updated controller-gen version
  - [`cc24c49b0954`](https://github.com/openshift/velero/commit/cc24c49b0954141c4898479f42c1427497839c4e) Include velero-restore-helper binary in velero image (#374)
  - [`cae775976552`](https://github.com/openshift/velero/commit/cae775976552fa564877604b24a11d1950203096) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`7f5b150a1f51`](https://github.com/openshift/velero/commit/7f5b150a1f51f56aea008d2aed3557dedfe3a45a) UPSTREAM: <drop>: Updating go modules
  - [`d4d86737ff35`](https://github.com/openshift/velero/commit/d4d86737ff35b95ef513ab6aeea1f4cead3c52a2) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`f419aa266a26`](https://github.com/openshift/velero/commit/f419aa266a26218673cc20e490380601cb4a43bb) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`97532ab515fb`](https://github.com/openshift/velero/commit/97532ab515fb85fafafd7bd7d7a1c602c4159699) UPSTREAM: <drop>: Updating go modules
  - [`96beb758623b`](https://github.com/openshift/velero/commit/96beb758623bdec696014706849fba2d19c9f153) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`ec84d50a24f7`](https://github.com/openshift/velero/commit/ec84d50a24f70827ba34520e424786fdc23a6f6b) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4a2bc54ee4d2`](https://github.com/openshift/velero/commit/4a2bc54ee4d230b1b02f0ce977ff71c2f52ea996) add konflux.Dockerfile to oadp-1.6
  - [`df65c59035c7`](https://github.com/openshift/velero/commit/df65c59035c7869d80acfe73f48f10a29a55f506) update velero version to 1.18.0
  - [`d9a9c9045d7b`](https://github.com/openshift/velero/commit/d9a9c9045d7b957d241696ee92fece19737f2b48) UPSTREAM: <drop>: Updating go modules
  - [`06548221a6cb`](https://github.com/openshift/velero/commit/06548221a6cbe45a9cf656300821300e09669369) UPSTREAM: <drop>: Updating go modules
  - [`8ec246fd598f`](https://github.com/openshift/velero/commit/8ec246fd598f2ce65b2a4bfef7fb272448de1f50) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`5908f62089a3`](https://github.com/openshift/velero/commit/5908f62089a3dbbf51094d3bb6f646ce2ee49482) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8373027be9ec`](https://github.com/openshift/velero/commit/8373027be9ec89c448b0eac0e63705d66aeb210a) Merge pull request #503 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`d245d3b0d562`](https://github.com/openshift/velero/commit/d245d3b0d562aaf26235dc756ac23ad2bd0def34) Bump golang.net/x/net to 0.51.0 to fix CVE-2026-27141
  - [`383c796386cf`](https://github.com/openshift/velero/commit/383c796386cf6fb840b1d8a45ec124f1091124de) Merge pull request #9774 from blackpiglet/xj014661/1.18/CVE-2026-27141
  - [`cc3f2d419ef6`](https://github.com/openshift/velero/commit/cc3f2d419ef6821a832fc49adb7e0f87727c463e) merge upstream/v1.18.1-rc.2 into oadp-1.6
  - [`7482783755aa`](https://github.com/openshift/velero/commit/7482783755aa1fe81f853e502dba1b4b20b4edb4) skip subresource in resource discovery (#6688)
  - [`b066270ba517`](https://github.com/openshift/velero/commit/b066270ba517e2888526483bcdd7b0eb50ddfa02) fix issue 6753
  - [`c4252507a061`](https://github.com/openshift/velero/commit/c4252507a061bcf6f25e2c7bc9e586dbe6728b35) Update restore controller logic for restore deletion (#6761)
  - [`c19bf39a9fca`](https://github.com/openshift/velero/commit/c19bf39a9fca75ebb873e03186ad86c72578229a) Fix #6752: add namespace exclude check.
  - [`083d1a134ec4`](https://github.com/openshift/velero/commit/083d1a134ec41c8eeb105f565b09fe208b19edb7) add csi snapshot data movement doc
  - [`cd1acc2fe0d5`](https://github.com/openshift/velero/commit/cd1acc2fe0d5d278449e8d35cd3a3d378b0c214e) Modify changelogs for v1.12
  - [`ff5deb319b8e`](https://github.com/openshift/velero/commit/ff5deb319b8ec1fcce509fdd66bfadb381fb641f) issue 6786:always delete VSC regardless of the deletion policy
  - [`b36b2f1e1cb0`](https://github.com/openshift/velero/commit/b36b2f1e1cb0b3a5536c0cbf0f314f19dc8898d2) issue: move plugin depdending podvolume functions to util pkg
  - [`8f93574de224`](https://github.com/openshift/velero/commit/8f93574de2241f2daafe911caeee76ef50d5dc4e) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`70a2e1a5dcb2`](https://github.com/openshift/velero/commit/70a2e1a5dcb246625a8d5338cda29d67cb5f9603) changelog
  - [`5f4b36f6f606`](https://github.com/openshift/velero/commit/5f4b36f6f6068cb6e03639c05990deabd7c79b2e) Add support for block volumes (#6680) (#6897)
  - [`7ff69a833eab`](https://github.com/openshift/velero/commit/7ff69a833eab00d191de30d88c78913f70bd0c22) Replace the base image with paketobuildpacks image
  - [`62090cc316a7`](https://github.com/openshift/velero/commit/62090cc316a78990053d8e07091b6600a2394666) issue 6734: spread backup pod evenly
  - [`eef0e7492a29`](https://github.com/openshift/velero/commit/eef0e7492a2912a54b9b2ab2c6dbef427d3c9878) Add doc links for new features to release note
  - [`43243df828c4`](https://github.com/openshift/velero/commit/43243df828c47366251c12a2621fbbaef32c19ed) fix issue 6647
  - [`0f29db18db0d`](https://github.com/openshift/velero/commit/0f29db18db0d993427b0118b7c16ec1af433025a) Perf improvements for existing resource restore
  - [`b9cc69e3691c`](https://github.com/openshift/velero/commit/b9cc69e3691cc10c6a0257435b17294df843e555) issue #6807: Retry failed create when using generateName
  - [`055bebaccb79`](https://github.com/openshift/velero/commit/055bebaccb79b808206206f414e6d9a8a9d71bca) Import auth provider plugins
  - [`03a0ec1368e1`](https://github.com/openshift/velero/commit/03a0ec1368e1cf4244bd9f35f34da5a5a703246b) Add v1.12.1 changelog
  - [`766f70de6768`](https://github.com/openshift/velero/commit/766f70de67682399ce38ae5859cf0172fee0c7a3) Make Windows build skip BlockMode code.
  - [`1c9942679ada`](https://github.com/openshift/velero/commit/1c9942679ada784e24feb4c95221478db81ef30c) udmrepo use region specified in BSL when s3URL is empty
  - [`fd3cc2d632c8`](https://github.com/openshift/velero/commit/fd3cc2d632c82806514d53662a4457890e9b9f02) Change v1.12.1 changelog
  - [`be6b1ea4de39`](https://github.com/openshift/velero/commit/be6b1ea4de395858cfb357e47d8de0607d84cb99) Dockerfile.ubi/travis local files
  - [`715477b59724`](https://github.com/openshift/velero/commit/715477b59724b7af855bcd0cf67d754fb1d3eab0) Add BZ + Publish automation to repo (#82)
  - [`f140d4fbf74f`](https://github.com/openshift/velero/commit/f140d4fbf74f5a3ca3c19f71d3856e5797e6decd) remove dependabot config from fork
  - [`9c5e20f8b64d`](https://github.com/openshift/velero/commit/9c5e20f8b64df43698175be53c81e0b13fa4e316) Create Makefile.prow
  - [`6e9bc2218dce`](https://github.com/openshift/velero/commit/6e9bc2218dcec3d9ac8621f632b5b66c621ab1dc) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`de8f84adce37`](https://github.com/openshift/velero/commit/de8f84adce375c18cc3487467187d2e5857bab21) build velero-helper binary for datamover pod
  - [`a63ac5e10409`](https://github.com/openshift/velero/commit/a63ac5e10409bf33161f918c1f7b4f81892346bc) restore: Use warning when Create IsAlreadyExist and Get error
  - [`4d95c4f2969c`](https://github.com/openshift/velero/commit/4d95c4f2969cb7007473b1c5e3f1ce30074bf6f0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c37b37d9dbdb`](https://github.com/openshift/velero/commit/c37b37d9dbdb5f0c7136a516c5f94ce1fe4d9f43) use ubi9-latest to build
  - [`5c6d68e996f0`](https://github.com/openshift/velero/commit/5c6d68e996f0d058189f667d05a9598d42904dd2) OADP-4225: add tzdata to Dockerfile.ubi
  - [`ba10bf57d93d`](https://github.com/openshift/velero/commit/ba10bf57d93d46fbd3c9596ec79042f0a40f5f74) fix: CI (#316)
  - [`17858ee18a87`](https://github.com/openshift/velero/commit/17858ee18a870ca0b330c215cbfd060844060964) fix: ARM images (#332)
  - [`a80a81dd9d39`](https://github.com/openshift/velero/commit/a80a81dd9d3998e4d9319d3ae06b4441e0968e11) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`763f89b43ab0`](https://github.com/openshift/velero/commit/763f89b43ab084a7415ee870afeb4357185a0644) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`de2abbe6601d`](https://github.com/openshift/velero/commit/de2abbe6601dbe4d0c019eb42ddc232c120ba3e5) Downstream only: Rework of Makefile and incusion of lint
  - [`b7dbf9d73d39`](https://github.com/openshift/velero/commit/b7dbf9d73d391ca99b211fc2dcc0b4b36e70c39b) Downstream only - fix lint error in downtream change (#343)
  - [`116cc72f34c3`](https://github.com/openshift/velero/commit/116cc72f34c323c47c33ffa07efef104d9b699ad) run oadp-operator e2e test from the velero repo (#353)
  - [`639df8619613`](https://github.com/openshift/velero/commit/639df86196136b7fdd9106f7e6df7e895ff923b1) DS Owners
  - [`ff614dcb7916`](https://github.com/openshift/velero/commit/ff614dcb79162b0fb8f6938a6a162ebaf850cd98) updated controller-gen version
  - [`ee5bc2f8316f`](https://github.com/openshift/velero/commit/ee5bc2f8316fd97cb137d3a8e5c7a54ecaae2b11) Include velero-restore-helper binary in velero image (#374)
  - [`95fbd1ee979d`](https://github.com/openshift/velero/commit/95fbd1ee979dce01c75f99ffcc185bb7bdb19a89) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`8415dec71f7f`](https://github.com/openshift/velero/commit/8415dec71f7fcd856c4bc23d042bf0c105ff2f8f) UPSTREAM: <drop>: Updating go modules
  - [`877a469fd7de`](https://github.com/openshift/velero/commit/877a469fd7de1f896632aae92c7f62263d9026ad) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`59035748ccea`](https://github.com/openshift/velero/commit/59035748ccea1c1ba437abec86a51da5d11237c1) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`3bb55c014a9c`](https://github.com/openshift/velero/commit/3bb55c014a9cbaa01f14b1cd3ec750b96abe9c8e) UPSTREAM: <drop>: Updating go modules
  - [`d733c6d18d3a`](https://github.com/openshift/velero/commit/d733c6d18d3a620362eac068525b4ac9f998179b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a6ecadab6a91`](https://github.com/openshift/velero/commit/a6ecadab6a913e7b5d5ef01ea50dd9dba5f4216d) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ef887b17f1eb`](https://github.com/openshift/velero/commit/ef887b17f1eb4c867c872a40fbce75efba7137b0) add konflux.Dockerfile to oadp-1.6
  - [`e09032578354`](https://github.com/openshift/velero/commit/e090325783546cb63ec6e8bfb7dac34672a084f6) update velero version to 1.18.0
  - [`b5bf18bb8105`](https://github.com/openshift/velero/commit/b5bf18bb81055a44cb7daacc2bac9252c3cd3f8d) UPSTREAM: <drop>: Updating go modules
  - [`8a00505f9414`](https://github.com/openshift/velero/commit/8a00505f941458247b0f5299dbdf151df70cc2bc) UPSTREAM: <drop>: Updating go modules
  - [`a898ef631dcc`](https://github.com/openshift/velero/commit/a898ef631dcc578b7dccd1130091c427956a550b) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ad3688a0fb21`](https://github.com/openshift/velero/commit/ad3688a0fb2188aee698f7af23fa27b94fb0462a) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8f2bdc6c9cff`](https://github.com/openshift/velero/commit/8f2bdc6c9cff9fda09a213b02e6cedaab4827a24) UPSTREAM: <drop>: Updating go modules
  - [`1507da80091a`](https://github.com/openshift/velero/commit/1507da80091ac56e2c91211eed3b2244661e6a76) Merge pull request #504 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `5c8593af160b` → `45763479a2d7`
  - [`648b69b64bb1`](https://github.com/migtools/kopia/commit/648b69b64bb1dcc6c470a9f42cbe529cc0838d5e) UPSTREAM: <drop>: Updating go modules
  - [`45763479a2d7`](https://github.com/migtools/kopia/commit/45763479a2d7a7aa8b9fdaabddfb51be86735f79) Merge pull request #20 from oadp-rebasebot/rebase-bot-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `078320a198ab` → `95582f054e18`
  - [`8a0e4f99b439`](https://github.com/migtools/kubevirt-datamover-controller/commit/8a0e4f99b439dd2d97d93fd35b02e1fb73cd1100) feat: add --max-incremental-backups flag to cap incremental chain length
  - [`237eab19de72`](https://github.com/migtools/kubevirt-datamover-controller/commit/237eab19de72ee8ebceb724c2fc84880088f209e) fix: reject negative --max-incremental-backups values
  - [`e770f0379509`](https://github.com/migtools/kubevirt-datamover-controller/commit/e770f0379509e7f62f3f8facf6abdf2cc8c35562) Merge pull request #65 from openshift-cherrypick-robot/cherry-pick-59-to-oadp-1.6
  - [`70ad6c6a37ae`](https://github.com/migtools/kubevirt-datamover-controller/commit/70ad6c6a37ae1ce9b179589a33833f57167845d3) fix: replace custom AWS credential parser with SDK's built-in parser
  - [`f55addfcfd7d`](https://github.com/migtools/kubevirt-datamover-controller/commit/f55addfcfd7deceb71bf4ca244a9e1394e0246c8) test: add InitObjectStore end-to-end tests for CredentialsData path
  - [`53ea0a50679d`](https://github.com/migtools/kubevirt-datamover-controller/commit/53ea0a50679d76c7045784726f19bf7c3f5f8465) Merge pull request #68 from openshift-cherrypick-robot/cherry-pick-66-to-oadp-1.6
  - [`5e52f2d425a6`](https://github.com/migtools/kubevirt-datamover-controller/commit/5e52f2d425a6c0f16f8b4327ab38c9292034d589) UPSTREAM: <drop>: Updating go modules
  - [`383f31c813ec`](https://github.com/migtools/kubevirt-datamover-controller/commit/383f31c813ec8671124733a5e3967e8c0f968870) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`95582f054e18`](https://github.com/migtools/kubevirt-datamover-controller/commit/95582f054e1834713f2f253ed42340e58f42d7a9) Merge pull request #67 from oadp-rebasebot/rebase-bot-oadp-1.6
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `ea34d4d90057` → `1507da80091a`
  - [`77945d91762b`](https://github.com/openshift/velero/commit/77945d91762b48cb2786330f97478488bdc7ca38) [release-1.18] Add CI check for invalid characters in file paths (#9691)
  - [`4c91959f235b`](https://github.com/openshift/velero/commit/4c91959f235b3fc156e571feab03304669d37862) Backport PR #9693 and #9700 to Release-1.18 (#9731)
  - [`8f81ac101c97`](https://github.com/openshift/velero/commit/8f81ac101c974ebbc4f1a982a2164028212ded23) Fix wildcard expansion when includes is empty and excludes has wildcards (#9684)
  - [`640a33c8d482`](https://github.com/openshift/velero/commit/640a33c8d4821fa09496a06f325400818705db32) Merge pull request #9743 from Joeavaikath/cherrypick-9684
  - [`780f5518a511`](https://github.com/openshift/velero/commit/780f5518a511bfcdb92be3491f5098703ad67f99) Fix CVEs for v1.18.1
  - [`4a1f63331db9`](https://github.com/openshift/velero/commit/4a1f63331db92a80daed7476d80a84d7c2dbfb1d) Merge pull request #9748 from blackpiglet/1.18/1.18.1_cves
  - [`80cd737447de`](https://github.com/openshift/velero/commit/80cd737447de121070d094ccdbe8d8c008df051f) changelog for 1.18.1
  - [`c3b4ef518cc4`](https://github.com/openshift/velero/commit/c3b4ef518cc49438ffd12a93c1dac61b75e8e813) Merge pull request #9752 from Lyndon-Li/release-1.18
  - [`5c8d117ac156`](https://github.com/openshift/velero/commit/5c8d117ac156319bb21695047f2e80e420e54096) add concurrency limit to go-releaser
  - [`a43cd11060e5`](https://github.com/openshift/velero/commit/a43cd11060e5c06a1a4fd626d3dbee1adb19e4c0) Merge pull request #9756 from Lyndon-Li/release-1.18
  - [`ff706b0e9450`](https://github.com/openshift/velero/commit/ff706b0e94501ee06e7a7eaf272c58b72524017c) fix go-releaser upload error
  - [`32880613b9d3`](https://github.com/openshift/velero/commit/32880613b9d37912b03489a7dd845a7c99cfa794) Merge pull request #9758 from Lyndon-Li/release-1.18
  - [`a906ab3066f3`](https://github.com/openshift/velero/commit/a906ab3066f346c95f91053c2a39304d3d892026) Set permissions to the actions
  - [`552848c28635`](https://github.com/openshift/velero/commit/552848c28635090ae5fb2182fde08262b1a2f56f) Fix error in auto-request-review action
  - [`1005067c7b56`](https://github.com/openshift/velero/commit/1005067c7b5623ae2729c45fa71fa34559146eb1) Merge pull request #9755 from reasonerjt/cp-gitaction-fix-1.18
  - [`614674babafb`](https://github.com/openshift/velero/commit/614674babafb99173cd90bb6904eb960c9c2d4dc) fix docker hub push error
  - [`7832e3a2f026`](https://github.com/openshift/velero/commit/7832e3a2f026a30143c0d0a86c0571c3ed453592) Merge branch 'release-1.18' into release-1.18
  - [`7590359d7b48`](https://github.com/openshift/velero/commit/7590359d7b4856ef177d869f8909029a9a307de1) Merge pull request #9764 from Lyndon-Li/release-1.18
  - [`1c121619dbff`](https://github.com/openshift/velero/commit/1c121619dbfff1cfec01fd40b954e6ce95d1b90b) Bump Golang version for the Windows Dockerfile.
  - [`bd42e3633a72`](https://github.com/openshift/velero/commit/bd42e3633a723043d99e5e96b819149c62cbb44c) Merge pull request #9766 from blackpiglet/xj014661/1.18/update_windows_dockerfile
  - [`a7597dbf864f`](https://github.com/openshift/velero/commit/a7597dbf864fbcccce83d22a6af07d624a59147b) merge upstream/v1.18.1-rc.1 into oadp-1.6
  - [`85f6fe5765da`](https://github.com/openshift/velero/commit/85f6fe5765dab8a325d2fccc9308d876c7c07da9) skip subresource in resource discovery (#6688)
  - [`00d60e6c998f`](https://github.com/openshift/velero/commit/00d60e6c998f05f66bec5063531fe559f688cd82) fix issue 6753
  - [`4fc11d8002cf`](https://github.com/openshift/velero/commit/4fc11d8002cfa3599756ac7ee57324bca98a872c) Update restore controller logic for restore deletion (#6761)
  - [`ddc5b72b36a8`](https://github.com/openshift/velero/commit/ddc5b72b36a8f502f7a1498ac8d9cca6cab4d5b4) Fix #6752: add namespace exclude check.
  - [`8a744aa55012`](https://github.com/openshift/velero/commit/8a744aa550128f82ff5d0b2fc9db7f982ebf3a51) add csi snapshot data movement doc
  - [`5ae8851b0fd7`](https://github.com/openshift/velero/commit/5ae8851b0fd7c3adbfc520e0cf63bbaecbb495c4) Modify changelogs for v1.12
  - [`4b3a077d6f28`](https://github.com/openshift/velero/commit/4b3a077d6f28bbb35f0b0acdcf2251c731c6e82b) issue 6786:always delete VSC regardless of the deletion policy
  - [`f2f5cff7331e`](https://github.com/openshift/velero/commit/f2f5cff7331e1213b1668a0acc7c5173bfe41c7a) issue: move plugin depdending podvolume functions to util pkg
  - [`689a4429b33a`](https://github.com/openshift/velero/commit/689a4429b33ad99d4117bd8112be3b80194a4fd0) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`cd4178ed5bc4`](https://github.com/openshift/velero/commit/cd4178ed5bc47c16433653e6891338b1c21de847) changelog
  - [`5fa6c9756386`](https://github.com/openshift/velero/commit/5fa6c9756386239e4b9e5dfed99ba3d8c5ccd821) Add support for block volumes (#6680) (#6897)
  - [`05b45176be2e`](https://github.com/openshift/velero/commit/05b45176be2ef240f1759f25318f777fe415b6d1) Replace the base image with paketobuildpacks image
  - [`a2bf44b8ac55`](https://github.com/openshift/velero/commit/a2bf44b8ac55d63d08c03e957565172878e47e5e) issue 6734: spread backup pod evenly
  - [`7763408ab1fa`](https://github.com/openshift/velero/commit/7763408ab1fa3e53ea60d911393f7a55e411b042) Add doc links for new features to release note
  - [`e59db61a7786`](https://github.com/openshift/velero/commit/e59db61a7786a5ff713a8b650c471abbe1aa5835) fix issue 6647
  - [`811824c474ae`](https://github.com/openshift/velero/commit/811824c474ae9267798bf075bf211414f4f021a6) Perf improvements for existing resource restore
  - [`605ae2db4fb1`](https://github.com/openshift/velero/commit/605ae2db4fb12b499644f52de54f1268c402f2be) issue #6807: Retry failed create when using generateName
  - [`718e734cfa97`](https://github.com/openshift/velero/commit/718e734cfa975833b409c10826128fdb8d8e629e) Import auth provider plugins
  - [`47d0598259b5`](https://github.com/openshift/velero/commit/47d0598259b598c1cc5c11da79438fa023a16d71) Add v1.12.1 changelog
  - [`c40ce3738e16`](https://github.com/openshift/velero/commit/c40ce3738e16acad3882ffddca816ff909968edc) Make Windows build skip BlockMode code.
  - [`709f1ba4f827`](https://github.com/openshift/velero/commit/709f1ba4f82758ba38b618c81daaf660b131c43f) udmrepo use region specified in BSL when s3URL is empty
  - [`b2b1d00a92fd`](https://github.com/openshift/velero/commit/b2b1d00a92fd67ac4136328bc665594d977d8890) Change v1.12.1 changelog
  - [`255c328dedd1`](https://github.com/openshift/velero/commit/255c328dedd125d964015954d31487018f000f80) Dockerfile.ubi/travis local files
  - [`421295b1fd1f`](https://github.com/openshift/velero/commit/421295b1fd1f75396ae09bfa879dd3e5a4508024) Add BZ + Publish automation to repo (#82)
  - [`eec43c08b8c9`](https://github.com/openshift/velero/commit/eec43c08b8c9ec1ea3b333d1f24dec5273813feb) remove dependabot config from fork
  - [`14d71719eef6`](https://github.com/openshift/velero/commit/14d71719eef6696aa7f26ea67689e4494af2cc94) Create Makefile.prow
  - [`45c5c95cc88b`](https://github.com/openshift/velero/commit/45c5c95cc88bbbddeaf7a52e96b2643b0c576f9d) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`8bb5f0d337e5`](https://github.com/openshift/velero/commit/8bb5f0d337e592a653d91b7deb1d5f114ae10769) build velero-helper binary for datamover pod
  - [`a1423e98d4a8`](https://github.com/openshift/velero/commit/a1423e98d4a83d12307a90ee4e08d80933c059e5) restore: Use warning when Create IsAlreadyExist and Get error
  - [`3c4b258b1288`](https://github.com/openshift/velero/commit/3c4b258b128886b9dcd0c884727fe384a32b3438) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c2e4da6aa224`](https://github.com/openshift/velero/commit/c2e4da6aa224974ca794364df1b9a42623367976) use ubi9-latest to build
  - [`096f98bab081`](https://github.com/openshift/velero/commit/096f98bab08133711c0124fe90331e2431200751) OADP-4225: add tzdata to Dockerfile.ubi
  - [`260791f26ca0`](https://github.com/openshift/velero/commit/260791f26ca094e87f9ec26ed22b00fa1d541e31) fix: CI (#316)
  - [`ebf9a8040a1a`](https://github.com/openshift/velero/commit/ebf9a8040a1a15a777594e5e504f932452ff9db0) fix: ARM images (#332)
  - [`5182cc15198c`](https://github.com/openshift/velero/commit/5182cc15198c99e75c37e143910b435fb752c3cb) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`59f190120346`](https://github.com/openshift/velero/commit/59f190120346724acc5d06348fd58d492588fbb6) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`964707ed0348`](https://github.com/openshift/velero/commit/964707ed0348d2f3dedc16fa8e32b9c7c91a6a45) Downstream only: Rework of Makefile and incusion of lint
  - [`a01dc2182518`](https://github.com/openshift/velero/commit/a01dc2182518b72c98954ceb71b4afb99f3c945e) Downstream only - fix lint error in downtream change (#343)
  - [`7b813e2431a6`](https://github.com/openshift/velero/commit/7b813e2431a6eb01f6166032150eab49320e4925) run oadp-operator e2e test from the velero repo (#353)
  - [`9edfd8fabf17`](https://github.com/openshift/velero/commit/9edfd8fabf1729b410248f23a5d80183209673c2) DS Owners
  - [`88838f630b6e`](https://github.com/openshift/velero/commit/88838f630b6e369e7849ca7d44d323acd242389e) updated controller-gen version
  - [`cc24c49b0954`](https://github.com/openshift/velero/commit/cc24c49b0954141c4898479f42c1427497839c4e) Include velero-restore-helper binary in velero image (#374)
  - [`cae775976552`](https://github.com/openshift/velero/commit/cae775976552fa564877604b24a11d1950203096) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`7f5b150a1f51`](https://github.com/openshift/velero/commit/7f5b150a1f51f56aea008d2aed3557dedfe3a45a) UPSTREAM: <drop>: Updating go modules
  - [`d4d86737ff35`](https://github.com/openshift/velero/commit/d4d86737ff35b95ef513ab6aeea1f4cead3c52a2) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`f419aa266a26`](https://github.com/openshift/velero/commit/f419aa266a26218673cc20e490380601cb4a43bb) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`97532ab515fb`](https://github.com/openshift/velero/commit/97532ab515fb85fafafd7bd7d7a1c602c4159699) UPSTREAM: <drop>: Updating go modules
  - [`96beb758623b`](https://github.com/openshift/velero/commit/96beb758623bdec696014706849fba2d19c9f153) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`ec84d50a24f7`](https://github.com/openshift/velero/commit/ec84d50a24f70827ba34520e424786fdc23a6f6b) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`4a2bc54ee4d2`](https://github.com/openshift/velero/commit/4a2bc54ee4d230b1b02f0ce977ff71c2f52ea996) add konflux.Dockerfile to oadp-1.6
  - [`df65c59035c7`](https://github.com/openshift/velero/commit/df65c59035c7869d80acfe73f48f10a29a55f506) update velero version to 1.18.0
  - [`d9a9c9045d7b`](https://github.com/openshift/velero/commit/d9a9c9045d7b957d241696ee92fece19737f2b48) UPSTREAM: <drop>: Updating go modules
  - [`06548221a6cb`](https://github.com/openshift/velero/commit/06548221a6cbe45a9cf656300821300e09669369) UPSTREAM: <drop>: Updating go modules
  - [`8ec246fd598f`](https://github.com/openshift/velero/commit/8ec246fd598f2ce65b2a4bfef7fb272448de1f50) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`5908f62089a3`](https://github.com/openshift/velero/commit/5908f62089a3dbbf51094d3bb6f646ce2ee49482) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8373027be9ec`](https://github.com/openshift/velero/commit/8373027be9ec89c448b0eac0e63705d66aeb210a) Merge pull request #503 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`d245d3b0d562`](https://github.com/openshift/velero/commit/d245d3b0d562aaf26235dc756ac23ad2bd0def34) Bump golang.net/x/net to 0.51.0 to fix CVE-2026-27141
  - [`383c796386cf`](https://github.com/openshift/velero/commit/383c796386cf6fb840b1d8a45ec124f1091124de) Merge pull request #9774 from blackpiglet/xj014661/1.18/CVE-2026-27141
  - [`cc3f2d419ef6`](https://github.com/openshift/velero/commit/cc3f2d419ef6821a832fc49adb7e0f87727c463e) merge upstream/v1.18.1-rc.2 into oadp-1.6
  - [`7482783755aa`](https://github.com/openshift/velero/commit/7482783755aa1fe81f853e502dba1b4b20b4edb4) skip subresource in resource discovery (#6688)
  - [`b066270ba517`](https://github.com/openshift/velero/commit/b066270ba517e2888526483bcdd7b0eb50ddfa02) fix issue 6753
  - [`c4252507a061`](https://github.com/openshift/velero/commit/c4252507a061bcf6f25e2c7bc9e586dbe6728b35) Update restore controller logic for restore deletion (#6761)
  - [`c19bf39a9fca`](https://github.com/openshift/velero/commit/c19bf39a9fca75ebb873e03186ad86c72578229a) Fix #6752: add namespace exclude check.
  - [`083d1a134ec4`](https://github.com/openshift/velero/commit/083d1a134ec41c8eeb105f565b09fe208b19edb7) add csi snapshot data movement doc
  - [`cd1acc2fe0d5`](https://github.com/openshift/velero/commit/cd1acc2fe0d5d278449e8d35cd3a3d378b0c214e) Modify changelogs for v1.12
  - [`ff5deb319b8e`](https://github.com/openshift/velero/commit/ff5deb319b8ec1fcce509fdd66bfadb381fb641f) issue 6786:always delete VSC regardless of the deletion policy
  - [`b36b2f1e1cb0`](https://github.com/openshift/velero/commit/b36b2f1e1cb0b3a5536c0cbf0f314f19dc8898d2) issue: move plugin depdending podvolume functions to util pkg
  - [`8f93574de224`](https://github.com/openshift/velero/commit/8f93574de2241f2daafe911caeee76ef50d5dc4e) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`70a2e1a5dcb2`](https://github.com/openshift/velero/commit/70a2e1a5dcb246625a8d5338cda29d67cb5f9603) changelog
  - [`5f4b36f6f606`](https://github.com/openshift/velero/commit/5f4b36f6f6068cb6e03639c05990deabd7c79b2e) Add support for block volumes (#6680) (#6897)
  - [`7ff69a833eab`](https://github.com/openshift/velero/commit/7ff69a833eab00d191de30d88c78913f70bd0c22) Replace the base image with paketobuildpacks image
  - [`62090cc316a7`](https://github.com/openshift/velero/commit/62090cc316a78990053d8e07091b6600a2394666) issue 6734: spread backup pod evenly
  - [`eef0e7492a29`](https://github.com/openshift/velero/commit/eef0e7492a2912a54b9b2ab2c6dbef427d3c9878) Add doc links for new features to release note
  - [`43243df828c4`](https://github.com/openshift/velero/commit/43243df828c47366251c12a2621fbbaef32c19ed) fix issue 6647
  - [`0f29db18db0d`](https://github.com/openshift/velero/commit/0f29db18db0d993427b0118b7c16ec1af433025a) Perf improvements for existing resource restore
  - [`b9cc69e3691c`](https://github.com/openshift/velero/commit/b9cc69e3691cc10c6a0257435b17294df843e555) issue #6807: Retry failed create when using generateName
  - [`055bebaccb79`](https://github.com/openshift/velero/commit/055bebaccb79b808206206f414e6d9a8a9d71bca) Import auth provider plugins
  - [`03a0ec1368e1`](https://github.com/openshift/velero/commit/03a0ec1368e1cf4244bd9f35f34da5a5a703246b) Add v1.12.1 changelog
  - [`766f70de6768`](https://github.com/openshift/velero/commit/766f70de67682399ce38ae5859cf0172fee0c7a3) Make Windows build skip BlockMode code.
  - [`1c9942679ada`](https://github.com/openshift/velero/commit/1c9942679ada784e24feb4c95221478db81ef30c) udmrepo use region specified in BSL when s3URL is empty
  - [`fd3cc2d632c8`](https://github.com/openshift/velero/commit/fd3cc2d632c82806514d53662a4457890e9b9f02) Change v1.12.1 changelog
  - [`be6b1ea4de39`](https://github.com/openshift/velero/commit/be6b1ea4de395858cfb357e47d8de0607d84cb99) Dockerfile.ubi/travis local files
  - [`715477b59724`](https://github.com/openshift/velero/commit/715477b59724b7af855bcd0cf67d754fb1d3eab0) Add BZ + Publish automation to repo (#82)
  - [`f140d4fbf74f`](https://github.com/openshift/velero/commit/f140d4fbf74f5a3ca3c19f71d3856e5797e6decd) remove dependabot config from fork
  - [`9c5e20f8b64d`](https://github.com/openshift/velero/commit/9c5e20f8b64df43698175be53c81e0b13fa4e316) Create Makefile.prow
  - [`6e9bc2218dce`](https://github.com/openshift/velero/commit/6e9bc2218dcec3d9ac8621f632b5b66c621ab1dc) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`de8f84adce37`](https://github.com/openshift/velero/commit/de8f84adce375c18cc3487467187d2e5857bab21) build velero-helper binary for datamover pod
  - [`a63ac5e10409`](https://github.com/openshift/velero/commit/a63ac5e10409bf33161f918c1f7b4f81892346bc) restore: Use warning when Create IsAlreadyExist and Get error
  - [`4d95c4f2969c`](https://github.com/openshift/velero/commit/4d95c4f2969cb7007473b1c5e3f1ce30074bf6f0) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`c37b37d9dbdb`](https://github.com/openshift/velero/commit/c37b37d9dbdb5f0c7136a516c5f94ce1fe4d9f43) use ubi9-latest to build
  - [`5c6d68e996f0`](https://github.com/openshift/velero/commit/5c6d68e996f0d058189f667d05a9598d42904dd2) OADP-4225: add tzdata to Dockerfile.ubi
  - [`ba10bf57d93d`](https://github.com/openshift/velero/commit/ba10bf57d93d46fbd3c9596ec79042f0a40f5f74) fix: CI (#316)
  - [`17858ee18a87`](https://github.com/openshift/velero/commit/17858ee18a870ca0b330c215cbfd060844060964) fix: ARM images (#332)
  - [`a80a81dd9d39`](https://github.com/openshift/velero/commit/a80a81dd9d3998e4d9319d3ae06b4441e0968e11) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`763f89b43ab0`](https://github.com/openshift/velero/commit/763f89b43ab084a7415ee870afeb4357185a0644) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`de2abbe6601d`](https://github.com/openshift/velero/commit/de2abbe6601dbe4d0c019eb42ddc232c120ba3e5) Downstream only: Rework of Makefile and incusion of lint
  - [`b7dbf9d73d39`](https://github.com/openshift/velero/commit/b7dbf9d73d391ca99b211fc2dcc0b4b36e70c39b) Downstream only - fix lint error in downtream change (#343)
  - [`116cc72f34c3`](https://github.com/openshift/velero/commit/116cc72f34c323c47c33ffa07efef104d9b699ad) run oadp-operator e2e test from the velero repo (#353)
  - [`639df8619613`](https://github.com/openshift/velero/commit/639df86196136b7fdd9106f7e6df7e895ff923b1) DS Owners
  - [`ff614dcb7916`](https://github.com/openshift/velero/commit/ff614dcb79162b0fb8f6938a6a162ebaf850cd98) updated controller-gen version
  - [`ee5bc2f8316f`](https://github.com/openshift/velero/commit/ee5bc2f8316fd97cb137d3a8e5c7a54ecaae2b11) Include velero-restore-helper binary in velero image (#374)
  - [`95fbd1ee979d`](https://github.com/openshift/velero/commit/95fbd1ee979dce01c75f99ffcc185bb7bdb19a89) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`8415dec71f7f`](https://github.com/openshift/velero/commit/8415dec71f7fcd856c4bc23d042bf0c105ff2f8f) UPSTREAM: <drop>: Updating go modules
  - [`877a469fd7de`](https://github.com/openshift/velero/commit/877a469fd7de1f896632aae92c7f62263d9026ad) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`59035748ccea`](https://github.com/openshift/velero/commit/59035748ccea1c1ba437abec86a51da5d11237c1) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`3bb55c014a9c`](https://github.com/openshift/velero/commit/3bb55c014a9cbaa01f14b1cd3ec750b96abe9c8e) UPSTREAM: <drop>: Updating go modules
  - [`d733c6d18d3a`](https://github.com/openshift/velero/commit/d733c6d18d3a620362eac068525b4ac9f998179b) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`a6ecadab6a91`](https://github.com/openshift/velero/commit/a6ecadab6a913e7b5d5ef01ea50dd9dba5f4216d) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`ef887b17f1eb`](https://github.com/openshift/velero/commit/ef887b17f1eb4c867c872a40fbce75efba7137b0) add konflux.Dockerfile to oadp-1.6
  - [`e09032578354`](https://github.com/openshift/velero/commit/e090325783546cb63ec6e8bfb7dac34672a084f6) update velero version to 1.18.0
  - [`b5bf18bb8105`](https://github.com/openshift/velero/commit/b5bf18bb81055a44cb7daacc2bac9252c3cd3f8d) UPSTREAM: <drop>: Updating go modules
  - [`8a00505f9414`](https://github.com/openshift/velero/commit/8a00505f941458247b0f5299dbdf151df70cc2bc) UPSTREAM: <drop>: Updating go modules
  - [`a898ef631dcc`](https://github.com/openshift/velero/commit/a898ef631dcc578b7dccd1130091c427956a550b) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`ad3688a0fb21`](https://github.com/openshift/velero/commit/ad3688a0fb2188aee698f7af23fa27b94fb0462a) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`8f2bdc6c9cff`](https://github.com/openshift/velero/commit/8f2bdc6c9cff9fda09a213b02e6cedaab4827a24) UPSTREAM: <drop>: Updating go modules
  - [`1507da80091a`](https://github.com/openshift/velero/commit/1507da80091ac56e2c91211eed3b2244661e6a76) Merge pull request #504 from oadp-rebasebot/rebase-bot-oadp-1.6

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

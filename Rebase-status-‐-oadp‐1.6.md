# OADP Rebase Status: oadp-1.6

_Generated 2026-03-16 10:50 CET_

**Score: 11/14 repos ready (78%)** | 3 errors

## Wave 1 — base dependencies

| Repo | Upstream | Rebase CI | Config | Branch | Rebase | Go | CI Cfg | Sync | Konflux | ImgSync |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [migtools/kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `project-velero/kopia @ v0.22.3-velero-patch` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | ✅ | ✅ | ✅ | 1.25 | — | ✅ | — | — |
| [openshift/restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [migtools/filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `filebrowser/filebrowser @ master` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | ✅ | ✅ | ✅ | 1.25 | ✅ | ✅ | — | — |

## Wave 2 — velero

| Repo | Upstream | Rebase CI | Config | Branch | Rebase | Go | CI Cfg | Sync | Konflux | ImgSync |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [openshift/velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `vmware-tanzu/velero @ release-1.18` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |

## Wave 3 — plugins + operator

| Repo | Upstream | Rebase CI | Config | Branch | Rebase | Go | CI Cfg | Sync | Konflux | ImgSync |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [openshift/oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 2/2 | — | 2026-03-16 |
| [openshift/velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `vmware-tanzu/velero-plugin-for-aws @ v1.14.0` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |
| [openshift/velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |
| [openshift/velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `vmware-tanzu/velero-plugin-for-microsoft-azure @ v1.14.0` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |
| [openshift/velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | `vmware-tanzu/velero-plugin-for-gcp @ v1.14.0` | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |

## Wave 4 — downstream controllers

| Repo | Upstream | Rebase CI | Config | Branch | Rebase | Go | CI Cfg | Sync | Konflux | ImgSync |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [migtools/oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/2 | — | 2026-03-16 |
| [openshift/openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |
| [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |
| [migtools/oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/1 | — | 2026-03-16 |

**migtools/oadp-non-admin**
- :zap: **openshift/oadp-operator**: `55e2b151fd3d` → `1bcef165c7ef`
  - [`3b96bb0b2809`](https://github.com/openshift/oadp-operator/commit/3b96bb0b2809f19604863fbdf683b2e8d6aebdb0) UPSTREAM: <carry>: Update image tags from latest to oadp-1.6
  - [`1bcef165c7ef`](https://github.com/openshift/oadp-operator/commit/1bcef165c7ef8579ddf5f8cb27fce34b249b391a) Merge pull request #2118 from mpryc/oadp-1.6-img-references

## Wave 5 — final dependents

| Repo | Upstream | Rebase CI | Config | Branch | Rebase | Go | CI Cfg | Sync | Konflux | ImgSync |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| [openshift/oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 2/3 | — | 2026-03-16 |
| [migtools/kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | ✅ | ✅ | ✅ | 1.25.7 | ✅ | 1/2 | — | 2026-03-16 |

**openshift/oadp-must-gather**
- :zap: **openshift/oadp-operator**: `55e2b151fd3d` → `1bcef165c7ef`
  - [`3b96bb0b2809`](https://github.com/openshift/oadp-operator/commit/3b96bb0b2809f19604863fbdf683b2e8d6aebdb0) UPSTREAM: <carry>: Update image tags from latest to oadp-1.6
  - [`1bcef165c7ef`](https://github.com/openshift/oadp-operator/commit/1bcef165c7ef8579ddf5f8cb27fce34b249b391a) Merge pull request #2118 from mpryc/oadp-1.6-img-references

**migtools/kubevirt-datamover-plugin**
- :zap: **migtools/kubevirt-datamover-controller**: `6393b88590ad` → `5aa68a3b0bae`
  - [`53ecb7677e7e`](https://github.com/migtools/kubevirt-datamover-controller/commit/53ecb7677e7e77762d994c5c1985a9e748f4df4b) fix: serialize concurrent DataUploads per VM to prevent VMBT destruction
  - [`2b4e699f1820`](https://github.com/migtools/kubevirt-datamover-controller/commit/2b4e699f1820349e7cbc067bc2fb570e2f208762) Merge pull request #29 from mpryc/fix_race_condition
  - [`61c7dd73350f`](https://github.com/migtools/kubevirt-datamover-controller/commit/61c7dd73350fba204c959acd75f76d0511174e1b) UPSTREAM: <drop>: Updating go modules
  - [`5aa68a3b0bae`](https://github.com/migtools/kubevirt-datamover-controller/commit/5aa68a3b0bae2341f6c340a7aee0de791cc191ed) Merge pull request #36 from oadp-rebasebot/rebase-bot-oadp-1.6


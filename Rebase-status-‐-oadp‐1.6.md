# OADP Rebase Status: oadp-1.6

_Generated 2026-05-22 16:13 CEST_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**17/18 repos ready (94%)** | 1 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v2.63.5](https://github.com/filebrowser/filebrowser/tree/v2.63.5) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-05-19](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-05-21](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.1](https://github.com/velero-io/velero/tree/v1.18.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (6/7)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-oadp-1-6) | — | — | [1.25.7 (tc 1.26.3)](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/go.mod) | — | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 2/2 | [2026-05-19](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `216dd62a1caf` → `d6cee0cc6900`
  - [`42213db8af3b`](https://github.com/openshift/velero/commit/42213db8af3bf71b616de44d6eb6b56be3372ba9) changelog
  - [`4d86e1a28fd7`](https://github.com/openshift/velero/commit/4d86e1a28fd77e3a62f63da70fc44dc6913f04fd) Add support for block volumes (#6680) (#6897)
  - [`2588175a99e8`](https://github.com/openshift/velero/commit/2588175a99e861016e6474283c430d1ef34b7d7d) Replace the base image with paketobuildpacks image
  - [`0bc8f838b325`](https://github.com/openshift/velero/commit/0bc8f838b325c5e5798ef102c75bd58be8a18e5f) issue 6734: spread backup pod evenly
  - [`5924da674a89`](https://github.com/openshift/velero/commit/5924da674a89f25f1655e46781f851e1b93db124) Add doc links for new features to release note
  - [`2190f6477e04`](https://github.com/openshift/velero/commit/2190f6477e04ee361fcc7c236a3940c99b2f712c) fix issue 6647
  - [`eff14edff68a`](https://github.com/openshift/velero/commit/eff14edff68aa2ecd81fc2430ad8a5afd612a5d2) Perf improvements for existing resource restore
  - [`9d8d2992b809`](https://github.com/openshift/velero/commit/9d8d2992b8099e97a1c553ab7b5c56afb87ca32a) issue #6807: Retry failed create when using generateName
  - [`5ffbd2181725`](https://github.com/openshift/velero/commit/5ffbd2181725851f57516f226157fe16aea2d3ef) Import auth provider plugins
  - [`f97e681bcd76`](https://github.com/openshift/velero/commit/f97e681bcd760cc5ae3e9b4b2e569cb6a0b489de) Add v1.12.1 changelog
  - [`67e0f28e4015`](https://github.com/openshift/velero/commit/67e0f28e4015d7cd15fecf59dc4e44ed89815170) Make Windows build skip BlockMode code.
  - [`f86554a664e4`](https://github.com/openshift/velero/commit/f86554a664e4b89409e14b8721fc509ca2a88eef) udmrepo use region specified in BSL when s3URL is empty
  - [`ff7f263e3aea`](https://github.com/openshift/velero/commit/ff7f263e3aeafa1135168e7cbb9a3444610a2d0a) Change v1.12.1 changelog
  - [`8356f0490656`](https://github.com/openshift/velero/commit/8356f049065665c5336fcbbec89b053d31f25ba8) Dockerfile.ubi/travis local files
  - [`1a51d611ddaf`](https://github.com/openshift/velero/commit/1a51d611ddafac1207f4a7cf6dc4d9f3c51b8855) Add BZ + Publish automation to repo (#82)
  - [`c49f4879407a`](https://github.com/openshift/velero/commit/c49f4879407a6241c7a92742b22e48d401713aca) remove dependabot config from fork
  - [`bc62c560b22c`](https://github.com/openshift/velero/commit/bc62c560b22c7eb1719fbe8df7cf6c4390323038) Create Makefile.prow
  - [`3e4508546149`](https://github.com/openshift/velero/commit/3e4508546149fbab30cf5f16617a66567fae0a8b) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`f252eca77a8f`](https://github.com/openshift/velero/commit/f252eca77a8fab18642c8e59ed712aa5acd47c28) build velero-helper binary for datamover pod
  - [`c57832222f15`](https://github.com/openshift/velero/commit/c57832222f15e84d7e97014e4d878cf38e5e57ca) restore: Use warning when Create IsAlreadyExist and Get error
  - [`fed56b8f9e6b`](https://github.com/openshift/velero/commit/fed56b8f9e6bcf52ce42fa71b05a7af636109a05) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`030476b5a4aa`](https://github.com/openshift/velero/commit/030476b5a4aae592aea12059eeea381827a38d2a) use ubi9-latest to build
  - [`98c5ab0fe123`](https://github.com/openshift/velero/commit/98c5ab0fe123dc363611f770c7c4949ae5b8ca3f) OADP-4225: add tzdata to Dockerfile.ubi
  - [`c233529683f3`](https://github.com/openshift/velero/commit/c233529683f3bf060295edcdf04daccdcbf09d39) fix: CI (#316)
  - [`2c4473517c95`](https://github.com/openshift/velero/commit/2c4473517c95abc90b6ca08441765e3e8e125fd3) fix: ARM images (#332)
  - [`92ee6a8c299b`](https://github.com/openshift/velero/commit/92ee6a8c299b2bd301c19719c8a5dc28c65724d9) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`a0b4bb7f7e73`](https://github.com/openshift/velero/commit/a0b4bb7f7e731c2fb2ff592a7161bfd20cd80b17) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`661fb1c280b5`](https://github.com/openshift/velero/commit/661fb1c280b5388fdb67fdcddbbb1b52ebdcca81) Downstream only: Rework of Makefile and incusion of lint
  - [`12dcd53c00b2`](https://github.com/openshift/velero/commit/12dcd53c00b2708de2f8ebbf04c9e4ed511909e3) Downstream only - fix lint error in downtream change (#343)
  - [`3514205ab2bc`](https://github.com/openshift/velero/commit/3514205ab2bcd603c91e60f2465a290319fec7c1) run oadp-operator e2e test from the velero repo (#353)
  - [`ca18cbcfa008`](https://github.com/openshift/velero/commit/ca18cbcfa00820fae0159f18ef26e94bd3bacaec) DS Owners
  - [`1dd9e0ad8437`](https://github.com/openshift/velero/commit/1dd9e0ad8437d5ee1acd352a184ec7582b5fc789) updated controller-gen version
  - [`864979596d25`](https://github.com/openshift/velero/commit/864979596d255d054b490f59c983b3485df656fc) Include velero-restore-helper binary in velero image (#374)
  - [`f4215a9ba57e`](https://github.com/openshift/velero/commit/f4215a9ba57ec9345fe2430767578bd0754f742d) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`05479cab1ed4`](https://github.com/openshift/velero/commit/05479cab1ed460e5e74aafd194c07777f7e6530a) UPSTREAM: <drop>: Updating go modules
  - [`6f7a4fedbaf9`](https://github.com/openshift/velero/commit/6f7a4fedbaf9d8405f7a0e6018abb0a5a9e0406f) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`1f9ebc115deb`](https://github.com/openshift/velero/commit/1f9ebc115deb0c69fc050f82f3577fddfc2133a9) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`2a3f60120c4f`](https://github.com/openshift/velero/commit/2a3f60120c4f99409d8e0f0d29005d8c086ee055) UPSTREAM: <drop>: Updating go modules
  - [`062c4c1f4a8c`](https://github.com/openshift/velero/commit/062c4c1f4a8caa0e1f5e597b961db277cd223e76) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`085b6413eda6`](https://github.com/openshift/velero/commit/085b6413eda63c9af255e650f58a01c3c493b6e2) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`59120602df97`](https://github.com/openshift/velero/commit/59120602df976459de1401d57afa9671e3bceec9) add konflux.Dockerfile to oadp-1.6
  - [`4b28768135fd`](https://github.com/openshift/velero/commit/4b28768135fde8fc0af4c5d65af247331115cbd8) update velero version to 1.18.0
  - [`39754533824c`](https://github.com/openshift/velero/commit/39754533824c391463d940e5f9494d26f7cbad0b) UPSTREAM: <drop>: Fix malformed unicode characters in filenames
  - [`f884645ad528`](https://github.com/openshift/velero/commit/f884645ad528bcfa355503fec282bf670135814c) UPSTREAM: <drop>: Updating go modules
  - [`ea34d4d90057`](https://github.com/openshift/velero/commit/ea34d4d900570574678bbdb38389da25b52988ee) Merge pull request #496 from oadp-rebasebot/rebase-bot-oadp-1.6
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
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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
  - [`26ef8fa7df68`](https://github.com/openshift/velero/commit/26ef8fa7df68dfa9ab8aa4669b8ac47340b0c510) Modify the E2E version comparison logic. (#9787)
  - [`a8588c0c9f03`](https://github.com/openshift/velero/commit/a8588c0c9f038dc4f362f463d5979c3c4e1acec0) merge upstream/v1.18.1 into oadp-1.6
  - [`3eec75c51319`](https://github.com/openshift/velero/commit/3eec75c5131934ca59effa22795bfa2214e4af9e) skip subresource in resource discovery (#6688)
  - [`ec96b2eead05`](https://github.com/openshift/velero/commit/ec96b2eead05a1ba88ba2348f79a0078ffb48299) fix issue 6753
  - [`ea2b00bba430`](https://github.com/openshift/velero/commit/ea2b00bba4309e3f37ac187b77536bb7370246fc) Update restore controller logic for restore deletion (#6761)
  - [`2937c70c8ad2`](https://github.com/openshift/velero/commit/2937c70c8ad241779fd5a4d8be899d36de3a1b88) Fix #6752: add namespace exclude check.
  - [`ae012752b725`](https://github.com/openshift/velero/commit/ae012752b7254c207bdc0381c3c5b3490671d6d0) add csi snapshot data movement doc
  - [`da006f569b6c`](https://github.com/openshift/velero/commit/da006f569b6c63373716fc971ec3964773de7b79) Modify changelogs for v1.12
  - [`30a5be5774ae`](https://github.com/openshift/velero/commit/30a5be5774aef1d742f8971c44901334ad3a6511) issue 6786:always delete VSC regardless of the deletion policy
  - [`e42238824cb7`](https://github.com/openshift/velero/commit/e42238824cb7d30aaa41521b92b4e9cd4e47f55e) issue: move plugin depdending podvolume functions to util pkg
  - [`32e4d62186ed`](https://github.com/openshift/velero/commit/32e4d62186edf419fe6f51802e89a654f3babe24) issue 6880: set ParallelUploadAboveSize as MaxInt64
  - [`147a269a2e8f`](https://github.com/openshift/velero/commit/147a269a2e8fe56a74aaf1ecf80d34ecad6b98d8) changelog
  - [`972b5f22060c`](https://github.com/openshift/velero/commit/972b5f22060c9b477018828a07ce40b5804bb16c) Add support for block volumes (#6680) (#6897)
  - [`e9995fb96040`](https://github.com/openshift/velero/commit/e9995fb960409293e174e2a492f719904af5f784) Replace the base image with paketobuildpacks image
  - [`9bb8fd3782ac`](https://github.com/openshift/velero/commit/9bb8fd3782ac21337ff27bfc3e4db64fbfed3a02) issue 6734: spread backup pod evenly
  - [`4e286732c915`](https://github.com/openshift/velero/commit/4e286732c9155c9dffddbb96bcfac3951d4793f1) Add doc links for new features to release note
  - [`7c20b79ee740`](https://github.com/openshift/velero/commit/7c20b79ee74092e1012f2fcf5d251595cce11749) fix issue 6647
  - [`e49b4e14ffad`](https://github.com/openshift/velero/commit/e49b4e14ffad6ae445e519455aa391ec1c6e2873) Perf improvements for existing resource restore
  - [`00983ee76b6d`](https://github.com/openshift/velero/commit/00983ee76b6d827a0126f3750e7f598f79890810) issue #6807: Retry failed create when using generateName
  - [`5a325fac9613`](https://github.com/openshift/velero/commit/5a325fac9613dadeac280a9d08af617ad8c7e298) Import auth provider plugins
  - [`030e17ff4ec8`](https://github.com/openshift/velero/commit/030e17ff4ec8f8051fdefeffa6b8bdf42a744b8a) Add v1.12.1 changelog
  - [`43519bdf5027`](https://github.com/openshift/velero/commit/43519bdf5027f53201c1f56bd3363006d8deb1cb) Make Windows build skip BlockMode code.
  - [`80b42865ccaa`](https://github.com/openshift/velero/commit/80b42865ccaa59142746db7fd17b3a87098f9ccc) udmrepo use region specified in BSL when s3URL is empty
  - [`1556d2b7b983`](https://github.com/openshift/velero/commit/1556d2b7b9836f9cb99e48ed79fa984ee2a73b5c) Change v1.12.1 changelog
  - [`329bc8679ae4`](https://github.com/openshift/velero/commit/329bc8679ae400053c31bbef89cfe0adee94dfcd) Dockerfile.ubi/travis local files
  - [`059c27e57653`](https://github.com/openshift/velero/commit/059c27e57653c1210a401e928df1bda2c650ecc8) Add BZ + Publish automation to repo (#82)
  - [`b764920725c4`](https://github.com/openshift/velero/commit/b764920725c4a3fb199ad6123633e80229fd4b68) remove dependabot config from fork
  - [`6f7721fc2b00`](https://github.com/openshift/velero/commit/6f7721fc2b0045954ed4e5e47e9450a3b6d90dae) Create Makefile.prow
  - [`a8d1d39e49de`](https://github.com/openshift/velero/commit/a8d1d39e49dec17e642640f102b41e1f8f9c6c51) set HOME in velero image for kopia, update controller-gen for CI (#280)
  - [`364ea115b738`](https://github.com/openshift/velero/commit/364ea115b738012565e4e7c9f5dac9154ae25146) build velero-helper binary for datamover pod
  - [`6093056fb301`](https://github.com/openshift/velero/commit/6093056fb3013899d62c8057eee23cdd3bed11ab) restore: Use warning when Create IsAlreadyExist and Get error
  - [`f0b258012ef0`](https://github.com/openshift/velero/commit/f0b258012ef0bf50394f54fe3172b4acbc5b0b32) kopia/repository/config/aws.go: Set session.Options profile from config
  - [`a98e2d090580`](https://github.com/openshift/velero/commit/a98e2d0905808b7554417d091b57d1da6af0d935) use ubi9-latest to build
  - [`2d4e39466882`](https://github.com/openshift/velero/commit/2d4e394668829965d021773b0bb55d6a9aff0595) OADP-4225: add tzdata to Dockerfile.ubi
  - [`bf275bf3e8f4`](https://github.com/openshift/velero/commit/bf275bf3e8f41ae414d1977badae93e16fd7dfae) fix: CI (#316)
  - [`d414c5fb69c1`](https://github.com/openshift/velero/commit/d414c5fb69c16a2689573ef16730fc49a7b9e826) fix: ARM images (#332)
  - [`b3731e93f646`](https://github.com/openshift/velero/commit/b3731e93f64672fd9f533436ecc47053364d6c1f) ubi: BUILDPLATFORM to build stage to enable cross compile. (#336)
  - [`89cb2eb07f08`](https://github.com/openshift/velero/commit/89cb2eb07f082e14f0578b83a998d6c0b05eede3) OADP-4640: Downstream only to allow override kopia default algorithms (#334) (#338)
  - [`35e3116cf845`](https://github.com/openshift/velero/commit/35e3116cf84540a75f090f754b688322711b0476) Downstream only: Rework of Makefile and incusion of lint
  - [`f1508cfc9a8e`](https://github.com/openshift/velero/commit/f1508cfc9a8eb86632e78247b0ec2cfe54b073f0) Downstream only - fix lint error in downtream change (#343)
  - [`c517d0736fc3`](https://github.com/openshift/velero/commit/c517d0736fc3d732e988038226504fc68a289550) run oadp-operator e2e test from the velero repo (#353)
  - [`888650638f4d`](https://github.com/openshift/velero/commit/888650638f4dcc3c8b167767f90ce54525b7dfbe) DS Owners
  - [`0f1cc6eaa976`](https://github.com/openshift/velero/commit/0f1cc6eaa976b8dd9505a921bc860d8be5c16e26) updated controller-gen version
  - [`843d9ba8f0d3`](https://github.com/openshift/velero/commit/843d9ba8f0d3b097af1227020235c42f65831588) Include velero-restore-helper binary in velero image (#374)
  - [`54fccdbdf51b`](https://github.com/openshift/velero/commit/54fccdbdf51be2bc451f07bf25fa1cb386ebf380) Fix restic checkout in Dockerfile.ubi to get default branch (#436)
  - [`281509f3173b`](https://github.com/openshift/velero/commit/281509f3173bcacfe6c4a70efb3b14281ddbf349) UPSTREAM: <drop>: Updating go modules
  - [`4ec06fb7b795`](https://github.com/openshift/velero/commit/4ec06fb7b79546c6a0f10ea56fdaa21897ab7af9) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-dev)
  - [`d7cb281b175e`](https://github.com/openshift/velero/commit/d7cb281b175e68f306501a60b415a091283cd6ee) UPSTREAM: <carry> Use context from test for the kopia algorithms
  - [`e302c2cd485c`](https://github.com/openshift/velero/commit/e302c2cd485ceb20cf5e8cacf4d4d04e64d17e5d) UPSTREAM: <drop>: Updating go modules
  - [`5b1edd20114b`](https://github.com/openshift/velero/commit/5b1edd20114bf47545c9279f61af643d1e023602) UPSTREAM: <drop>: update restic @ 8c4c3fbfe (branch oadp-1.6)
  - [`85e07a34a221`](https://github.com/openshift/velero/commit/85e07a34a221e9c68fabcb38c3e20d8ef2b63984) UPSTREAM: <carry>: Fix golangci-lint configuration for v2.x
  - [`0d627af1e86a`](https://github.com/openshift/velero/commit/0d627af1e86a0767a2041b7ca0a7b83d299808c5) add konflux.Dockerfile to oadp-1.6
  - [`5bb46f1de876`](https://github.com/openshift/velero/commit/5bb46f1de8765b0780326095164c1f7c370d57fb) update velero version to 1.18.0
  - [`df890a099fe2`](https://github.com/openshift/velero/commit/df890a099fe2f99b3773d9009e2d044760bd0a00) UPSTREAM: <drop>: Updating go modules
  - [`f7c4fe29acd6`](https://github.com/openshift/velero/commit/f7c4fe29acd6fe33d32b863f1b9f34909bb56d87) UPSTREAM: <drop>: Updating go modules
  - [`9adc84ca6065`](https://github.com/openshift/velero/commit/9adc84ca6065e72b5b9ae5a6c3b39cbbd0a48d31) UPSTREAM: <drop>: Normalize Go version in Dockerfiles
  - [`fde241fed4d7`](https://github.com/openshift/velero/commit/fde241fed4d7e1f24bed69290c79f1541cd69fac) UPSTREAM: <carry>: update velero version to v1.18.1-rc.1
  - [`f949e7eaf121`](https://github.com/openshift/velero/commit/f949e7eaf1210c354cbbe56c6a2a7d5197c19726) UPSTREAM: <drop>: Updating go modules
  - [`22fe9f39da21`](https://github.com/openshift/velero/commit/22fe9f39da215f2a3428b0be3006f29ab9adcdb1) UPSTREAM: <carry>: update velero version to v1.18.1
  - [`922c12bc425f`](https://github.com/openshift/velero/commit/922c12bc425fb68ce5b0f527a42e472bd8752d32) Merge pull request #506 from oadp-rebasebot/rebase-bot-oadp-1.6
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

## :white_check_mark: Wave 4 — Downstream Controllers (4/4)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 2/2 | [2026-05-19](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-vm-file-restore**

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-05-19)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-05-19)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-05-19)

## :white_check_mark: Wave 5 — Final Dependents (3/3)

| Component | Upstream | Rebase CI | PR | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 3/3 | [2026-05-19](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 4/4 | [2026-05-19](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | — | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 2/2 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

---

<details>
<summary>Column legend</summary>

| Column | Description |
| --- | --- |
| **Component** | Repository name (links to rebase PRs) |
| **Upstream** | Upstream repo and branch/tag being rebased from |
| **Rebase CI** | Prow rebasebot job status badge (links to job history) |
| **PR** | Open rebase PR from oadp-rebasebot (links to PR) |
| **Rebase** | Rebase config + rebasebot scratch branch ready |
| **Go** | Go version detected in the repo |
| **CI** | CI operator config exists in openshift/release |
| **Deps** | Internal OADP dependency sync status |
| **Quay** | Upstream [quay.io](https://quay.io/organization/konveyor) image tag + [bundle/image-references](https://github.com/openshift/oadp-operator) entry |
| **Konflux** | Build pipeline: `konflux.Dockerfile` + [ocp-build-data](https://github.com/openshift-eng/ocp-build-data) config |

</details>

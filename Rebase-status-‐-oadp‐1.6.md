# OADP Rebase Status: oadp-1.6

_Generated 2026-05-21 09:16 EDT_ | [Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)

**5/18 repos ready (27%)** | 13 errors

## :white_check_mark: Wave 1 — Independent Dependencies (3/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kopia](https://github.com/migtools/kopia/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.22.3-velero-patch](https://github.com/project-velero/kopia/tree/v0.22.3-velero-patch) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kopia-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kopia/tree/rebase-bot-oadp-1.6) | [1.25](https://github.com/migtools/kopia/blob/oadp-1.6/go.mod) | — | ✅ | — | — |
| [restic](https://github.com/openshift/restic/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | | — | SKIP | SKIP | SKIP | SKIP | SKIP | SKIP |
| [filebrowser](https://github.com/migtools/filebrowser/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [master](https://github.com/filebrowser/filebrowser/tree/master) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-filebrowser-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/filebrowser/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/filebrowser/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/filebrowser) | ✅ | [2026-05-19](https://quay.io/repository/konveyor/oadp-vmfr-access-filebrowser?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/filebrowser/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vmdp](https://github.com/migtools/oadp-vmdp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [oadp-1.6](https://github.com/migtools/kopia/tree/oadp-1.6) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vmdp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vmdp/tree/rebase-bot-oadp-1.6) | [1.25.0 (tc 1.25.4)](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vmdp) | ✅ | [2026-05-20](https://quay.io/repository/konveyor/oadp-vmdp-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vmdp/blob/oadp-1.6/konflux.Dockerfile) |

## :white_check_mark: Wave 2 — Velero Integration (1/1)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [velero](https://github.com/openshift/velero/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.18.1](https://github.com/velero-io/velero/tree/v1.18.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero) | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/velero?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero/blob/oadp-1.6/konflux.Dockerfile) |

## :construction: Wave 3 — Plugins and Operator (1/7)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [kubevirt-velero-plugin](https://github.com/migtools/kubevirt-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v0.9.0](https://github.com/kubevirt/kubevirt-velero-plugin/tree/v0.9.0) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-velero-plugin) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [hypershift-oadp-plugin](https://github.com/openshift/hypershift-oadp-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![main](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-hypershift-oadp-plugin-main) | — | [1.25.7 (tc 1.26.3)](https://github.com/openshift/hypershift-oadp-plugin/blob/main/go.mod) | — | 1/1 | [2026-05-19](https://quay.io/repository/konveyor/hypershift-oadp-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/hypershift-oadp-plugin/blob/main/konflux.Dockerfile) |
| [oadp-operator](https://github.com/openshift/oadp-operator/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-operator-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-operator/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/oadp-operator/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-operator) | 1/2 | [2026-05-19](https://quay.io/repository/konveyor/oadp-operator?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-operator/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-aws](https://github.com/openshift/velero-plugin-for-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-aws/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-aws) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-legacy-aws](https://github.com/openshift/velero-plugin-for-legacy-aws/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-legacy-aws-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-legacy-aws/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-legacy-aws) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-legacy-aws?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-legacy-aws/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-microsoft-azure](https://github.com/openshift/velero-plugin-for-microsoft-azure/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-microsoft-azure/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-microsoft-azure-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-microsoft-azure/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-microsoft-azure) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-microsoft-azure?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-microsoft-azure/blob/oadp-1.6/konflux.Dockerfile) |
| [velero-plugin-for-gcp](https://github.com/openshift/velero-plugin-for-gcp/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) | [v1.14.1](https://github.com/velero-io/velero-plugin-for-gcp/tree/v1.14.1) | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-velero-plugin-for-gcp-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/velero-plugin-for-gcp/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/velero-plugin-for-gcp) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/velero-plugin-for-gcp?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/velero-plugin-for-gcp/blob/oadp-1.6/konflux.Dockerfile) |

**kubevirt-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

**hypershift-oadp-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/main): `216dd62a1caf` → ``

**oadp-operator**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `922c12bc425f` → `d6cee0cc6900`
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `922c12bc425f` → `d6cee0cc6900`
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-legacy-aws**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `922c12bc425f` → `d6cee0cc6900`
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-microsoft-azure**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `922c12bc425f` → `d6cee0cc6900`
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

**velero-plugin-for-gcp**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `922c12bc425f` → `d6cee0cc6900`
  - [`f431584f3cf6`](https://github.com/openshift/velero/commit/f431584f3cf635d31136b0775c5e1c5d452cac3d) UPSTREAM: <drop>: Updating go modules
  - [`d6cee0cc6900`](https://github.com/openshift/velero/commit/d6cee0cc69000ddae2dc2c1fff13888d0c01d4c0) Merge pull request #508 from oadp-rebasebot/rebase-bot-oadp-1.6

## :construction: Wave 4 — Downstream Controllers (0/4)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-non-admin](https://github.com/migtools/oadp-non-admin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-non-admin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-non-admin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-non-admin) | 0/2 | [2026-05-19](https://quay.io/repository/konveyor/oadp-non-admin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-non-admin/blob/oadp-1.6/konflux.Dockerfile) |
| [openshift-velero-plugin](https://github.com/openshift/openshift-velero-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-openshift-velero-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/openshift-velero-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/openshift-velero-plugin) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/openshift-velero-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/openshift-velero-plugin/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-controller-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-controller/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-controller) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-datamover-controller?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-controller/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-vm-file-restore](https://github.com/migtools/oadp-vm-file-restore/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-vm-file-restore-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-vm-file-restore/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-vm-file-restore) | 0/1 | [2026-05-19](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags) [(3/3)](#images-oadp-vm-file-restore) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-vm-file-restore/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-non-admin**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `97d7869ddc37` → `06fa7c0b5b70`
  - [`06fa7c0b5b70`](https://github.com/openshift/oadp-operator/commit/06fa7c0b5b7041e77cc10da6c06cd7bf3ba2ae5a) UPSTREAM: <drop>: Updating go modules (#2211)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

**openshift-velero-plugin**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

**kubevirt-datamover-controller**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

**oadp-vm-file-restore**
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

<a id="images-oadp-vm-file-restore"></a>
- :white_check_mark: [oadp-vm-file-restore](https://quay.io/repository/konveyor/oadp-vm-file-restore?tab=tags): `:oadp-1.6` (2026-05-19)
- :white_check_mark: [oadp-vmfr-access](https://quay.io/repository/konveyor/oadp-vmfr-access?tab=tags): `:oadp-1.6` (2026-05-19)
- :white_check_mark: [oadp-vmfr-access-sshd](https://quay.io/repository/konveyor/oadp-vmfr-access-sshd?tab=tags): `:oadp-1.6` (2026-05-19)

## :construction: Wave 5 — Final Dependents (0/3)

| Component | Upstream | Rebase CI | Rebase | Go | CI | Deps | Quay | Konflux |
| --- | --- | --- | :---: | :---: | :---: | :---: | :---: | :---: |
| [oadp-must-gather](https://github.com/openshift/oadp-must-gather/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-openshift-oadp-must-gather-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-must-gather/tree/rebase-bot-oadp-1.6) | [1.25.7](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/openshift/oadp-must-gather) | 1/3 | [2026-05-19](https://quay.io/repository/konveyor/oadp-must-gather?tab=tags) | [rhel_9_golang_1.25](https://github.com/openshift/oadp-must-gather/blob/oadp-1.6/konflux.Dockerfile) |
| [oadp-cli](https://github.com/migtools/oadp-cli/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-oadp-cli-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/oadp-cli/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/oadp-cli/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/oadp-cli) | 1/4 | [2026-05-19](https://quay.io/repository/konveyor/oadp-cli-binaries?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/oadp-cli/blob/oadp-1.6/konflux.Dockerfile) |
| [kubevirt-datamover-plugin](https://github.com/migtools/kubevirt-datamover-plugin/pulls?q=is%3Apr+(is%3Aopen+OR+is%3Aclosed)+in%3Atitle+%22Merge+https%3A%2F%2Fgithub.com%2F%22) |  | [![oadp-1.6](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-eng-rebasebot-main-migtools-kubevirt-datamover-plugin-oadp-1-6) | [✅](https://github.com/oadp-rebasebot/kubevirt-datamover-plugin/tree/rebase-bot-oadp-1.6) | [1.25.0](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/go.mod) | [✅](https://github.com/openshift/release/tree/master/ci-operator/config/migtools/kubevirt-datamover-plugin) | 0/2 | [2026-05-19](https://quay.io/repository/konveyor/kubevirt-datamover-plugin?tab=tags) | [rhel_9_golang_1.25](https://github.com/migtools/kubevirt-datamover-plugin/blob/oadp-1.6/konflux.Dockerfile) |

**oadp-must-gather**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `97d7869ddc37` → `06fa7c0b5b70`
  - [`06fa7c0b5b70`](https://github.com/openshift/oadp-operator/commit/06fa7c0b5b7041e77cc10da6c06cd7bf3ba2ae5a) UPSTREAM: <drop>: Updating go modules (#2211)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

**oadp-cli**
- :zap: [openshift/oadp-operator](https://github.com/openshift/oadp-operator/tree/oadp-1.6): `97d7869ddc37` → `06fa7c0b5b70`
  - [`06fa7c0b5b70`](https://github.com/openshift/oadp-operator/commit/06fa7c0b5b7041e77cc10da6c06cd7bf3ba2ae5a) UPSTREAM: <drop>: Updating go modules (#2211)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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
- :zap: [migtools/kopia](https://github.com/migtools/kopia/tree/oadp-1.6): `45763479a2d7` → `ca18637542e2`
  - [`ad37d2588ea2`](https://github.com/migtools/kopia/commit/ad37d2588ea2ee33e63f04da325e0d86043a917b) fix: bump google.golang.org/grpc to v1.79.3 to address CVE-2026-33186
  - [`ca18637542e2`](https://github.com/migtools/kopia/commit/ca18637542e2216c0a3a5f36d1f1df1a63950e27) Merge pull request #24 from migtools/cve-grpc-oadp-1.6

**kubevirt-datamover-plugin**
- :zap: [migtools/kubevirt-datamover-controller](https://github.com/migtools/kubevirt-datamover-controller/tree/oadp-1.6): `95582f054e18` → `58c5bb527911`
  - [`58c5bb527911`](https://github.com/migtools/kubevirt-datamover-controller/commit/58c5bb527911f00d9522990828218599b1a50189) [oadp-1.6] feat: support S3-compatible storage providers (s3Url, s3ForcePathStyle, caCert) (#76)
- :zap: [openshift/velero](https://github.com/openshift/velero/tree/oadp-1.6): `1507da80091a` → `d6cee0cc6900`
  - [`5de7f612c6c3`](https://github.com/openshift/velero/commit/5de7f612c6c351c6b0310ba0b3bf2d20d0682cc2) Enlarge the goreleaser timeout to 60m. (#9777)
  - [`ce360b403381`](https://github.com/openshift/velero/commit/ce360b40338146102c684549b9cb26b805a7c973) Use string.Builder to concatenate string in loop.
  - [`5e3cb1eb6846`](https://github.com/openshift/velero/commit/5e3cb1eb6846ef00da77736b4d176d27c464356b) Bump Velero dependencies to latest version.
  - [`949b02030feb`](https://github.com/openshift/velero/commit/949b02030feb78fbea71d21f5f8ecdf4892090c2) Merge pull request #9781 from blackpiglet/jxun/1.18/bump_deps
  - [`47b31926700b`](https://github.com/openshift/velero/commit/47b31926700b86d21e8f31fd7981dac0170f7ef3) Bump k8s library versions to v0.33.11
  - [`bf7666f14262`](https://github.com/openshift/velero/commit/bf7666f142629b005416702070a8338a55374e26) Merge pull request #9786 from blackpiglet/jxun/1.18/bump_k8s_version_to_0.33.11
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

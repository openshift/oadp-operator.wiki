# Latest OADP developments

* [Branch rebase status](https://github.com/oadp-rebasebot/oadp-rebase/wiki)

## Updates on releases and features
* [Releases](https://github.com/openshift/oadp-operator/wiki/Latest-OADP-product-release-updates)
* [Features](https://github.com/openshift/oadp-operator/wiki/Upcoming-Features-and-Designs-to-watch)

## Current CI Status

### Branch: oadp-dev

#### Periodic AWS E2E Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.1 | [![AWS tests OCP 5.1](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-aws-periodic) |
| OCP 5.0 | [![AWS tests OCP 5.0](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-aws-periodic) |
| OCP 4.23 | [![AWS tests OCP 4.23](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.23-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.23-e2e-test-aws-periodic) |
| OCP 4.22 | [![AWS tests OCP 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.22-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.22-e2e-test-aws-periodic) |


#### Periodic AWS E2E Virtualization Tests
| OpenShift Version | Non-KDM VM Tests | KDM VM Tests |
|-------------------|-------------------|--------------|
| OCP 5.1 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.1-virt-nokdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.1-virt-nokdm-e2e-test-aws-periodic) | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.1-virt-kdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.1-virt-kdm-e2e-test-aws-periodic) |
| OCP 5.0 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.0-virt-nokdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.0-virt-nokdm-e2e-test-aws-periodic) | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.0-virt-kdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.0-virt-kdm-e2e-test-aws-periodic) |



#### Periodic AWS E2E Hypershift Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.1 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-hcp-aws-periodic) |
| OCP 5.0 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-hcp-aws-periodic) |
| OCP 4.20 populated | [![HCP Populated tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.20-e2e-test-hcp-external-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.20-e2e-test-hcp-external-aws-periodic) |


#### Periodic AWS E2E OADP CLI Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.1 | [![CLI 5.1 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.1-e2e-test-cli-aws-periodic) |
| OCP 5.0 | [![CLI 5.0 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-5.0-e2e-test-cli-aws-periodic) |
| OCP 4.22 | [![CLI 4.22 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.22-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.22-e2e-test-cli-aws-periodic) |

#### Periodic TLS PQC Readiness Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.22 | [![TLS PQC 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.22-tls-pqc-readiness-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.22-tls-pqc-readiness-periodic) |

#### Periodic TLS 1.3 Adherence Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.22 | [![TLS13 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-dev-4.22-tls13-adherence-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-dev-4.22-tls13-adherence-periodic) |

#### Periodic kubevirt velero plugin tests
| Branch | Test Status |
|--------|-------------|
| main | [![kubevirt-velero-plugin main](https://prow.ci.kubevirt.io/badge.svg?jobs=periodic-kvp-push-nightly-build-main)](https://prow.ci.kubevirt.io/job-history/gs/kubevirt-prow/logs/periodic-kvp-push-nightly-build-main) |

* [kubevirt-velero-plugin test results by test](https://testgrid.k8s.io/kubevirt-velero-plugin-periodics#periodic-kvp-push-nightly-build-main)


---
### Branch: oadp-1.6

#### Periodic AWS E2E Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.0 | [![AWS tests OCP 5.0](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-aws-periodic) |
| OCP 4.23 | [![AWS tests OCP 4.23](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-aws-periodic) |
| OCP 4.22 | [![AWS tests OCP 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-aws-periodic) |


#### Periodic AWS E2E Virtualization Tests
| OpenShift Version | Non-KDM VM Tests | KDM VM Tests |
|-------------------|-------------------|--------------|
| OCP 5.0 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-virt-nokdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-virt-nokdm-e2e-test-aws-periodic) | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-virt-kdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-virt-kdm-e2e-test-aws-periodic) |
| OCP 4.23 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-virt-nokdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-virt-nokdm-e2e-test-aws-periodic) | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-virt-kdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-virt-kdm-e2e-test-aws-periodic) |
| OCP 4.22 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-virt-nokdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-virt-nokdm-e2e-test-aws-periodic) | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-virt-kdm-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-virt-kdm-e2e-test-aws-periodic) |


#### Periodic AWS E2E Hypershift Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.0 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-hcp-aws-periodic) |
| OCP 4.23 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-hcp-aws-periodic) |
| OCP 4.22 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-hcp-aws-periodic) |
| OCP 4.18 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.18-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.18-e2e-test-hcp-aws-periodic) |


#### Periodic AWS E2E OADP CLI Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 5.0 | [![CLI 5.0 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-5.0-e2e-test-cli-aws-periodic) |
| OCP 4.23 | [![CLI 4.23 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-e2e-test-cli-aws-periodic) |
| OCP 4.22 | [![CLI 4.22 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-e2e-test-cli-aws-periodic) |


#### Periodic TLS PQC Readiness Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.23 | [![TLS PQC 4.23](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-tls-pqc-readiness-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-tls-pqc-readiness-periodic) |
| OCP 4.22 | [![TLS PQC 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-tls-pqc-readiness-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-tls-pqc-readiness-periodic) |


#### Periodic TLS 1.3 Adherence Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.23 | [![TLS13 4.23](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-tls13-adherence-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.23-tls13-adherence-periodic) |
| OCP 4.22 | [![TLS13 4.22](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-tls13-adherence-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.6-4.22-tls13-adherence-periodic) |
---
### Branch: oadp-1.5

#### Periodic AWS E2E Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.20 | [![AWS tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-aws-periodic) |
| OCP 4.19 | [![AWS tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-aws-periodic) |

#### Periodic AWS E2E Virtualization Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.20 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-kubevirt-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-kubevirt-aws-periodic) |
| OCP 4.19 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-kubevirt-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-kubevirt-aws-periodic) |

#### Periodic AWS E2E Hypershift Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.20 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-hcp-aws-periodic) |
| OCP 4.19 | [![HCP tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-hcp-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-hcp-aws-periodic) |

#### Periodic AWS E2E OADP CLI Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.19 | [![CLI 4.19 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.19-e2e-test-cli-aws-periodic) |
| OCP 4.20 | [![CLI 4.20 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.5-4.20-e2e-test-cli-aws-periodic) |

---
### Branch: oadp-1.4

#### Periodic AWS E2E Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.18 | [![AWS tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.4-4.18-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.4-4.18-e2e-test-aws-periodic) |

#### Periodic AWS E2E Virtualization Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.16 | [![VM tests](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.4-4.16-e2e-test-kubevirt-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.4-4.16-e2e-test-kubevirt-aws-periodic) |

#### Periodic AWS E2E OADP CLI Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.18 | [![CLI 4.18 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.4-4.18-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.4-4.18-e2e-test-cli-aws-periodic) |

---
### Branch: oadp-1.3

#### Periodic AWS E2E Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.14 | [![AWS builds](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.3-4.14-e2e-test-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.3-4.14-e2e-test-aws-periodic) |

#### Periodic AWS E2E OADP CLI Tests
| OpenShift Version | Test Status |
|-------------------|-------------|
| OCP 4.14 | [![CLI 4.14 AWS](https://prow.ci.openshift.org/badge.svg?jobs=periodic-ci-openshift-oadp-operator-oadp-1.3-4.14-e2e-test-cli-aws-periodic)](https://prow.ci.openshift.org/job-history/gs/origin-ci-test/logs/periodic-ci-openshift-oadp-operator-oadp-1.3-4.14-e2e-test-cli-aws-periodic) |

---
## Known Issues
* n/a

## Rebase Status
* [OADP Rebase Repository](https://github.com/oadp-rebasebot/oadp-rebase)
* [OADP-1.6](https://github.com/openshift/oadp-operator/wiki/Rebase-status-%E2%80%90-oadp%E2%80%901.6)
* [Release Sources OADP-1.6](https://github.com/openshift/oadp-operator/wiki/OADP-1.6-Release-Source-Status)

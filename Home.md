# Latest OADP developments

## Updates on releases and features: 
* [Releases](https://github.com/openshift/oadp-operator/wiki/Latest-OADP-product-release-updates)
* [Features](https://github.com/openshift/oadp-operator/wiki/Upcoming-Features-and-Designs-to-watch)

## Current CI Status 
* oadp-dev ([RED](https://github.com/openshift/oadp-operator?tab=readme-ov-file#-oadp-operator-))
* oadp-1.5 ([GREEN](https://github.com/openshift/oadp-operator/tree/oadp-1.5?tab=readme-ov-file#-oadp-operator-))

11/11/2025:  The oadp prow based CI has been been failing and flaky on branch: oadp-dev for several weeks.

Known Issues:
 * In Progress: Kopia backups failing due to:
   * https://github.com/vmware-tanzu/velero/pull/9407
   * https://github.com/vmware-tanzu/velero/issues/9400
 * RESOLVED: Mongo DB based apps failing too often.  Fixed By: https://github.com/openshift/oadp-operator/pull/2013



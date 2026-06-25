# OADP Release Manager Duties

## Step 1
* bump the release version
* e.g. 
  *  https://github.com/openshift-eng/ocp-build-data/pull/11526  
  * https://github.com/openshift/oadp-operator/pull/2253  
* wait for merge and new builds
  * check art and konflux builds
    * art-build-history-art-build-history
    * https://konflux-ui.apps.<snip>.com/ns/art-oadp-tenant/applications/oadp-1-3


## Step 2
 * scan new FBC w/ oadp-release-info
   * ./OADP_BUILDS/oadp-release --fbc quay.io/redhat-user-workloads/ocp-art-tenant/art-fbc:oadp-operator-fb<snip> all
   * git push results 
   * start fixing CVE's. anything available given the current golang version.

Agenda, Minutes & Recordings for Antrea Community Meetings

# December 4, 2019

## Minutes

* Objectives of the community meetings
  - a mix between a developer meeting and a release management meeting
    - discuss issues, review proposals and brainstorm new ideas
    - releases are correctly planned and on track (if not re-assign issues appropriately)
  - in the future, may become a "user meeting" as well to discuss users' needs and pain-points
* Architecture walkthrough by Jianjun: Antrea components & traffic walk
  - see [architecture document](https://github.com/vmware-tanzu/antrea/blob/master/docs/architecture.md)
  - L2 broadcast traffic never leaves the Node, local OVS switch replies to ARP requests for remote gateways
* Upcoming documentation on OVS pipeline & network policy computation (with detailed examples)
  - can do deep dives at the meeting when docs are available
* Release management
  - we will use Github milestones to track releases and tag issues appropriately (Jira has no free plan)
  - bug fix releases:
    - we released v0.1.1 last week to fix Kind support on Linux
    - no outstanding bugs urgently require a new bug fix release - network policy patches may be hard to cherry-pick into the release branch (conflicts)
* Release plan for v0.2.0
  - we need to be able to run conformance tests (network e2e tests) and network policy tests
    - adding support for "named port" for network policies is not trivial (code re-org required) so should be a stretch goal for v0.2; some network policy tests will fail without it
  - CLI framework with some basic debugging commands
  - **target date is December 18th**
* Running conformance tests / network policy tests as part of CI
  - Run the full suite to qualify releases; ideally should be automated
  - Run a smaller subset for every PR - it seems that running the entire network policy test suite takes 1+ hour
* Review of open issues
  - [#119](https://github.com/vmware-tanzu/antrea/issues/119) AI: update documentation to state that old CNI must be deleted & Pods rescheduled when deploying Antrea 
  - Kind support is currently broken on macOS, no solution to fix it at the moment

## Recording
[Antrea Community Meeting 12/04/2019](https://www.youtube.com/watch?v=dHabXPM-J_k)
Agenda, Minutes & Recordings for Antrea Community Meetings

# December 11, 2019

## Minutes

* Walkthrough of the OVS pipeline by Antonin using the contents of PR [#206](https://github.com/vmware-tanzu/antrea/pull/206)
  - some ongoing changes, PR will need to be updated
  - PR [#200](https://github.com/vmware-tanzu/antrea/pull/200) adds ARP spoof check for gw interface - even though we probably have other problems if an attacker is able to do that
  - the policy tables (ingress & egress) use conntrack to accept all established connections regardless of current network policies
    - this means that established connections cannot be broken by updating network policies. Is this the desired behavior? Policy updates can be "bypassed" by keeping a TCP connection open.
    - other CNIs have this same issue, but maybe we can do better by checking policies for every packet with no loss of performance thanks to OVS
    - connection tracking ensures that "reverse" traffic for a authorized connection does not get dropped, regardless of the Pod's ingress policy rules; may be hard to remove the flow for established connections
  - we probably do not need add `ip` to all flows
* Status of v0.2.0 release: https://github.com/vmware-tanzu/antrea/milestone/1
  - support for except field for network policies has been merged in
  - new issue we may want to address for release: [#197](https://github.com/vmware-tanzu/antrea/issues/197); causing some community network policy tests to fail
  - need to review CLI PR [#208](https://github.com/vmware-tanzu/antrea/pull/208)
* How do we simplify log collection for bug reports / support requests?
  - let's define what we want to collect, then worry about how we can collect it automatically
    - Antrea logs, kube-apiserver logs, kubelet logs, kube-proxy logs / config maps
    - make sure we do not expose secret / sensitive information
    - OVS logs, OVS flows, iptables rules
    - which container runtime is used
    - we can collaboratively build a list in issue [#11](https://github.com/vmware-tanzu/antrea/issues/11) before next meeting
* How to separate user-facing documentation / dev-facing documentation? Which tools are we planning to use to structure the documentation?
    - Cody will look into it
    - Keep everything on Github, documentation should be versioned
    - Read The Docs / Jekyll?
* Last meeting before the holidays will be next Wednesday (12/18) - finalize v0.2.0 release

## Recording
[Antrea Community Meeting 12/11/2019](https://www.youtube.com/watch?v=wxHq-lcw8DE)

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
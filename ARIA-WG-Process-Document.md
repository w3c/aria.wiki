# Changes to the ARIA spec

## Issues
1. An issue is made on the ARIA repository
2. New issues are "triaged" at the next ARIA meeting. During triage, the following happens:
   - A release tag is added for purposes of prioritizing whether the issue is resolved in the current release of ARIA or a subsequent release.
   - WG members are assigned to the issue if appropriate.
   - If the issue clearly needs group discussion, the "agenda" tag is added to the issue in order for the issue to be scheduled for discussion at a later meeting.
3. WG members can add the "agenda" tag to any issue they feel needs more discussion in order to reach consensus.
4. After the issue is discussed in a meeting, a WG member should be assigned to summarize the conclusion of the discussion in the issue and open a PR with relevant changes.

## The life of a PR

### Normative Changes
1. A PR that includes changes to the normative text of a specification should reference it's "tracking issue". The "tracking issue" contains a kind of check list for all the changes that must happen else where (in CORE-AAM, browsers, or the APG) in order for the change to be considered ready for publication.
   - The checklist is added automatically to new issues that are created with the "feature request" template.
   - If the checklist is not already in the issue, you can copy it into the issue description from below.
2. Newly opend PRs are "triaged" at the next ARIA meeting. At triage, it is decide:
   - Who should review the PR
   - If the PR needs extra discussion by the whole working group, the "agenda" tag can be added.
3. A PR needs three approving PRs to be merged

### Editorial Changes
1. A PR with only editorial changes MUST have "Editorial: " at the beginning of the PR's title.
2. An editorial change PR needs one approving review to be merged.

#### Merging Commits

There are three important branches in the ARIA repository:
1. **main**: All new PRs should be open against the main branch. This branch contains all changes that have been consensused upon by the working group.
2. **stable**: Once a normative change has implementations in all browsers, the merge commit with that change will be applied to this branch. The stable branch can, in theory, be released as a new version of the ARIA spec at any moment.
3. The next release branches, such as **1.2**: The release branch is a snapshot of stable. There should be no changes to the release except for the removing of "at risk" changes to the spec.

After a RP has the appropriate number of reviews:
1. An editor should merge the PR into `main`.
2. If the changes in the PR are editorial, then the editor should also cherry pick the merge from the `main` branch and add it to the `stable` branch.
3. If the changes in the PR are normative, then the editor should add the "waiting for implementations" to the tracking issue.
   - The issue should be kept open until any changes in the PR, OR any related changes in CORE-AAM, have been implemented in all browsers.
   - Once all changes have all been implemented, the tag "waiting for implementations" should be removed and the issue can be closed.

## Normative Change Checklist

The "tracking list" list a kind of "to do list" for all the changes that must happen else where (in CORE-AAM, browsers, or the APG) in order for a change to be considered ready for publication. If you opening a PR with a change to the normative text of the ARIA specification, you must make sure the following tracking list is included in the description of the corresponding tracking issue. 

You can add "n/a" to all items that do not apply to this change (for example, if there is no change to CORE-AAM, the CORE-AAM item should look like: `* Core AAM PR: n/a`)

```
# PR tracking

* ARIA PR:
   * Editor's Draft commit:
   * Working Draft commit:
* Core AAM PR:
* AccName PR:
* APG PR:

# Implementation tracking (for feature tracking, leave as is when submitting)

* WPT test:
* Implementations (link to issue or when done, link to commit):
   * WebKit: [ISSUE]()
   * Gecko: [ISSUE]()
   * Blink: [ISSUE]()
```
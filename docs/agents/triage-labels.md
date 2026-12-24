# Triage Labels

The skills speak in terms of five canonical triage roles. This file maps those roles to the actual label strings and Jira statuses used in this repo's issue tracker.

| Label in mattpocock/skills | Label in our tracker | Jira status | Meaning                                  |
| -------------------------- | -------------------- | ----------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | `Todo`      | Maintainer needs to evaluate this issue  |
| `needs-info`               | `needs-info`         | `Blocked`   | Waiting on reporter for more information |
| `ready-for-agent`          | `ready-for-agent`    | `Todo`      | Fully specified, ready for an AFK agent  |
| `ready-for-human`          | `ready-for-human`    | `Todo`      | Requires human implementation            |
| `wontfix`                  | `wontfix`            | `Closed`    | Will not be actioned                     |

When a skill mentions a role (e.g. "apply the AFK-ready triage label"), apply the corresponding label string in Jira's `labels` field and set the matching Jira status.

Once work starts on a `ready-for-agent` or `ready-for-human` subtask, move it through the normal execution statuses (`In progress` -> `Review` -> `QA` -> `Done`, or `Blocked` if stuck). No additional triage labels are needed during execution.

Edit the "Label in our tracker" or "Jira status" columns to match whatever vocabulary you actually use.

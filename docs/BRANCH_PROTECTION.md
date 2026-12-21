# Official main branch protection policy

Intended GitHub setting for the official repository, subject to configuration and verification by the administrator. The document itself does not enforce GitHub branch protection.

| Control | Intended configuration |
| --- | --- |
| Target branch | main |
| Routine changes | Pull requests, not direct pushes by contributors |
| Reviews | At least one non-author authorized approval |
| Stale reviews | Dismiss when reviewable changes are pushed |
| Conversations | Resolve before merging |
| Force pushes | Not allowed |
| Branch deletion | Not allowed |
| Required status checks | Enable only after a verified CI workflow exists |
| Code owner review | Introduce mandatory code-owner review when adequate reviewer coverage exists |
| Administrator bypass | Keep tightly limited; temporary initial exception may be needed while there is only one authorized reviewer |

## Verification

The repository administrator should check the active GitHub branch protection rule/ruleset for main and verify that direct non-admin changes are blocked, review requirements apply, and force-push/deletion options are disabled. Record effective settings and exceptions when confirmed. Add CI checks after implementation, then review the temporary admin exception when independent maintainers are appointed.

Never add a contributor as collaborator merely to permit a PR. Forks and pull requests allow open participation while keeping official acceptance controlled.

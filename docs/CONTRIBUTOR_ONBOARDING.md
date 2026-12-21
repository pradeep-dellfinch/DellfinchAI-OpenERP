# Contributor onboarding

Welcome to Dellfinch AI Open ERP. No invitation or write access is required to propose contributions to this public repository.

## Choose a contribution

- Developer: implement a reviewed issue after the architecture is accepted.
- Designer: draft original, accessible screens and workflow diagrams.
- Tester: propose test cases, synthetic scenarios and regression coverage.
- Accountant, pharmacist, clinician or industry specialist: identify requirements, evidence and open decisions; do not publish confidential records.
- Writer/learner: improve English documentation and training materials, identify inconsistent naming or confusing instructions.

Start with issues labelled **good first issue** when available. Read existing work before claiming a task and wait for maintainer scope agreement.

## Fork, clone and work

1. Sign in to GitHub and visit [the official repository](https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP).
2. Select Fork to create your own public fork.
3. Clone your own fork, substituting your actual GitHub username:

```bash
git clone https://github.com/YOUR-USERNAME/DellfinchAI-OpenERP.git
cd DellfinchAI-OpenERP
git remote add upstream https://github.com/pradeep-dellfinch/DellfinchAI-OpenERP.git
git fetch upstream
git switch -c docs/your-topic upstream/main
```

4. Make scoped changes, read AGENTS.md and check the actual diff. Run checks appropriate to the approved module.
5. Commit selected changed files and push your branch to your fork:

```bash
git status
git add path/to/changed-file.md
git commit -m "docs: improve contributor onboarding"
git push -u origin docs/your-topic
```

6. On GitHub, create a pull request from your fork branch into the original repository's main branch. Describe the issue, changes, evidence and limitations.
7. Address reviewer comments. Wait for authorized maintainer acceptance.

Do not push to upstream main, upload secrets or copy customer/patient data. There is currently no approved production stack or application build procedure; training participants should not assume an unapproved prototype is the official application.

# Repository template

This template provides shared repository structure, community templates, and automation for new Talentear repositories and specialized templates.

## Set up a new repository

- Replace this README with a description of the project.
- Replace the contents of [GOALS.md](GOALS.md) with the project's goals. See [Project goals](#project-goals) for what to include.
- Document the project's technical workflow in [DEVELOPMENT.md](DEVELOPMENT.md).
- Keep the shared instructions in [AGENTS.md](AGENTS.md). Add project or directory instructions as needed.
- If the repository is in private development, add `This repository uses the private development policy.` at the end of the `Private development policy` section in [AGENTS.md](AGENTS.md).

## Project goals

Use `GOALS.md` to document what the project is trying to achieve. Include the following information where it applies.

- Project purpose.
- Desired outcomes and how to tell when they have been achieved.
- Scope and non-goals.
- Technical and operational constraints.
- Security, reliability, and recovery expectations supported by the source material.
- Known unknowns and decisions that still require human input.

Keep goals focused on outcomes. Keep implementation procedures, reusable prompts, and progress updates in their own documents. State capabilities, deadlines, guarantees, and requirements only when the source material supports them.

## Repository metadata

Configure the repository overview as follows.

- Summarize the repository's purpose in "Description".
- Add relevant tags under "Topics".
- Under "Include in the home page", enable the sections the repository uses.

## Manual repository settings

Apply the following settings in each repository.

- General > Features:
    - Disable "Wikis".
    - Enable "Discussions".
    - Disable "Projects".
- General > Pull Requests:
    - Disable "Allow merge commits".
    - Under "Allow squash merging", set "Default commit message" to "Pull request title".
    - Disable "Allow rebase merging".
    - Enable "Automatically delete head branches".
- General > Issues:
    - Disable "Auto-close issues with merged linked pull requests".
- Rulesets > Rulesets: Create three rulesets with status "Active" and leave the "Bypass list" empty (unless explicitly noted).
    - "Tags" ruleset:
        - Targeting criteria: "Include all tags".
        - Rules:
            - Restrict updates.
            - Restrict deletions.
            - Require linear history.
            - Block force pushes.
    - "Tag creation" ruleset:
        - Bypass list: Release automation account (or dedicated release maintainer role if automation isn't set up).
        - Targeting criteria: "Include all tags".
        - Rules:
            - Restrict creations.
    - "Default branch" ruleset:
        - Targeting criteria: "Include default branch".
        - Rules:
            - Restrict deletions.
            - Require linear history.
            - Block force pushes.
            - Require a pull request before merging:
                - Required approvals: At least 1 approval from a reviewer with write access.
                - Dismiss stale pull request approvals when new commits are pushed.
                - Require conversation resolution before merging.
                - Allowed merge methods: "Squash".
            - Require status checks to pass:
                - Require branches to be up to date before merging.
                - Require the `PR Title` and `Repository checks` jobs from the `Check` workflow. Add each repository's other required checks once they are stable and consistently available.

- Advanced Security > Dependabot:
    - Enable "Dependency graph" and "Automatic dependency submission".
    - Enable "Dependabot alerts".
    - Enable "Malware alerts".
    - Enable "Dependabot security updates".
    - Enable "Grouped security updates".

Review and update required status checks whenever workflow check names or CI structure change.

### For public repositories only

- Advanced Security:
    - Enable "Private vulnerability reporting".

### For private repositories only

- Secrets and variables > Actions:
    - Configure required secrets at the repository level if they are unavailable through the organization.

### Automated release commits

If release automation needs to push commits directly to the default branch, keep the pull request requirement enabled and add only the dedicated release GitHub App to the "Default branch" ruleset's bypass list with "Always allow".

### Why these defaults

- Squash merges use the pull request title for a single commit. Use Conventional Commits for the pull request title to keep the history easy to scan.
- Requiring PR branches to be up to date ensures the required CI checks cover the changes against the latest default branch before merge. CD can then focus on release and deployment without repeating those checks.
- Restricting tag updates and deletions reduces supply-chain and traceability risks for released versions.
- Wikis are disabled by default because they are rarely used. Enable this feature only if your repository specifically requires it.

### Notifications

To receive notifications for new issues, pull requests, and discussions, select "All Activity" in the "Watch" menu.

### Discussion categories

Keep the following default GitHub Discussion categories to use the [organization's discussion forms](https://github.com/talentear-hq/.github/tree/main/.github/DISCUSSION_TEMPLATE).

- General
- Ideas
- Q&A
- Show and tell

## Contributing

Follow the [Talentear contribution guide](https://github.com/talentear-hq/.github/blob/main/CONTRIBUTING.md) for the organization workflow.

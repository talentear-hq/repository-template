# Repository template

Generic baseline for new repositories and specialized templates (backend, frontend, microservices, and similar).

## Purpose

This repository provides a common starting point for:

- Repository structure.
- Community templates.
- Baseline automations.

After creating a new repository from this template, replace this document with project-specific documentation.

## Repository metadata

Configure the following metadata in the repository overview:

- Description: Provide a brief summary of the repository's purpose.
- Topics: Add relevant tags to improve discoverability.
- Include in the home page: Enable only the sections that the repository actively uses.

## Manual repository settings

Some settings are inherited from organization defaults, but the following must still be configured manually in each repository.

- General > Features:
    - Disable "Wikis".
    - Enable "Discussions".
    - Disable "Projects".
- General > Pull Requests:
    - Disable "Allow merge commits".
    - Inside "Allow squash merging", set "Default commit message" to "Pull request title".
    - Disable "Allow rebase merging".
    - Enable "Automatically delete head branches".
- General > Issues:
    - Disable "Auto-close issues with merged linked pull requests".
- Advanced Security > Dependabot:
    - Enable "Dependency graph" and "Automatic dependency submission".
    - Enable "Dependabot malware alerts".
    - Enable "Dependabot security updates".
    - Enable "Grouped security updates".
- Rules > Rulesets: Create three rulesets with status "Active" and leave the "Bypass list" empty (unless explicitly noted).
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
            - Require a pull request before merging:
                - Required approvals: At least 1 approval from a reviewer with write access.
                - Dismiss stale pull request approvals when new commits are pushed.
                - Require conversation resolution before merging.
                - Allowed merge methods: "Squash".
            - Block force pushes.

**For public repositories only:**

- Advanced Security:
    - Enable "Private vulnerability reporting".

**For private repositories only:**

- Secrets and variables > Actions:
    - Organization secrets are not available to private repositories. Configure required secrets at the repository level.

### Required status checks

Required status checks are mandatory for repositories that have CI.

Configure required status checks after CI checks are stable and consistently available, which is usually not at repository creation time.

Review and update required status checks whenever workflow check names or CI structure change.

### Why these defaults

- Squash-only merges keep one semantic commit per pull request, which reduces noise and keeps history easy to scan. This simplifies conventional commits because commit messages inside the branch do not matter; only the pull request title must be semantic.
- Restricting tag updates and deletions reduces supply-chain and traceability risks for released versions.
- Wikis are disabled by default because they are rarely used. Enable this feature only if your repository specifically requires it.

### Notifications

If repository maintainers want notifications for new issues, pull requests, and discussions, they must subscribe to repository activity via Watch > All Activity.

### Discussion categories

To use discussion category forms defined in [organization-wide templates](https://github.com/talentear-hq/.github/tree/main/.github/DISCUSSION_TEMPLATE), the target repository must have matching discussion categories.

Create or validate these categories manually in the Discussions settings:

- General
- Feature request
- Question
- Show and tell

The form file name must match the category slug. If the names or slugs differ, the form will not apply to that category.

## Contributing

This repository includes a `CONTRIBUTING.md` template intended for project repositories.

It builds upon the organizational contribution policy and extends it with technical guidelines specific to each project.

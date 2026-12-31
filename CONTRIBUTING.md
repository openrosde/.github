# Contributing to OpenRoSDE

Thank you for your interest in contributing to OpenRoSDE!
This guide applies to every repository of [https://github.com/openrosde](https://github.com/openrosde) that has no contributing guide of its own.

## 📖 Where to Start

- Read the `CONTRIBUTING.md` of the repository you contribute to, which takes precedence over this file.
- Read the `AGENTS.md` of that repository, which holds its conventions, for people and AI agents alike.
- Read the contributing guide of the core, [https://github.com/openrosde/openrosde/blob/dev/CONTRIBUTING.md](https://github.com/openrosde/openrosde/blob/dev/CONTRIBUTING.md), which also describes how the core is released and how to add a new robot platform.
- Browse the documentation at [https://openrosde.org/](https://openrosde.org/), starting with [https://openrosde.org/docs/project/contributing](https://openrosde.org/docs/project/contributing).

## 🔄 Shared Workflow

<!-- shared-workflow:start -->

This workflow is the same in every repository of OpenRoSDE.
This copy is complete, and it goes with the [Shared Conventions](https://github.com/openrosde/openrosde/blob/dev/AGENTS.md#shared-conventions) that the `AGENTS.md` of every repository carries, for people and AI agents alike.
Its source is `CONTRIBUTING.md` of `openrosde/openrosde`, at https://github.com/openrosde/openrosde/blob/dev/CONTRIBUTING.md.
The maintainers update every copy at once from that source, so propose a change there, and never edit a copy.
Another section of this file, or the guide of a repository, can add to this workflow or name an exception, and then wins.

### Branch Flow

- `main` and `dev` are the two permanent branches of every repository, both protected and never deleted.
- `main` is the default branch, and holds only what is released or published, such as the releases of the core or the website.
- `dev` is the principal working branch, where every change lands first, through a pull request.
- Choose `dev` as the target of the pull request of a change, since the web form of GitHub proposes `main`.
- A change reaches `main` or `dev` only through a pull request, and nobody pushes to either branch directly, including the maintainers, whose accounts GitHub does not stop.
- In the core, a platform, a device, or an adapter, `dev` reaches `main` at a release, as Releases of `CONTRIBUTING.md` of the core describes.
- In a repository that makes no versioned release, such as the website, `dev` reaches `main` through a pull request that a maintainer asks for.
- Every other branch holds a single change, and is deleted after its merge.
- A branch for a change is named `<type>/<description>` after the type of a [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/), with a lowercase, hyphenated description that opens with an imperative verb, as [Conventional Branch](https://conventionalbranch.org/) does, such as `feat/add-extension-parts`, `fix/allow-anonymous-pull`, or `docs/update-readme`.
- A release branch is named `release/vX.Y.Z`, the one name without a verb.
- Start a branch from the latest `dev`, and open its pull request into `dev`.
- A change that builds on another one still in review branches from it, and its pull request targets that branch until it is merged.

### Commit Review

- Write a commit message as a Conventional Commit, `type: subject` or `type(scope): subject`, with one of the types `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, or `revert`, and an imperative, lowercase subject with no final period.
- Keep one logical change per commit.
- Review every change before committing it, and let an AI agent stage, commit, or push only after a person has reviewed the diff and approved it, or has asked for unattended work.
- Close a commit written by an AI agent with a `Co-authored-by` trailer that names the agent and its model.
- Review the pull request of unattended work as a diff that nobody has read yet.

### Pull Requests

- Open an issue before starting work that is not trivial, so that the maintainers can give early feedback.
- Title a pull request as a Conventional Commit, such as `feat: add the setups of extensions`.
- Describe a pull request with the sections below, leaving out those that do not apply:
  1. Summary, one paragraph on what changes and why.
  2. Changes, a list of the notable changes of files or behavior.
  3. Testing, the commands run and the platforms verified.
  4. Related, the issues it closes or refers to, as `Closes #N` and `Refs #N`, or `None`.
  5. Changelog, the subsection of `CHANGELOG.md` and the line added there, or `None` in a repository that keeps no `CHANGELOG.md`.
- Merge with a merge commit and no squash, so that the history of the branch lands on `dev`.
- Delete the branch of a change after its merge, and never `dev`.

### Issues & Labels

- Title an issue with a plain descriptive sentence, never in the format of a commit, since an issue describes a problem or a request and a commit describes a change.
- Title an issue `Gripper does not respond on UR5e realworld bringup`, for example, rather than `fix(ur5e): gripper does not respond`.
- Describe an issue with the sections below, leaving out those that do not apply:
  1. Context, what happens today and why it matters.
  2. Decisions, the questions that someone has to answer before the work can end, each with its answer once it has one.
  3. Tasks, a list of the steps of the work.
  4. Outcome, what holds once the issue is closed.
  5. Related, the issues, the pull requests, and the pages that it refers to.
- Report an issue of a platform or a device in its own repository, and an issue of the scripts, the images, or the CI in the core.
- Categorize an issue with the labels of the repository rather than a prefix in its title, such as `bug`, `enhancement`, `documentation`, `question`, and `good first issue`.
- Refer to an issue from the section Related of a pull request, with `Closes #N` for one that it resolves and `Refs #N` to link one without closing it.
- Close an issue by hand once its pull request is merged into `dev`, since GitHub closes it by itself only from a pull request into the default branch, `main`.

### GitHub Texts

- Write every title, description, and comment of an issue, a pull request, or a milestone in the [Writing Style](https://github.com/openrosde/openrosde/blob/dev/AGENTS.md#writing-style) of the [Shared Conventions](https://github.com/openrosde/openrosde/blob/dev/AGENTS.md#shared-conventions).
- Use backticks for code, such as a file name, a command, an environment variable, a function, a ROS package, or a path, and never single quotes, which stay for the comments of Bash scripts and launch files.
- Use no semicolon, en dash, or em dash, and write a comma, a colon, parentheses, or a new sentence instead.

### Epic Milestones

- Name a milestone as a long-lived epic, with a descriptive title that opens with a verb, such as `Port OpenRoSDE to ROS 2 on Ubuntu 26.04 LTS`, and never after the version of a release.
- Link an issue, a pull request, or a release to the epic milestone that contains its work, where one exists, and leave the creation of a milestone to the maintainers.
- Describe a milestone with the sections Purpose, Scope, Decisions, Goals, Outcome, Releases, and Related, leaving out those that do not apply.
- Keep a milestone open until its epic is complete, whatever releases come out meanwhile.

### Changelog & Versions

- Keep `CHANGELOG.md`, in a repository that has one, in the format of [Keep a Changelog 2.0.0](https://keepachangelog.com/en/2.0.0/), and version releases with [Semantic Versioning](https://semver.org/).
- Keep a section `## [Unreleased]` at the top of `CHANGELOG.md`, with the subsections `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, and `Security`, each one at most once in a version and with no emoji, leaving out the empty ones.
- Add one line per pull request to the matching subsection of `[Unreleased]`, with the number of the pull request, such as `- Add the setups of extensions (#23).`.
- Open the line of a change that breaks something with `**Breaking:**`.
- Rename `[Unreleased]` to `[X.Y.Z] - YYYY-MM-DD` at a release, open an empty `[Unreleased]` above it, and update the links at the bottom of the file, where each version points to its exact changes.
- Raise the first number of the core for a really big release or a change that breaks its extensions, the second for new features, and the third for fixes.
- Give a platform or a device the first two numbers of the core that it was tested with, so that `v4.1.3` of a robot was tested with the core `v4.1`, and keep the third number for its own fixes and small additions.
- Give an adapter of OpenRoIS the first two numbers of the OpenRoIS packages that it was tested with, since it belongs to that family by its name.
- Release a platform, a device, or an adapter once it is ready and tested, since a new version of the core forces no release of the others, and skip the versions that it was never tested with.
- Mark a version that may still change with `-alpha.1`, one that is complete but not proven on the real robot with `-beta.1`, and, where it helps, one that is final unless a last problem shows up with `-rc.1`, counting from 1.
- Keep `-dev` and `-pre` for temporary work, and never release under them.
- Write a version with a small `v` wherever people read it, as in `v1.2.0` for a tag, the title of a release, the documentation, and a message, and as the bare number in `CHANGELOG.md` and in the file of a package.
- Title a release with its tag alone, copy its text from its section in `CHANGELOG.md`, and mark a release that carries a stage as a pre-release.
- Never rename, move, or delete a tag, since links, packages, and downloads point to it.
- Leave history to the commits and the pull requests in a repository without a `CHANGELOG.md`.

<!-- shared-workflow:end -->

## 🔒 Security & Conduct

Report a security vulnerability privately, with **Report a vulnerability** in the **Security** tab of the repository, as [`SECURITY.md`](SECURITY.md) describes.
Everyone who takes part in the project follows the [Code of Conduct](CODE_OF_CONDUCT.md).

## ⚖️ License of Contributions

The repositories of OpenRoSDE are licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), unless their `LICENSE` says otherwise.
Unless you state otherwise, a contribution you submit is licensed under the same terms, as section 5 of the license provides.

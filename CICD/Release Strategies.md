A release strategy decides which event sends a change to each environment. For one service that releases often, build once on `main` and promote that image. For libraries, or releases that are grouped or scheduled, use a two-phase release.

An MR is a merge request (a pull request on GitHub).

| Strategy | Dev and staging run | Production is released by | Same image in every environment |
| --- | --- | --- | --- |
| [[#Deploy from each MR]] | An unmerged feature branch | Merging the MR | No, usually rebuilt after the merge |
| [[#Environment branches]] | The `dev` and `staging` branches | Merging `staging` into `prod` | Only with fast-forward merges |
| [[#Two-phase release]] | The bot's release MR | Merging the release MR | Yes, if the merge reuses the image |
| [[#Build once on main]] | The latest `main` | Approving the production job | Yes |

## Deploy from each MR
Each feature MR can deploy to dev and staging. Merging it to `main` allows the production deploy.

**Pros**
- You see a change in a real environment before it is merged.
- One MR takes a change all the way, so there is little process to learn.
- `main` stays close to what production runs.

**Cons**
- Two open MRs overwrite each other in staging.
- Staging tests a branch that may be behind `main`. Production then gets a combination that nobody tested.
- Code that nobody has reviewed runs with deploy credentials.

**Use it when** the team is small and few MRs are open at once. A temporary environment for each MR removes the first problem, but is more to run.

## Environment branches
There is one long-lived branch per environment. Feature MRs target `dev`, `staging` accepts merges only from `dev`, and `prod` only from `staging`. A push to a branch deploys to its environment.

**Pros**
- The branch shows what each environment should be running.
- Branch protection gives each environment its own approvers, with no extra tools.
- Only merged code is deployed, so MRs do not fight over staging.
- Every change goes through dev and staging before production.

**Cons**
- **Promotion is all or nothing.** If one change in `dev` is not ready, everything merged after it waits too.
- **Each branch usually builds its own image**, so production does not run the image that staging tested.
- **Branches drift apart.** A fix made directly on `prod` is missing from `dev` and `staging` until someone merges it back. Until then they test code that differs from production.
- **Squash merges between the branches cause conflicts.** Git no longer sees that the commits are shared, so the second promotion conflicts even if nobody else changed the file.
- There is no version number or changelog unless you add one.

**Use it when** each environment needs its own approvers and releases are infrequent.

**Fast-forward merges fix most of this.** A fast-forward moves the branch to an existing commit and creates no new one. All three branches then hold the same commit, so you can build once in `dev`, tag the image with the commit SHA, and deploy that image from `staging` and `prod`. A fix made directly on `prod` makes the next promotion fail, so drift cannot go unnoticed. GitLab has a fast-forward setting for MRs. GitHub's merge button always creates new commits, so there you need to push the branch from a job.

## Two-phase release
Merging and releasing are separate steps:

```mermaid
flowchart LR
    mr1[User MR + changeset] --> main[main]
    mr2[User MR + changeset] --> main
    main --> bot[Release MR, by a bot]
    bot --> lower[Build, deploy to dev and staging]
    lower --> merge[Merge the release MR]
    merge --> prod[Deploy the same image to production]
```

1. User MRs only build and test. A change that needs a release includes a changeset, a small file with the change size and a line for the changelog.
2. A bot collects the changesets on `main` into one release MR, which raises the version and updates the changelog.
3. The release MR builds the image and deploys it to dev and staging. Merging it releases to production.

A changeset, in the format of the [Changesets](https://github.com/changesets/changesets) tool:
```md
---
"orders": minor
---

Add a currency field to orders
```

With this and a `patch` changeset waiting, version `1.3.2` becomes `1.4.0`. The largest change wins, and both lines go in the changelog. In CI, `npx changeset status --since=main` fails an MR that has no changeset. `release-please` is similar, but reads commit messages in place of changeset files.

**Pros**
- Only one MR deploys, and it contains only reviewed code.
- Several changes can ship as one version with one changelog.
- The author states the size of the change while it is fresh, and reviewers can question it.
- Every production release has a version to refer to and roll back to.

**Cons**
- A problem that only shows in a real environment is found after the merge to `main`.
- `main` can hold unreleased work. An urgent fix ships all of it, unless you branch from the last release.
- Every release needs a second MR and a bot to maintain.
- Patch, minor and major say little for a service, because nobody chooses which version to install.

**Use it when** you publish libraries, keep several packages in one repo, or need sign-off on each release.

## Build once on main
User MRs only build and test. A merge to `main` builds one image, deploys it to dev, then staging, and waits for approval before production.

**Pros**
- Production runs exactly the image that staging tested.
- There is one long-lived branch, one MR per change and no bot.
- Releases are small, so a failure is quick to trace.

**Cons**
- As with two-phase, problems in a real environment are found after the merge.
- `main` must always be fit to release. Unfinished work has to be hidden behind a feature flag (a setting that turns code on or off).
- A broken change in staging blocks the changes behind it until it is fixed or reverted.
- There is no changelog unless you add one.

**Use it when** you run a service that releases often and has tests you trust.

## Environment branches or two-phase
Both deploy only merged code and release it in groups. They differ in what moves between environments:

| | Environment branches | Two-phase |
| --- | --- | --- |
| What is promoted | A branch, by merging | A version, by redeploying its image |
| Long-lived branches | Three | One |
| MRs to release a change | Three: into `dev`, `staging` and `prod` | Two: the change and the release |
| Knowing what is in production | Read the `prod` branch | Read the version number |
| Extra tools | None | A bot |

Most teams that outgrow environment branches want one image everywhere and no drift. Building once on `main` gives both, with less process than two-phase.

## Rules for every strategy
- **Build once, and deploy that image everywhere.** A rebuild can pick up a newer base image or dependency.
- **Never overwrite a tag.** If the release MR changes while staging is being tested, the new build needs a new tag, such as the commit SHA. Reset approvals at the same time.
- **Keep differences between environments in settings, not in code.** With [[Argo CD]], each environment has a values file, and a deploy commits the new tag to it. This works with all four strategies.

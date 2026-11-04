How we make changes to FUEL: the rules, how the repository is organised, and a step-by-step guide to pull requests (PRs).

## Step by Step

1. Select an issue from `Ready` on the [board](https://github.com/orgs/ukaea/projects/35) or from the relevant Milestone. For example, issue #13, "Add Dataset Concept".
2. Pull the latest version of the `dev` branch from GitHub into your working copy:
   ```sh
   git switch dev
   git pull
   ```
3. Create a branch named `13-dataset-concept`. This can be done either:
   - locally: `git switch -c 13-dataset-concept`, or
   - on GitHub: on the issue page, under **Development** in the right-hand sidebar, click **Create a branch** ([GitHub guide](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-a-branch-for-an-issue)). This also links the branch to the issue. To work on it locally, run `git fetch` and then `git switch 13-dataset-concept`.

4. Switch to the branch created in step 3 and do your magic:
   1. Write/generate the changes that solve the issue, and the tests that verify them.
   2. Ensure previously existing tests pass.
   3. Run linter (TODO: Precise in what cases we use linter, and what is the equivalent on the .ttl file)
   4. Commit changes at an appropriate granularity.

   (TODO: Decide what tests mean for FUEL and where they live, see [Folders and files](#folders-and-files). For now, the only tests are the two checks CI runs on `dev`: the OWL DL profile check and the reasoning/consistency check.)

5. Synchronise again with the `dev` branch on GitHub, to take into account any changes concurrently pushed by teammates. There are two ways of doing this:
   - merge with the content of what is currently on GitHub:
     ```sh
     git fetch
     git merge origin/dev
     ```
   - or update your local `dev` first, then merge it into your branch:
     ```sh
     git switch dev
     git pull
     git switch 13-dataset-concept
     git merge dev
     ```
    (TODO: Move alternatives to a documentation page about git usage)

6. If any conflicts are detected during the merge, resolve them following the same pattern as step 4.
7. Push the `13-dataset-concept` branch to GitHub so it is visible to other team members: `git push -u origin 13-dataset-concept`
8. On GitHub, go to the `13-dataset-concept` branch and create a pull request to the `dev` branch (see [PRs](#prs)).
9. Move the issue to "In review" on the board.
10. Wait for the pull request review to be completed. (TODO: Any special way of assigning reviewers?)
11. If the reviewer has comments, go back to step 4 and make the necessary changes. Otherwise, proceed to the next step.
12. Once the pull request is approved, merge it into `dev` and delete the branch.
13. Check that the automated build on `dev` passes (the "Dev" badges at the top of the README, or the Actions tab). CI does not run on pull requests, only after the merge. (TODO: Decide whether CI should also run on pull requests.)
14. The issue closes and moves to "Done" on the board automatically, because the PR description says `Closes #13`. If it doesn't, move it to "Done" yourself.


## Rules

1. **All work goes into `dev`.** `dev` is the default branch, so new PRs target it automatically.
2. **No direct pushes to `dev` or `main`.** Every change goes through a pull request.
3. **Every PR needs at least one approving review.**
4. **`main` only receives PRs from `dev`**, when the team agrees to make a release. The release process is still to be agreed (see [Releases](#releases)).
5. **One branch per change**, deleted after it is merged.


## Repository structure

### Branches 

| Branch | What it is |
| Branch | What it is |
|---|---|
| `main` | Released versions of FUEL. |
| `dev` | The working version. All PRs go here. Default branch. |
| `{issue number}-{shortname}` | Your working branch for one change, e.g. `13-dataset-concept` if working on issue 13. Made from `dev`, deleted after merging. |


### PRs

When a branch is ready to be merged, create a pull request into `dev` on GitHub. The description should contain:

- a general description of the changes in the pull request
- a link to the issue: `Closes #{issue number}` if the PR completes the issue, or `Related to #{issue number}` if it only does part of it
- anything the reviewer should look at in particular

Request at least one reviewer. The pull request cannot be merged until it has one approval, and you cannot approve your own.

### Folders and files

Everything currently lives under `src/`, which is fine. We also need a `tests/` folder, and possibly a `demo/` folder. What goes in them is still to be decided.

| Path | Contents |
|---|---|
| `src/ontology/fuel.ttl` | The FUEL ontology (Turtle). Most changes happen here. |
| `src/ontology/fuel_wikidata.ttl` | Mappings from FUEL terms to Wikidata. |
| `src/scripts/ontology_build.py` | Generates the other RDF formats and the documentation website. Run by CI. |
| `src/scripts/wikidata.py`, `wikidata_match.py` | Helpers for finding matching Wikidata entries for FUEL terms. |
| `tests/` | *Planned.* Tests for the ontology (TBD). |
| `demo/` | *Possibly.* Examples of FUEL in use (TBD). |
| `.github/workflows/` | GitHub Actions: `ci.yaml` checks the ontology (OWL DL profile and reasoning) and publishes the website; `fair.yaml` runs a FAIRness assessment on demand. |
| `.github/ISSUE_TEMPLATE/` | The issue forms (new term, term revision, term retirement, competency question). |
| `README.md` | Project overview and links. |
| `AGENTS.md` | Instructions for AI coding assistants working on the ontology. |
| `LICENSE.md` | Licence. |

## Issues

How to raise an issue, which form to use and what each label means are described in the [README](https://github.com/ukaea/fuel#raising-an-issue).

**To be decided:** whether every type of issue needs its own issue form. At the moment there are forms for new terms, term revisions, term retirements and competency questions. Other types (concept modelling, governance, bugs, documentation) are opened as blank issues.

## Kanban board 

We track work on the [FUEL board](PASTE-BOARD-LINK-HERE). Every open issue is added
automatically. Pull requests are not added as separate cards. Instead, link a PR to its
issue by writing `Closes #n` in the PR description.

| Column | Meaning | How a card gets there |
|---|---|---|
| Backlog | New, not yet discussed. | Automatically, when an issue is opened. |
| Ready | Agreed at the team meeting and ready to pick up. | Moved by the team at the meeting. |
| In progress | Someone is assigned and working on it. | Moved by the person working on it. |
| In review | A linked PR is open and waiting for review. | Moved by the PR author. |
| Done | Finished. | Automatically, when the PR is merged (this closes the issue). |

## Releases

**To be decided:** the policy for releases and tags, and which releases get their own documentation page.

How it works at the moment, for reference:

- Every push to `dev` updates the [development site](https://ukaea.github.io/fuel/dev/).
- Every push to `main` updates the [main site](https://ukaea.github.io/fuel/).
- On a push to `main`, CI also reads the version number in `fuel.ttl` (`owl:versionInfo`). If there is no tag for that version yet, it creates the tag (e.g. `v0.0.1`), a GitHub release, and a documentation page for that release under `/releases/<version>/`.

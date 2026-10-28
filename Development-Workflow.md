
How we make changes to FUEL: the rules, how the repository is organised, and a step-by-step guide to pull requests (PRs).

## Step by Step

1. Select and issue from the Backlog or the relevant Milestone. For example, issue # 42
2. Pull the latest version on github of the dev branch into your working copy
3. Create a branch named 'issue-42'. This can be done either locally or using github GUI (TODO: add link to explain difference) 
4. Switch to the branch created on step 3 and do your magic:
 (i) Write/generate the changes that solve the issue, and the tests that verify them.
 (ii) Ensure previously existing tests pass 
 (iii) Run linter (TODO: Precise in what cases we use linter, and what is the equivalent on the .ttl file) 
 (iv) Commit changes at an appropriate granularity.  
5. Synchronise again with the dev branch on github, to take into account any changes concurrently pushed by teammates.
There are two ways of doing this: git merge origin/main (merges the branch with the content of what is currently in github)
or git switch main
  git pull
  git switch issue-xx
  git merge main
(TODO: Move alternatives to a documentation page)
6. Switch to the issue-42 branch and merge dev branch into it.
7. If any conflicts are detected during the merge, resolve them following same pattern as Step 4 (NOTE: I'm aggregating steps from the STFC repo: Run unit tests; Check impact on coverage; Run e2e tests. What is each of this in the context of FuEL or in general to an Ontology Engineering project is TBD)
8. Push the issue-42 branch to github so it is visible to other team members
9. On github, go to the issue-42 branch and create a pull request to the dev branch
10. Move the issue to "in Review" in the Board
11. Wait for Pull Request Review to be completed. (TODO: Any special way of assigning reviewers?)
12. If Reviewer has comments, go back to step 4 and make the necessary changes. Otherwise, proceed to next step.
13. Wait for the automated build (if it exists, otherwise the reviewer should do these steps)
14. Once a pull request is approved then it can be merged into dev 
15. Move the issue to "Done" in the Board, this will close it automatically. 


## Rules

1. **All work goes into `dev`.** `dev` is the default branch, so new PRs target it automatically.
2. **No direct pushes to `dev` or `main`.** Every change goes through a pull request.
3. **Every PR needs at least one approving review**
4. **`main` only receives PRs from `dev`**, when the team agrees to make a release. The release process is still to be agreed.
5. **One branch per change**, deleted after it is merged.


## Repository structure

### Branches 

| Branch | What it is |
|---|---|
| `main` | Released versions of FUEL. |
| `dev` | The working version. All PRs go here. Default branch. |
| `<to-be-decided>` | Your working branch for one change, e.g. `13-dataset-concept` if working on issue 13. Made from `dev`, deleted after merging. |

The branch naming structure is to be decided. A common standard is doing `feat/{shortname}-{issue number}` if adding something, or `fix/{shotname}-{issue number}`. Or we can keep it simpler and just have it be `{shortname}-{issue number}`.

### PRs

When a branch is ready to be merged, create a pull request into `dev` on GitHub. The description should contain:

- a general description of the changes in the pull request
- a link to the issue: `Closes #{issue number}` if the PR completes the issue, or `Related to #{issue number}` if it only does part of it
- anything the reviewer should look at in particular

Request at least one reviewer. The pull request cannot be merged until it has one approval, and you cannot approve your own.

### Folders and files

| Path | Contents |
|---|---|
| `src/ontology/fuel.ttl` | The FUEL ontology (Turtle). Most changes happen here. |
| `src/ontology/fuel_wikidata.ttl` | Mappings from FUEL terms to Wikidata. |
| `src/scripts/ontology_build.py` | Generates the other RDF formats and the documentation website. Run by CI. |
| `src/scripts/wikidata.py`, `wikidata_match.py` | Helpers for finding matching Wikidata entries for FUEL terms. |
| `.github/workflows/` | GitHub Actions: `ci.yaml` checks the ontology (OWL DL profile and reasoning) and publishes the website; `fair.yaml` runs a FAIRness assessment on demand. |
| `.github/ISSUE_TEMPLATE/` | The issue forms (new term, term revision, term retirement, competency question). |
| `README.md` | Project overview and links. |
| `AGENTS.md` | Instructions for AI coding assistants working on the ontology. |
| `LICENSE.md` | Licence. |

## Issues

Rules on issues should be outlined in the README for clarity to users.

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
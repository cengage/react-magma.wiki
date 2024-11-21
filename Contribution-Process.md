# Active Work
The team meets monthly to discuss that month's priorities. Those issues are moved to the current iteration and work begins. We use the term "iteration" to capture a month's worth of work (as opposed to the traditional 2-week sprint). Our work in progress is captured in this board: https://github.com/orgs/cengage/projects/1/views/7. Any unassigned ticket can be picked up by anybody. We meet twice a week to discuss ticket statuses. 

# Types of Changes
- feat: a new feature
- fix: a bug fix
- docs: documentation changes
- style: changes that don't affect the meaning of the code (white space, formatting, etc)
- refactor: a code change that neither fixes a bug nor adds a feature
- perf: a code change that improves performance
- test: adding a missing test or correcting existing tests
- build: changes that affect the build system or external dependencies
- ci: changes to our CI configurations and scripts
- chore: other changes that don't modify src or test files

Commit messages are typically in the format: `type(componentName): Description`. The description should be passive and explain **what** was fixed, not **how**. For example, `fix(button): Fix spacing issue around buttons`. 

# Committing Code

This project adheres to [SemVer](https://semver.org/) and enforces a specific commit message format. Commit messages for this project follow [the conventional commit format](https://www.conventionalcommits.org/en/v1.0.0-beta.2/). This is enforced with a commit-msg hook via [Husky](https://github.com/typicode/husky) which also runs linting, prettier and tests prior to allowing a commit.

To make it easier to adhere to this format, there is a root level npm script that will help format your commit message. After adding your files to the git stage, run: `npm run cm`. Note that this is **optional**.

## Pull Requests
- Summary should match the format above from the commit message (this will be automatic if you use the script above)
- Assign the PR to yourself
- Use label `ready for review` when the PR needs code review, and `needs design feedback` when it needs to be reviewed by a designer
- Request review from the appropriate people
- Under the Development section on the right, link the PR to the appropriate issue(s)
- PRs do not need to be under the React Magma project, only issues

For contributors who are part of the project, opening a PR will trigger preview links for storybook and the docs site right in the pull request. This can be used to test the changes without having to pull down the code. Contributors who fork the project will not have the aforementioned previews.

## Checklist
Each new PR will have a checklist and a space for testing notes. Please fill these out before marking it ready for review:
* changeset has been added
* Pull request description is descriptive
* I have made corresponding changes to the documentation
* New and existing unit tests pass locally with my changes
* I have added tests that prove my fix is effective or that my feature works

## Changeset
All of our pull requests will require a [changeset](https://github.com/changesets/changesets/blob/main/docs/adding-a-changeset.md). This step is important because it organizes our changes and makes sure that when we release, we release the correct version numbers based on the types of pending changes.

We have a changeset-bot that will automatically comment on PRs to flag whether a changeset is missing or not. You can add a changeset by clicking on that message and updating the content, or it can be done manually. A pull request without a changeset will fail the merge step. 

To manually add a changeset, add a new `.md` file under the `.changeset` directory. This file can have any name, it just has to be unique. The content of that file will look something like this:
```
---
'react-magma-dom': minor
---

feat(toggleButton): New Toggle Button component
```

Line 2 needs to include the name of the package that the change is going to: 'react-magma-dom', '@react-magma/dropzone', 'react-magma-docs', etc. After the colon, include the kind of change: patch, minor or major (see below). Line 5 will include a brief description of the change, likely the same as the pull request summary. If there's a breaking change, include that in Line 6: `Breaking Change: (description)`.

When we release, all of the changesets get aggregated to create our [Changelog](https://react-magma.cengage.com/version/3.2.1/api-intro/changelog/). 

### Major vs Minor vs Patch
- MAJOR version when you make a breaking change (uncommon)
- MINOR version when you add functionality in a backward compatible manner
- PATCH version when you make backward compatible bug fixes (most common)

# Merging
Pull requests require at least 1 dev approval. If the changes involve any design/styling work, it also requires 1 designer approval.

# Testing
- Once the PR has been merged and the build has succeeded, move the issue to the `Ready for QA` column
- Add any necessary notes or instructions for testing the issue
- Another engineer will review and close the issue
- There may be some issues, like documentation updates, that do not need to be tested. Those can be moved directly to the `Done` column.

## Testing a ticket
For the engineer testing someone else's ticket, review the testing notes on the ticket or the pull request. Walk through those steps, check storybook examples, check the documentation site, and play around in CodeSandbox. It's important we test components with other combinations of props and try to think of all the use cases. Leave a comment on the original ticket with the use cases you've tested. If it looks good, move the ticket to Done. If it needs more work, assign the ticket to the original developer and move it back to the To Do column with explicit notes on the outstanding issue.
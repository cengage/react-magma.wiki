# Active Work
The team meets monthly to discuss that month's priorities. Those issues are moved to the current iteration and work begins. 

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

# Pull Requests
- Description should match the format above from the commit message
- Assign the PR to yourself
- Use label `ready for review` when the PR needs code review, and `needs design feedback` when it needs design review
- Request review from the appropriate people
- Under the Development section on the right, link the PR to the appropriate issues
- PRs do not need to be under the React Magma project, only issues

# Testing
- Once the PR has been merged and the build has succeeded, move the issue to the `Ready for QA` column
- Add any necessary notes or instructions for QAs in the issue
- The QA team will review and close the issues
- There may be some issues, like documentation updates, that do not need to be tested. Those can be moved directly to the `Done` column.
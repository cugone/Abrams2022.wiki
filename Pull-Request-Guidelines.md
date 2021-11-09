This is a living document and can change at any time.

## Try to keep Pull Requests focused on one issue

Pull Requests should strive to group changes related to a specific [issue](https://github.com/cugone/Abrams2019/issues). There are no limits to the quantity of commits a PR must, or must not, have as long as the underlying issue is addressed and the last commit in the PR compiles. It's not uncommon to have a single commit span 100 files or multiple "fix" commits between the first and final compiling commit.

## Reserve white-space-only changes to separate PRs

White space changes tend to clog up the change-highlight feature and hide legitimate, meaningful, changes.

## Avoid mixing large blocks of documentation-style comments within an issue PR

PRs are reviewed as a whole instead of commit-by-commit. Large blocks of comments that document a file, feature, or function cause noise in the change list and should be addressed as a separate PR.
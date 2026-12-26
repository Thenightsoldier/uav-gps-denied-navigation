# Task tracking

For each task in this repository, use a GitHub issue before starting work.
Reuse an existing issue for the same task, including when resuming an interrupted session.

1. If a new issue is needed, post a comment on [the task inbox](https://github.com/Thenightsoldier/uav-gps-denied-navigation/issues/2) from the authorized owner's account. The inbox stays closed and accepts new comments. Start the first line with `/task ` followed by a short, specific title. Put the scope and acceptance criteria on the following lines. Keep private information out of this public repository.
2. Wait for [Task issues](.github/workflows/task-issues.yml) to create the issue. Match the link to the requesting comment in the issue body and verify that the issue is open. If it is delayed, inspect the Actions run and existing issues before retrying. A new comment is a new request.
3. Reference the task number in commits using `Refs #N`. Avoid automatic closing keywords before review. Review the diff, run relevant checks and verify the published result. Leave unfinished work open and document any blockers.
4. After successful review, post `/reviewed ` followed by a concrete summary on the task issue itself. Include the checks, results and relevant commit links. This comment triggers closure for issues created by the workflow. For other issues, use GitHub's normal close action when available.
5. Verify the final issue state and include the issue link in your reply. Report any unverified or failed steps.

Only the repository owner's account can trigger these commands. A review comment records a human or agent review. The workflow does not assess the work itself.

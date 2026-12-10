# 5. Runbook

The build steps live in the [walkthrough](../walkthrough.md); this page is the order of work. The
exact commands and file locations are in the private config repo.

| Task | How |
|---|---|
| Install or update the agent's files | An install script run on the server by Odinn or Claude, never by an agent. It never touches secrets. Restart the agent's gateway if plugins or skills changed. |
| Run the committee by hand | Dry run first, then a real run that opens a pull request ([walkthrough step 9](../walkthrough.md#9-the-code-committee)). |
| Hand the agent a task through GitHub | Open an issue in an allowed repo and add the agent's label. Only Odinn does this. |
| Compare two models | Run the same committee task as a dry run on each, plus the quick speed and recall bench. Record results on [page 4](04-decisions-and-lessons.md). |

## Changing a file

1. Make the change in the private config repo on a branch.
2. Check it: compile Python, syntax-check shell, and a small fake-input test for any logic change
   (never against the real GitHub, Proxmox, ntfy or agent APIs).
3. Open a PR with the exact commands and output.
4. After merge, Odinn runs the install script.

## Switching the default model

1. Import the model with its Modelfile.
2. Run the committee comparison and the quick bench, and record the result on page 4.
3. Point the agent, the committee roles and Home AI at the new model.

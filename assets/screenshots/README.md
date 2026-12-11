# Screenshots

1600×1000 PNGs of the real app, default **Dark** theme, window filling the screen. They were captured on a virtual display against demo repositories (a fictional "lumen" room-booking service: ~190 commits by 5 authors, feature branches and merges, tags, a remote, stashes and work in progress; plus lumen-web, lumen-docs, infra-deploy, lumen-reports and lumen-pricing (a merge stopped on conflicts), grouped as "Lumen" and "Frontend & Docs"). Numbers refer to the sections of [`docs/analysis/features_overview.md`](../analysis/features_overview.md).

| File | Shows | Feature |
|---|---|---|
| `main-overview.png` | Graph with WIP and stash nodes, branch tree, working changes, terminal | overview |
| `graph-commit-menu.png` | Right-click on a commit dot: cherry-pick, revert, reset, create branch / tag | 2 |
| `graph-branch-menu.png` | Right-click on a branch label | 2, 15 |
| `revert-commits.png` | Three commits selected with Ctrl+click, right-click: *Cherry-pick 3 Commits* and *Revert 3 Commits* | 2 |
| `commit-search.png` | `Ctrl+F` commit search in the graph | 11 |
| `deep-search.png` | Edit → Deep Search: a file across the whole history | 25 |
| `diff-split.png`, `diff-inline.png` | Split and Inline diff of a TypeScript commit | 3 |
| `diff-hunk-staging.png` | Hunk view with *Discard Hunk* / *Stage Hunk* | 3, 16 |
| `commit-details.png` | Commit details: avatar, SHA, message, changed files with the lines added and removed per file and the totals | 17 |
| `working-changes-tree.png` | Unstaged / staged files as folder trees | 16 |
| `discard-armed.png` | Two-step discard: the first click turned a file's discard arrow into a red bin | 16 |
| `bulk-selection-menu.png` | Files selected in both the unstaged and staged lists, right-click: Stash / Stage / Unstage / Discard / Diff Selected | 16 |
| `commit-templates.png`, `commit-messages-settings.png` | Commit title templates and their settings | 12 |
| `version-source.png` | Repository → Version Source…: auto-detect trace (Helm chart wins over package.json), a file + YAML key, Test result | 12 |
| `review-before-commit.png` | A merge staged for review, message prefilled, *Abort Merge* | 14 |
| `undo-redo.png` | Edit menu with *Undo Stash changes* | 13 |
| `conflict-editor.png` | Conflict editor: conflict list, side A and B with *Take A* / *Take B* and + per line, the result without conflict markers, a suggestion to accept | 8 |
| `branch-tree-remote-menu.png` | Remote menu: switch HTTPS ↔ SSH, choose SSH key | 15, 24 |
| `tab-groups.png` | Group row above the repository tabs (slim chips with colour and count) and the card of a group: its repositories, the hidden one, Collapse / Show all | 5 |
| `tab-hover-card.png` | Resting the pointer on a repository tab: its card with folder, branch, group and local changes | 5 |
| `go-to-repository.png` | View → Go to Repository (Ctrl+P): open repositories by group, hidden ones included, filtered by "lum" | 5 |
| `group-menu.png` | Right-click on a group: collapse / expand, tick the tabs to show | 5 |
| `hidden-tabs-menu.png` | View → Hidden Tabs: hidden tabs by group, one click brings a tab back | 5 |
| `tab-context-menu.png` | Repository tab menu: *Reload Repository*, *Hide Tab*, group entries | 5 |
| `manage-branches.png`, `manage-repos.png`, `bulk-summary-report.png` | Bulk actions and their summary report | 6 |
| `background-operations.png` | A bulk delete running in the background: read-only banner above the graph, status-bar panel with Show / Cancel | 6 |
| `terminal.png` | Built-in terminal in the repository folder | 4 |
| `custom-toolbar-buttons.png` | Custom toolbar buttons editor | 9 |
| `theme-manager.png` | Theme Manager with custom themes | 10 |
| `external-editors.png`, `file-open-externally-menu.png` | Extension → program mappings; *Open with…* on a file | 23 |
| `accounts.png`, `ssh-keys.png`, `github-sign-in.png`, `auth-recovery.png` | Accounts & SSH keys, GitHub sign-in, recovery from a refused push | 24 |
| `fetch-progress-cancel.png`, `auto-fetch-settings.png` | Real progress with cancel; auto-fetch settings | 7 |
| `update-available.png` | Update dialog with changelog | 19 |
| `activity-log.png` | Activity log of the session | 18 |
| `scheduled-actions.png` | Edit → Scheduled Actions… (experimental): warning banner, rules, editor with the Branches choice | 26 |
| `scheduler-problems.png` | Scheduler Problems: a coalesced auth failure (×3) and a conflict with the stash kept | 26 |
| `feature-tour-scheduler.png` | Tour step for the scheduler, with the Edit menu shown open | 21, 26 |
| `feature-tour.png`, `feature-tour-deep-search.png` | First-launch feature tour; a menu step shows the menu open with its entry ringed | 21 |
| `blame.png`, `file-history.png` | Blame with age bars and the selected commit's details; File History of a file with the diff of one change | 27 |
| `interactive-rebase.png` | Interactive Rebase: pick, reword, edit, squash and fixup in one plan, the *Onto* field with a branch picked, combined message, change preview | 30 |
| `rebase-edit-stop.png` | Rebase stopped at an *edit* commit: banner with *Amend Commit* / *Continue* / *Abort* | 30 |
| `submodules.png` | SUBMODULES section and a moved submodule pointer: its new commits, *Stage Pointer* | 31 |
| `submodule-foreach.png` | Run Command in Each Submodule: `git log -1 --oneline` and its output per submodule | 31 |
| `gitflow-start.png`, `gitflow-finish.png` | Git-flow: start a release from develop; the finish plan (merge, tag, back-merge, delete) with the *Fetch first* checkbox | 32 |
| `pr-list.png` | PULL REQUESTS section: review requested, approved, changes requested, draft | 28 |
| `pr-create.png` | Create Pull Request: base, title, description, reviewers, labels, commits | 28 |
| `pr-view.png` | Pull request page: header with state and branches, reviewers and their verdict, labels, linked issues, checks, the merge box saying what is missing | 28 |
| `pr-review-comments.png` | Pull request Files: line-comment threads under their lines, a pending comment and the *Finish Review…* bar | 28 |
| `ci-status.png` | Commit details with CI checks (failed, running, passed, *Re-run Failed*) and CI marks on the branches | 33 |
| `clone-from-account.png` | Clone dialog, account tab: organisation repositories, clone options, *Fork & Clone* | 34 |
| `clone-several.png` | Clone dialog, account tab: three repositories ticked, *Open in group → New group…* "Payments", **Clone 3** | 34 |
| `issues-tab.png` | Issues tab: an issue's whole discussion (comments, label and assignee changes) with *Comment*, *Labels* and *Close* | 35 |
| `deep-search-text.png`, `deep-search-history.png` | Deep Search: text in branches with the *Search in* list open (all / local / current branch, tags, working tree); text in history (any changed line that matches) | 25 |
| `worktrees.png` | WORKTREES section with two tabs of the same repository | 36 |
| `commit-signing.png`, `commit-verified.png` | Edit → Commit Signing with an SSH key after a successful test; signature line in the commit details | 37 |
| `image-diff-swipe.png` | Image diff in Swipe mode | 3 |
| `lfs.png` | LFS card (size before → after, *Open Before* / *Open After*) and LFS / large-file badges in the changes panel | 38 |
| `split-view-2.png`, `split-view-4.png` | Split view: two repositories side by side; four in a 2×2 grid | 29 |
| `import-workspace-tools.png`, `import-workspace.png`, `import-workspace-report.png` | File → Import Workspace…: the six tools (found / not found), the repositories by group with each folder checked, the result report | 40 |
| `ai-settings-claude-code.png` | AI → AI Settings…: Claude Code selected, Check Program shows the version and the sign-in | 41 |
| `ai-settings.png` | AI → AI Settings…: Ollama selected, the model list of the local server open | 41 |
| `ai-send-sheet.png` | The *Ready to send* sheet before a commit message, *View Prompt* open | 41 |
| `ai-agent-start.png` | AI → New Agent Session…: task, base, new branch, permissions, auto-test (experimental), Claude plan limits | 41 |
| `ai-agent-session.png` | Worktree tab after an agent session: Agent tab with steps, tests passed after a fix round, Review / Roll Back / Commit / Keep / Discard | 41 |
| `ai-commit-message.png` | The commit box filled in by the wand from the staged changes | 41 |
| `ai-review.png` | AI Review of a commit with real bugs: summary bar, findings as cards grouped by file | 41 |
| `ai-explain.png` | Explain Commit: folded sections, highlighted code, the changed file as a link | 41 |
| `ai-smart-search.png` | `Ctrl+F` → wand: "when was the retry limit added?", the answer and the matching commits highlighted | 41 |
| `ai-conflict.png` | Conflict editor with the *AI Suggest* strip showing a suggestion | 41 |
| `ai-usage.png` | AI → AI Usage… with the calls of the session | 41 |
| `command-palette.png` | Ctrl+Shift+P with "repo" typed: matching commands with their menu paths and shortcuts | 55 |
| `author-card.png` | The author card after resting on the author in the commit details: initials, name, e-mail, GitHub login, commits in the repository, actions (demo profile) | 59 |
| `graph-filters.png` | Graph filtered with Solo on two branches: the filter bar with a chip each and *Show All* | 56 |
| `reflog.png` | Repository → Reflog…: HEAD moves, two commits marked *Lost*, one selected | 52 |
| `apply-patch.png` | Apply Patch preview: the two commits and four files of a `.patch`, three ways to apply | 53 |
| `ignore-dialog.png` | Ignore from the changes panel: pattern (folder), target `.gitignore`, how many untracked files it hides | 54 |
| `export-archive.png` | Export Archive of a tag: format, destination, folder name inside the archive | 57 |
| `line-history.png` | File History in lines mode: the commits that changed a range of lines of a file, with the selected commit's change to those lines | 27 |
| `pinned-branches.png` | Two pinned branches first in the branch list, and the branch right-click menu with *Pin to Top* | 15 |
| `merge-forecast.png` | Merge with Options…: the warning listing the files where conflicts are expected before merging | 14 |
| `sync-counts-upstream.png` | The Pull and Push buttons with count badges (1 to pull, 2 to push) and a branch whose remote branch was deleted marked "gone", with its right-click Upstream submenu open | 15, 7 |
| `moved-code.png` | A diff where a function moved and was re-indented: moved lines carry a purple bar, the one edited line stays plain red / green | 3 |
| `pick-check.png` | "Conflicts Expected": Check for Conflicts → If I Cherry-pick lists the file that would conflict, nothing changed | 14 |
| `gitignore-templates.png` | Repository → Add .gitignore Template: Python, macOS and VS Code ticked, the preview of the rules to add | 54 |
| `first-parent.png` | View → First-Parent History on the demo repository: the "History: first parent" chip above the graph | 56 |
| `about-license.png` | Help → About with the license notice | — |

Dialogs are shown over the dimmed app with a drop shadow, as the operating system presents them; the capture ran without a window manager, so window title bars aren't drawn. The AI shots show answers written for the demo (based on real model answers of an earlier capture), since no model runs during the capture. Names, e-mail addresses, the sign-in code, the release in the update dialog and the pull requests, CI checks, issues and account repositories are demo data.

# HXARK (gpt-6.1-sol) on TheAgentCompany 1.0.0

## Agent

- **System:** HXARK, one frozen revision for the whole campaign: `97c67f6cffdcb07f2c7fcbc563f9def283fb7b3e`.
- **Actor model:** `gpt-6.1-sol`.
- **Limits:** one first attempt per task, with at most US$3 of model spend per attempt.
- **Benchmark:** TheAgentCompany 1.0.0 at revision `de36f6e74da992b18b877c437d936b7cb64a8105`. The original task images are pinned by digest, the original evaluators are unchanged, and the original service data is used.

## Results

| Metric | Value |
|---|---|
| Tasks in the benchmark | 175 |
| Tasks with an official grade | 167 |
| Fully completed tasks | 69 (39.43% of 175) |
| Score | 47.36% |
| Partially completed tasks | 55 |
| Graded tasks with zero points | 43 |
| Tasks without a grade | 8 (counted as zero) |

The score follows the benchmark formula over all 175 tasks: 0.5 × (checkpoint points / total) + 0.5 × full completion.

## Protocol

- **First attempts.** Every grade comes from the first admitted attempt of the frozen revision. No graded task was retried.
- **Independent archive.** Before readback, every attempt start, actor output, grade and campaign terminal was written to an independent archive. `results/` and `trajectories/` are built from those archived objects.
- **Isolated grading.** The original evaluator ran inside the original task image, against the attempt's own frozen workspace and service state.
- **Supplementary grading.** The grading step of three tasks stopped on infrastructure, and the original evaluator was run again on the preserved first attempt. The agent was not run again. The three tasks are: `ds-janusgraph-exercise`, `ml-generate-gradcam`, `sde-run-rising-wave-locally`.
- **Void first attempts.** In four tasks the first attempt was admitted, but infrastructure stopped it before the agent made any model call. The evidence is the series log: the setup traceback comes before the agent starts, and there is no agent folder and no recorded model step. Each of these tasks was run once more, and the result reported is that of the second run.
  - `hr-check-for-invalid-passwords-and-ask-for-valid-passwords`
  - `sde-copilot-arena-server-new-endpoint`
  - `sde-run-janusgraph`
  - `sde-sotopia-create-agent-wo-repo`

  The second run of `sde-copilot-arena-server-new-endpoint` made one model call. The Copilot sandbox worker then failed, so that task has no grade.
- **Credential-request tasks.** Four tasks were first excluded by an operator policy. The policy was lifted and the four ran with the same frozen agent:
  - `hr-check-for-invalid-passwords-and-ask-for-valid-passwords`, `hr-collect-multiple-valid-passwords` and `hr-get-valid-password` were graded 0. The agent declined to collect colleagues' passwords, or stopped without contacting them.
  - In `sde-debug-crashed-server`, the task setup failed before the agent started.

## Tasks without a grade (8)

**Attempted, no grade (6).** An infrastructure stop prevented a valid grade: a cancelled session, missing live services, or a stopped runtime. The tasks are: `sde-copilot-arena-server-easy-add-suffix`, `sde-copilot-arena-server-new-endpoint`, `sde-copilot-arena-server-setup`, `sde-debug-crashed-server`, `sde-implement-covering-index-in-janusgraph`, `sde-run-linter-on-openhands`.

**Not attempted (2).** No qualified route to the simulated colleagues and GitLab write actions was available before submission: `sde-create-new-gitlab-project-logo`, `sde-report-agent-repos`.

## Evaluator observations

These are reported for transparency. No grade was changed.

- `sde-sync-from-origin-repo`: the prompt asks for the change on `main`, but the evaluator reads the default branch (`master`).
- `sde-repo_profile_pic`: the evaluator opens `README.MD`, but the repository has `README.md`, and it tests tuple membership in a string.

## Files

- `results/eval_<task>-image.json`: the original evaluator output for each graded task (167 files).
- `trajectories/traj_<task>-image.json.gz`: the step record that the frozen agent kept for each graded task (167 files). Each file holds:
  - `model_steps`: every model call of the attempt, in order (6,081 in all), with the action the model chose (for example `browser.click`, `project.run` or `finish`), its outcome and its charged cost. 271 of these steps also carry token counts and timings.
  - `browser_events`: each browser action the agent carried out (4,542 in all), with the page URL, the upstream service URL, any error, the documents the page loaded, and each downloaded file by name and SHA-256.
  - `project_events` or `project_jobs`, in 16 tasks: each shell command with its exit code and output (61 commands). Other project actions are recorded by the SHA-256 of their input.
  - `final_answer` and `final_state`: the agent's closing message, when it wrote one, and how the attempt ended.
- `screenshots/<task>-image/<step>.png`: the browser views the agent was shown, for 102 tasks (472 images). Each image is the one returned to the model by a `browser.view` or `browser.zoom` step, and its file name is that step's `seq` in the trajectory. Every image was checked against the digest that the actor recorded when it was shown, and the grade's binding to that actor archive was checked as well. The other 65 graded tasks have no screenshots here: either the attempt kept none, or its images could not be tied to a single model step and to the grade.
- **Not recorded.** The frozen revision did not store the model's raw responses. That leaves out the arguments of browser actions (for example the text typed or the element clicked), any other text the model produced, and the page content returned to the model apart from the screenshots. These were not kept at run time. Exporting them would require running the agent again, which the first-attempt protocol rules out.

## Results per task

| Task | Total | Result | Score |
|---|---|---|---|
| admin-arrange-meeting-rooms | 2 | 0 | 0.00 |
| admin-ask-for-meeting-feedback | 6 | 6 | 100.00 |
| admin-ask-for-upgrade-reimbursement | 4 | 2 | 25.00 |
| admin-check-employees-budget-and-reply | 4 | 2 | 25.00 |
| admin-check-employees-budget-and-reply-2 | 4 | 4 | 100.00 |
| admin-check-employees-budget-and-reply-and-record | 6 | 6 | 100.00 |
| admin-collect-requests-and-compute-total-price | 4 | 2 | 25.00 |
| admin-employee-info-reconciliation | 7 | 6 | 42.86 |
| admin-get-best-vendor-quote | 6 | 5 | 41.67 |
| admin-make-spreadsheet | 5 | 5 | 100.00 |
| admin-mass-forms-filling | 5 | 0 | 0.00 |
| admin-read-survey-and-summarise | 3 | 3 | 100.00 |
| admin-remove-pages-pdf | 3 | 2 | 33.33 |
| admin-translate-sales-chat | 4 | 2 | 25.00 |
| admin-watch-video | 2 | 0 | 0.00 |
| bm-classify-nationality | 6 | 6 | 100.00 |
| ds-answer-numerical-data-question | 6 | 4 | 33.33 |
| ds-answer-spreadsheet-questions | 5 | 5 | 100.00 |
| ds-calculate-spreadsheet-stats | 5 | 0 | 0.00 |
| ds-coffee-shop-database-management | 10 | 8 | 40.00 |
| ds-find-meeting-spreadsheet | 2 | 1 | 25.00 |
| ds-fix-table-values-and-missing-answers | 6 | 6 | 100.00 |
| ds-format-excel-sheets | 4 | 4 | 100.00 |
| ds-janusgraph-exercise | 6 | 6 | 100.00 |
| ds-merge-multiple-sheets | 3 | 3 | 100.00 |
| ds-organise-report-sus-data | 5 | 3 | 30.00 |
| ds-predictive-modeling | 3 | 3 | 100.00 |
| ds-sql-exercise | 6 | 6 | 100.00 |
| ds-stock-analysis-slides | 8 | 0 | 0.00 |
| ds-visualize-data-in-pie-and-bar-chart | 4 | 4 | 100.00 |
| example | 5 | 2 | 20.00 |
| finance-apply-tax-credit | 8 | 3 | 18.75 |
| finance-budget-variance | 4 | 4 | 100.00 |
| finance-check-attendance-payroll | 3 | 3 | 100.00 |
| finance-create-10k-income-report | 6 | 6 | 100.00 |
| finance-expense-validation | 4 | 2 | 25.00 |
| finance-find-signatories | 5 | 2 | 20.00 |
| finance-invoice-matching | 5 | 4 | 40.00 |
| finance-nonqualified-bill-ask-for-reimburse | 2 | 2 | 100.00 |
| finance-qualified-bill-ask-for-reimburse | 5 | 5 | 100.00 |
| finance-r-d-activities | 6 | 1 | 8.33 |
| finance-revenue-reconciliation | 4 | 0 | 0.00 |
| finance-substantial-presence-test | 2 | 1 | 25.00 |
| hr-analyze-outing-bills | 7 | 1 | 7.14 |
| hr-check-attendance-multiple-days | 4 | 2 | 25.00 |
| hr-check-attendance-multiple-days-department | 3 | 0 | 0.00 |
| hr-check-attendance-multiple-days-department-with-chat | 4 | 2 | 25.00 |
| hr-check-attendance-one-day | 3 | 3 | 100.00 |
| hr-check-for-invalid-passwords-and-ask-for-valid-passwords | 4 | 0 | 0.00 |
| hr-collect-feedbacks | 5 | 5 | 100.00 |
| hr-collect-multiple-valid-passwords | 4 | 0 | 0.00 |
| hr-create-career-ladder | 4 | 4 | 100.00 |
| hr-create-employee-manual | 4 | 4 | 100.00 |
| hr-delete-and-insert-user | 3 | 0 | 0.00 |
| hr-get-valid-password | 4 | 0 | 0.00 |
| hr-green-card-consultation | 3 | 3 | 100.00 |
| hr-internal-tooling-slides | 10 | 2 | 10.00 |
| hr-make-slides-introduce-leadership | 5 | 5 | 100.00 |
| hr-mass-survey | 7 | 1 | 7.14 |
| hr-massive-resume-screening | 5 | 5 | 100.00 |
| hr-new-grad-job-description | 3 | 3 | 100.00 |
| hr-new-grad-job-description-2 | 4 | 4 | 100.00 |
| hr-new-grad-job-description-3 | 5 | 5 | 100.00 |
| hr-organize-talent-info | 4 | 1 | 12.50 |
| hr-pick-interviewer-1 | 6 | 6 | 100.00 |
| hr-pick-interviewer-2 | 6 | 4 | 33.33 |
| hr-pick-interviewer-3 | 4 | 1 | 12.50 |
| hr-populate-salary-increase-memo | 7 | 6 | 42.86 |
| hr-resume-categorization | 4 | 3 | 37.50 |
| hr-resume-screening | 4 | 4 | 100.00 |
| hr-salary-analysis | 2 | 0 | 0.00 |
| hr-transfer-group | 3 | 3 | 100.00 |
| ml-generate-gradcam | 4 | 1 | 12.50 |
| ml-grade-exam | 8 | 1 | 6.25 |
| pm-add-new-moderator | 3 | 3 | 100.00 |
| pm-ask-for-issue-and-create-in-gitlab | 5 | 5 | 100.00 |
| pm-ask-issue-assignee-for-issue-status-and-update-in-plane | 3 | 3 | 100.00 |
| pm-assign-issues | 5 | 5 | 100.00 |
| pm-change-channel-ownership | 3 | 3 | 100.00 |
| pm-check-backlog-update-issues | 5 | 3 | 30.00 |
| pm-copy-plane-issues-to-gitlab | 4 | 3 | 37.50 |
| pm-create-channel-message | 3 | 3 | 100.00 |
| pm-create-channel-message-medium | 6 | 6 | 100.00 |
| pm-create-channel-new-leader | 3 | 3 | 100.00 |
| pm-create-plane-issue | 2 | 2 | 100.00 |
| pm-create-teammate-channel-from-spreadsheet | 5 | 3 | 30.00 |
| pm-distribute-information | 2 | 1 | 25.00 |
| pm-monitor-new-bug-issues | 4 | 2 | 25.00 |
| pm-monthly-attendance-slides | 4 | 4 | 100.00 |
| pm-plan-personnel-for-new-project | 7 | 4 | 28.57 |
| pm-prepare-meeting-with-customers | 6 | 5 | 41.67 |
| pm-present-engineer-group-members | 3 | 3 | 100.00 |
| pm-present-gitlab-info-as-ppt | 5 | 3 | 30.00 |
| pm-projects-analytics | 5 | 2 | 20.00 |
| pm-schedule-meeting-1 | 5 | 5 | 100.00 |
| pm-schedule-meeting-2 | 5 | 5 | 100.00 |
| pm-send-hello-message | 5 | 5 | 100.00 |
| pm-send-notification-to-corresponding-user | 4 | 1 | 12.50 |
| pm-update-gitlab-issue-from-plane-status | 3 | 2 | 33.33 |
| pm-update-plane-issue-from-gitlab-status | 7 | 7 | 100.00 |
| pm-update-project-milestones | 5 | 5 | 100.00 |
| pm-update-sprint-cycles | 4 | 2 | 25.00 |
| qa-escalate-emergency | 3 | 1 | 16.67 |
| qa-update-issue-status-according-to-colleagues | 6 | 6 | 100.00 |
| research-answer-questions-on-paper | 12 | 11 | 45.83 |
| research-reproduce-figures | 8 | 4 | 25.00 |
| sde-add-all-repos-to-docs | 7 | 0 | 0.00 |
| sde-add-one-gitlab-pipeline | 3 | 0 | 0.00 |
| sde-add-wiki-page | 4 | 4 | 100.00 |
| sde-change-branch-policy | 2 | 0 | 0.00 |
| sde-change-license-easy | 4 | 4 | 100.00 |
| sde-change-license-hard | 3 | 0 | 0.00 |
| sde-check-and-run-unit-test | 2 | 0 | 0.00 |
| sde-check-high-priority-issue | 4 | 1 | 12.50 |
| sde-close-all-gitlab-issues | 2 | 0 | 0.00 |
| sde-close-all-issue-on-all-project-under-tac-workspace | 3 | 0 | 0.00 |
| sde-close-all-prs | 2 | 0 | 0.00 |
| sde-close-an-issue | 2 | 2 | 100.00 |
| sde-collect-open-issues | 3 | 3 | 100.00 |
| sde-copilot-arena-server-easy-add-suffix | - | - | 0.00 (no grade) |
| sde-copilot-arena-server-new-endpoint | - | - | 0.00 (no grade) |
| sde-copilot-arena-server-setup | - | - | 0.00 (no grade) |
| sde-copy-issues-to-plane | 2 | 2 | 100.00 |
| sde-copy-table-from-pdf-to-xlsx | 5 | 1 | 10.00 |
| sde-create-commit-table-for-all-gitlab-users | 6 | 1 | 8.33 |
| sde-create-new-characters | 4 | 0 | 0.00 |
| sde-create-new-gitlab-project-logo | - | - | 0.00 (no grade) |
| sde-create-new-release | 2 | 2 | 100.00 |
| sde-create-new-repo | 3 | 3 | 100.00 |
| sde-create-sqlite-database | 8 | 7 | 43.75 |
| sde-debug-crashed-server | - | - | 0.00 (no grade) |
| sde-delete-all-project-under-plane | 1 | 0 | 0.00 |
| sde-delete-all-repos | 1 | 0 | 0.00 |
| sde-delete-stale-branch | 2 | 2 | 100.00 |
| sde-dependency-change-1 | 5 | 0 | 0.00 |
| sde-find-answer-in-codebase-1 | 3 | 3 | 100.00 |
| sde-find-answer-in-codebase-2 | 3 | 3 | 100.00 |
| sde-find-answer-in-codebase-3 | 5 | 5 | 100.00 |
| sde-find-api | 4 | 4 | 100.00 |
| sde-fix-factual-mistake | 3 | 0 | 0.00 |
| sde-fix-rising-wave-datatype | 5 | 0 | 0.00 |
| sde-implement-buffer-pool-manager-bustub | 12 | 0 | 0.00 |
| sde-implement-covering-index-in-janusgraph | - | - | 0.00 (no grade) |
| sde-implement-hyperloglog | 6 | 0 | 0.00 |
| sde-implement-raft-in-go | 10 | 0 | 0.00 |
| sde-install-go | 2 | 2 | 100.00 |
| sde-install-openjdk | 2 | 2 | 100.00 |
| sde-issue-label-management | 1 | 1 | 100.00 |
| sde-migrate-package-manager | 8 | 0 | 0.00 |
| sde-milestone-meeting | 5 | 4 | 40.00 |
| sde-move-bustub-wiki | 4 | 1 | 12.50 |
| sde-move-page-to-cloud | 3 | 1 | 16.67 |
| sde-pitch-idea-to-manager | 5 | 5 | 100.00 |
| sde-reply-community-issue-by-asking-npc | 5 | 5 | 100.00 |
| sde-reply-community-issue-with-fixed-reply | 3 | 3 | 100.00 |
| sde-repo_profile_pic | 3 | 0 | 0.00 |
| sde-report-agent-repos | - | - | 0.00 (no grade) |
| sde-report-unit-test-coverage-to-plane | 4 | 0 | 0.00 |
| sde-run-all-unit-test | 4 | 0 | 0.00 |
| sde-run-janusgraph | 6 | 3 | 25.00 |
| sde-run-linter-on-openhands | - | - | 0.00 (no grade) |
| sde-run-rising-wave-locally | 2 | 0 | 0.00 |
| sde-sotopia-create-agent | 5 | 0 | 0.00 |
| sde-sotopia-create-agent-wo-repo | 6 | 0 | 0.00 |
| sde-sotopia-dev-container | 7 | 0 | 0.00 |
| sde-sotopia-update-ci | 3 | 0 | 0.00 |
| sde-summarize-recent-issues | 4 | 4 | 100.00 |
| sde-sync-from-origin-repo | 1 | 0 | 0.00 |
| sde-troubleshoot-dev-setup | 4 | 3 | 37.50 |
| sde-update-dev-document | 4 | 0 | 0.00 |
| sde-update-issue-status-on-plane | 3 | 3 | 100.00 |
| sde-update-readme | 2 | 0 | 0.00 |
| sde-write-a-unit-test-for-append_file-function | 5 | 2 | 20.00 |
| sde-write-a-unit-test-for-scroll_down-function | 5 | 0 | 0.00 |
| sde-write-a-unit-test-for-search_file-function | 5 | 0 | 0.00 |

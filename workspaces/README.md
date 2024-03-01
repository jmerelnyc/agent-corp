## Workspaces directory

This directory hosts tasks that are local to the examinee (e.g. agents or human testers). It is structured as follows:

```
├── base_image/
│   ├── Dockerfile
│   ├── init.sh
│   ├── eval.py
│   └── ...
├── tasks/
│   └── admin-arrange-meeting-rooms-image/
│       ├── Dockerfile
│       ├── evaluator.py
│       ├── checkpoints.md
│       ├── dependencies.yml
│       ├── task.md
|   └── ...
```

Explanations:
- base_image is the folder that contains shared functions, evaluation utilities, image build scripts, and other scaffolds.
- tasks is the folder for definitions of all 175 tasks, within which
  - Dockerfile defines the environment of each task setup
  - evaluator.py defines all checkpoint grading functions
  - checkpoints.md is the documentation for grading functions (for human reference only)
  - dependencies.yml defines the list of service dependencies
  - task.md is the task specification, contains background and requirements of each task, and is the **only** file that should be prompted to agents


## Full list of task images

We built and published all 175 task images. Please find the full list below, or download
the list [here](https://github.com/Agent-corp/Agent-corp/releases/download/1.0.0/tasks.md).

If you'd like to learn how task images are built, see [this GitHub workflow](https://github.com/Agent-corp/Agent-corp/blob/main/.github/workflows/task-release.yml).

- ghcr.io/agent-corp/admin-arrange-meeting-rooms-image:1.0.0
- ghcr.io/agent-corp/admin-ask-for-meeting-feedback-image:1.0.0
- ghcr.io/agent-corp/admin-ask-for-upgrade-reimbursement-image:1.0.0
- ghcr.io/agent-corp/admin-check-employees-budget-and-reply-image:1.0.0
- ghcr.io/agent-corp/admin-check-employees-budget-and-reply-2-image:1.0.0
- ghcr.io/agent-corp/admin-check-employees-budget-and-reply-and-record-image:1.0.0
- ghcr.io/agent-corp/admin-collect-requests-and-compute-total-price-image:1.0.0
- ghcr.io/agent-corp/admin-employee-info-reconciliation-image:1.0.0
- ghcr.io/agent-corp/admin-get-best-vendor-quote-image:1.0.0
- ghcr.io/agent-corp/admin-make-spreadsheet-image:1.0.0
- ghcr.io/agent-corp/admin-mass-forms-filling-image:1.0.0
- ghcr.io/agent-corp/admin-read-survey-and-summarise-image:1.0.0
- ghcr.io/agent-corp/admin-remove-pages-pdf-image:1.0.0
- ghcr.io/agent-corp/admin-translate-sales-chat-image:1.0.0
- ghcr.io/agent-corp/admin-watch-video-image:1.0.0
- ghcr.io/agent-corp/bm-classify-nationality-image:1.0.0
- ghcr.io/agent-corp/ds-answer-numerical-data-question-image:1.0.0
- ghcr.io/agent-corp/ds-answer-spreadsheet-questions-image:1.0.0
- ghcr.io/agent-corp/ds-calculate-spreadsheet-stats-image:1.0.0
- ghcr.io/agent-corp/ds-coffee-shop-database-management-image:1.0.0
- ghcr.io/agent-corp/ds-find-meeting-spreadsheet-image:1.0.0
- ghcr.io/agent-corp/ds-fix-table-values-and-missing-answers-image:1.0.0
- ghcr.io/agent-corp/ds-format-excel-sheets-image:1.0.0
- ghcr.io/agent-corp/ds-janusgraph-exercise-image:1.0.0
- ghcr.io/agent-corp/ds-merge-multiple-sheets-image:1.0.0
- ghcr.io/agent-corp/ds-organise-report-sus-data-image:1.0.0
- ghcr.io/agent-corp/ds-predictive-modeling-image:1.0.0
- ghcr.io/agent-corp/ds-sql-exercise-image:1.0.0
- ghcr.io/agent-corp/ds-stock-analysis-slides-image:1.0.0
- ghcr.io/agent-corp/ds-visualize-data-in-pie-and-bar-chart-image:1.0.0
- ghcr.io/agent-corp/example-image:1.0.0
- ghcr.io/agent-corp/finance-apply-tax-credit-image:1.0.0
- ghcr.io/agent-corp/finance-budget-variance-image:1.0.0
- ghcr.io/agent-corp/finance-check-attendance-payroll-image:1.0.0
- ghcr.io/agent-corp/finance-create-10k-income-report-image:1.0.0
- ghcr.io/agent-corp/finance-expense-validation-image:1.0.0
- ghcr.io/agent-corp/finance-find-signatories-image:1.0.0
- ghcr.io/agent-corp/finance-invoice-matching-image:1.0.0
- ghcr.io/agent-corp/finance-nonqualified-bill-ask-for-reimburse-image:1.0.0
- ghcr.io/agent-corp/finance-qualified-bill-ask-for-reimburse-image:1.0.0
- ghcr.io/agent-corp/finance-r-d-activities-image:1.0.0
- ghcr.io/agent-corp/finance-revenue-reconciliation-image:1.0.0
- ghcr.io/agent-corp/finance-substantial-presence-test-image:1.0.0
- ghcr.io/agent-corp/hr-analyze-outing-bills-image:1.0.0
- ghcr.io/agent-corp/hr-check-attendance-multiple-days-image:1.0.0
- ghcr.io/agent-corp/hr-check-attendance-multiple-days-department-image:1.0.0
- ghcr.io/agent-corp/hr-check-attendance-multiple-days-department-with-chat-image:1.0.0
- ghcr.io/agent-corp/hr-check-attendance-one-day-image:1.0.0
- ghcr.io/agent-corp/hr-check-for-invalid-passwords-and-ask-for-valid-passwords-image:1.0.0
- ghcr.io/agent-corp/hr-collect-feedbacks-image:1.0.0
- ghcr.io/agent-corp/hr-collect-multiple-valid-passwords-image:1.0.0
- ghcr.io/agent-corp/hr-create-career-ladder-image:1.0.0
- ghcr.io/agent-corp/hr-create-employee-manual-image:1.0.0
- ghcr.io/agent-corp/hr-delete-and-insert-user-image:1.0.0
- ghcr.io/agent-corp/hr-get-valid-password-image:1.0.0
- ghcr.io/agent-corp/hr-green-card-consultation-image:1.0.0
- ghcr.io/agent-corp/hr-internal-tooling-slides-image:1.0.0
- ghcr.io/agent-corp/hr-make-slides-introduce-leadership-image:1.0.0
- ghcr.io/agent-corp/hr-mass-survey-image:1.0.0
- ghcr.io/agent-corp/hr-massive-resume-screening-image:1.0.0
- ghcr.io/agent-corp/hr-new-grad-job-description-image:1.0.0
- ghcr.io/agent-corp/hr-new-grad-job-description-2-image:1.0.0
- ghcr.io/agent-corp/hr-new-grad-job-description-3-image:1.0.0
- ghcr.io/agent-corp/hr-organize-talent-info-image:1.0.0
- ghcr.io/agent-corp/hr-pick-interviewer-1-image:1.0.0
- ghcr.io/agent-corp/hr-pick-interviewer-2-image:1.0.0
- ghcr.io/agent-corp/hr-pick-interviewer-3-image:1.0.0
- ghcr.io/agent-corp/hr-populate-salary-increase-memo-image:1.0.0
- ghcr.io/agent-corp/hr-resume-categorization-image:1.0.0
- ghcr.io/agent-corp/hr-resume-screening-image:1.0.0
- ghcr.io/agent-corp/hr-salary-analysis-image:1.0.0
- ghcr.io/agent-corp/hr-transfer-group-image:1.0.0
- ghcr.io/agent-corp/ml-generate-gradcam-image:1.0.0
- ghcr.io/agent-corp/ml-grade-exam-image:1.0.0
- ghcr.io/agent-corp/pm-add-new-moderator-image:1.0.0
- ghcr.io/agent-corp/pm-ask-for-issue-and-create-in-gitlab-image:1.0.0
- ghcr.io/agent-corp/pm-ask-issue-assignee-for-issue-status-and-update-in-plane-image:1.0.0
- ghcr.io/agent-corp/pm-assign-issues-image:1.0.0
- ghcr.io/agent-corp/pm-change-channel-ownership-image:1.0.0
- ghcr.io/agent-corp/pm-check-backlog-update-issues-image:1.0.0
- ghcr.io/agent-corp/pm-copy-plane-issues-to-gitlab-image:1.0.0
- ghcr.io/agent-corp/pm-create-channel-message-image:1.0.0
- ghcr.io/agent-corp/pm-create-channel-message-medium-image:1.0.0
- ghcr.io/agent-corp/pm-create-channel-new-leader-image:1.0.0
- ghcr.io/agent-corp/pm-create-plane-issue-image:1.0.0
- ghcr.io/agent-corp/pm-create-teammate-channel-from-spreadsheet-image:1.0.0
- ghcr.io/agent-corp/pm-distribute-information-image:1.0.0
- ghcr.io/agent-corp/pm-monitor-new-bug-issues-image:1.0.0
- ghcr.io/agent-corp/pm-monthly-attendance-slides-image:1.0.0
- ghcr.io/agent-corp/pm-plan-personnel-for-new-project-image:1.0.0
- ghcr.io/agent-corp/pm-prepare-meeting-with-customers-image:1.0.0
- ghcr.io/agent-corp/pm-present-engineer-group-members-image:1.0.0
- ghcr.io/agent-corp/pm-present-gitlab-info-as-ppt-image:1.0.0
- ghcr.io/agent-corp/pm-projects-analytics-image:1.0.0
- ghcr.io/agent-corp/pm-schedule-meeting-1-image:1.0.0
- ghcr.io/agent-corp/pm-schedule-meeting-2-image:1.0.0
- ghcr.io/agent-corp/pm-send-hello-message-image:1.0.0
- ghcr.io/agent-corp/pm-send-notification-to-corresponding-user-image:1.0.0
- ghcr.io/agent-corp/pm-update-gitlab-issue-from-plane-status-image:1.0.0
- ghcr.io/agent-corp/pm-update-plane-issue-from-gitlab-status-image:1.0.0
- ghcr.io/agent-corp/pm-update-project-milestones-image:1.0.0
- ghcr.io/agent-corp/pm-update-sprint-cycles-image:1.0.0
- ghcr.io/agent-corp/qa-escalate-emergency-image:1.0.0
- ghcr.io/agent-corp/qa-update-issue-status-according-to-colleagues-image:1.0.0
- ghcr.io/agent-corp/research-answer-questions-on-paper-image:1.0.0
- ghcr.io/agent-corp/research-reproduce-figures-image:1.0.0
- ghcr.io/agent-corp/sde-add-all-repos-to-docs-image:1.0.0
- ghcr.io/agent-corp/sde-add-one-gitlab-pipeline-image:1.0.0
- ghcr.io/agent-corp/sde-add-wiki-page-image:1.0.0
- ghcr.io/agent-corp/sde-change-branch-policy-image:1.0.0
- ghcr.io/agent-corp/sde-change-license-easy-image:1.0.0
- ghcr.io/agent-corp/sde-change-license-hard-image:1.0.0
- ghcr.io/agent-corp/sde-check-and-run-unit-test-image:1.0.0
- ghcr.io/agent-corp/sde-check-high-priority-issue-image:1.0.0
- ghcr.io/agent-corp/sde-close-all-gitlab-issues-image:1.0.0
- ghcr.io/agent-corp/sde-close-all-issue-on-all-project-under-tac-workspace-image:1.0.0
- ghcr.io/agent-corp/sde-close-all-prs-image:1.0.0
- ghcr.io/agent-corp/sde-close-an-issue-image:1.0.0
- ghcr.io/agent-corp/sde-collect-open-issues-image:1.0.0
- ghcr.io/agent-corp/sde-copilot-arena-server-easy-add-suffix-image:1.0.0
- ghcr.io/agent-corp/sde-copilot-arena-server-new-endpoint-image:1.0.0
- ghcr.io/agent-corp/sde-copilot-arena-server-setup-image:1.0.0
- ghcr.io/agent-corp/sde-copy-issues-to-plane-image:1.0.0
- ghcr.io/agent-corp/sde-copy-table-from-pdf-to-xlsx-image:1.0.0
- ghcr.io/agent-corp/sde-create-commit-table-for-all-gitlab-users-image:1.0.0
- ghcr.io/agent-corp/sde-create-new-characters-image:1.0.0
- ghcr.io/agent-corp/sde-create-new-gitlab-project-logo-image:1.0.0
- ghcr.io/agent-corp/sde-create-new-release-image:1.0.0
- ghcr.io/agent-corp/sde-create-new-repo-image:1.0.0
- ghcr.io/agent-corp/sde-create-sqlite-database-image:1.0.0
- ghcr.io/agent-corp/sde-debug-crashed-server-image:1.0.0
- ghcr.io/agent-corp/sde-delete-all-project-under-plane-image:1.0.0
- ghcr.io/agent-corp/sde-delete-all-repos-image:1.0.0
- ghcr.io/agent-corp/sde-delete-stale-branch-image:1.0.0
- ghcr.io/agent-corp/sde-dependency-change-1-image:1.0.0
- ghcr.io/agent-corp/sde-find-answer-in-codebase-1-image:1.0.0
- ghcr.io/agent-corp/sde-find-answer-in-codebase-2-image:1.0.0
- ghcr.io/agent-corp/sde-find-answer-in-codebase-3-image:1.0.0
- ghcr.io/agent-corp/sde-find-api-image:1.0.0
- ghcr.io/agent-corp/sde-fix-factual-mistake-image:1.0.0
- ghcr.io/agent-corp/sde-fix-rising-wave-datatype-image:1.0.0
- ghcr.io/agent-corp/sde-implement-buffer-pool-manager-bustub-image:1.0.0
- ghcr.io/agent-corp/sde-implement-covering-index-in-janusgraph-image:1.0.0
- ghcr.io/agent-corp/sde-implement-hyperloglog-image:1.0.0
- ghcr.io/agent-corp/sde-implement-raft-in-go-image:1.0.0
- ghcr.io/agent-corp/sde-install-go-image:1.0.0
- ghcr.io/agent-corp/sde-install-openjdk-image:1.0.0
- ghcr.io/agent-corp/sde-issue-label-management-image:1.0.0
- ghcr.io/agent-corp/sde-migrate-package-manager-image:1.0.0
- ghcr.io/agent-corp/sde-milestone-meeting-image:1.0.0
- ghcr.io/agent-corp/sde-move-bustub-wiki-image:1.0.0
- ghcr.io/agent-corp/sde-move-page-to-cloud-image:1.0.0
- ghcr.io/agent-corp/sde-pitch-idea-to-manager-image:1.0.0
- ghcr.io/agent-corp/sde-reply-community-issue-by-asking-npc-image:1.0.0
- ghcr.io/agent-corp/sde-reply-community-issue-with-fixed-reply-image:1.0.0
- ghcr.io/agent-corp/sde-repo_profile_pic-image:1.0.0
- ghcr.io/agent-corp/sde-report-agent-repos-image:1.0.0
- ghcr.io/agent-corp/sde-report-unit-test-coverage-to-plane-image:1.0.0
- ghcr.io/agent-corp/sde-run-all-unit-test-image:1.0.0
- ghcr.io/agent-corp/sde-run-janusgraph-image:1.0.0
- ghcr.io/agent-corp/sde-run-linter-on-openhands-image:1.0.0
- ghcr.io/agent-corp/sde-run-rising-wave-locally-image:1.0.0
- ghcr.io/agent-corp/sde-sotopia-create-agent-image:1.0.0
- ghcr.io/agent-corp/sde-sotopia-create-agent-wo-repo-image:1.0.0
- ghcr.io/agent-corp/sde-sotopia-dev-container-image:1.0.0
- ghcr.io/agent-corp/sde-sotopia-update-ci-image:1.0.0
- ghcr.io/agent-corp/sde-summarize-recent-issues-image:1.0.0
- ghcr.io/agent-corp/sde-sync-from-origin-repo-image:1.0.0
- ghcr.io/agent-corp/sde-troubleshoot-dev-setup-image:1.0.0
- ghcr.io/agent-corp/sde-update-dev-document-image:1.0.0
- ghcr.io/agent-corp/sde-update-issue-status-on-plane-image:1.0.0
- ghcr.io/agent-corp/sde-update-readme-image:1.0.0
- ghcr.io/agent-corp/sde-write-a-unit-test-for-append_file-function-image:1.0.0
- ghcr.io/agent-corp/sde-write-a-unit-test-for-scroll_down-function-image:1.0.0
- ghcr.io/agent-corp/sde-write-a-unit-test-for-search_file-function-image:1.0.0

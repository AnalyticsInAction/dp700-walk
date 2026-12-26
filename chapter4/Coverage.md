# Trailer usage · Learning objectives

Mapped on 25 December 2026 using the [DP-700 guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-700) and [DP-600 guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/dp-600). These are teaching chapters, not Microsoft exam weights.

| Chapter | Microsoft objective | Scope | Evidence |
|---|---|---|---|
| 1 · Build the baseline | DP-700 — Transform data by using PySpark, SQL, and KQL | Primary, PySpark part only | Join three inputs, derive flags and test a boundary case |
| 1 · Build the baseline | DP-600 — Merge or join data | Supporting | Predict which unmatched records survive |
| 2 · Connect to Git | DP-700 — Configure version control. DP-600 — Configure version control for a workspace | Primary | Compare the commit IDs in Fabric and Azure DevOps |
| 3 · Create a feature branch | DP-700 — Configure version control. DP-600 — Configure version control for a workspace | Primary | Choose an isolated branch and workspace, verify dependencies and inspect the commit diff |
| 3 · Create a feature branch | DP-700 — Transform data by using PySpark, SQL, and KQL | Supporting, PySpark only | Predict and check the equality case and five unaffected trips |
| 4 · Review and merge | DP-700 — Configure version control. DP-600 — Configure version control for a workspace | Primary | Review a pull request, trace dependencies and distinguish Git completion from workspace sync |
| 5 · Deploy | Both exams — Create and configure deployment pipelines | Planned | Compare stages and verify a release |
| 6 · Automate | Deployment pipelines | Planned extension | Automate a release step. No separate API exam objective claimed |
| 7 · Recover | Version control | Planned extension | Recover and verify a previous definition |

The series leaves SQL and KQL transformation for separate lessons. The original notebook contains a deliberate comparison error. The practice question was written for this lesson.

## Chapter 4 · Review and merge the correction

[Player](Watch.html) · [Practice guide](Follow-along.md) · [Transcript](Transcript.md)

The review applies both version control objectives above. The Git history examples explain the consequences of each choice. They do not imply a separate exam requirement for each Azure Repos control.

| Activity | Evidence to explain | Microsoft Learn |
|---|---|---|
| Open a pull request | Identify the source branch, target branch and proposed change. Explain why a draft is useful. | [Create a pull request](https://learn.microsoft.com/en-us/azure/devops/repos/git/pull-requests?view=azure-devops) |
| Practice 1 · Review the proposal | Read the full diff in [2d1799e9](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/2d1799e9986c517e32cbc18bd8812403e0fb47ff). Explain what the six passing tests demonstrate and what else the reviewer needs. | [Review changes and votes](https://learn.microsoft.com/en-us/azure/devops/repos/git/review-pull-requests?view=azure-devops) |
| Evaluate the revised proposal | Trace comments, new commits and the cumulative comparison. Distinguish self-review from independent approval and a clean merge from correct behaviour. | [Branch policies](https://learn.microsoft.com/en-us/azure/devops/repos/git/branch-policies?view=azure-devops) · [Merge strategies](https://learn.microsoft.com/en-us/azure/devops/repos/git/complete-pull-requests?view=azure-devops) |
| Practice 2 · Choose the next step | Compare the Git revision with the synced revision, identify incoming items and explain how to preserve historical data. | [Update a workspace](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-get-started) |
| Verify the calculation | Compare the runtime attachment with the intended workspace and lakehouse. Check all six rows against the historical results. This supports the PySpark part of DP-700’s transformation objective. | [Notebook runtime context](https://learn.microsoft.com/en-us/fabric/data-engineering/notebookutils/notebookutils-runtime) |
| Original exam practice · Evaluate the constraints | Identify the problem, objective, constraints and required evidence. Explain when the dependency must resolve and whether deployment is involved. | [Notebook Git settings and deployment](https://learn.microsoft.com/en-us/fabric/data-engineering/notebook-source-control-deployment) · [Dependency binding](https://learn.microsoft.com/en-us/fabric/cicd/cross-workspace-dependency-binding) |

Chapter 5 introduces controlled promotion between workspaces. Chapter 4 distinguishes that operation from a Git merge and a workspace update.

## Recorded evidence · 25–26 December 2026 NZDT

[PR 1](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/pullrequest/1) contains the training self-review, the [binding revision](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/9ac69d1d52133ebd48fc21990ac72af915754d81) and the [squash result](https://dev.azure.com/Analytics0221/DP700-Training/_git/DP700-Training/commit/183442334d8929bc718e0933aa170b75c72a4c37). No independent reviewer voted. The fresh import resolved the validation workspace’s local lakehouse. Dev then synced the squash revision and resolved its original lakehouse. Runtime checks and six-row assertions verified that only Trip B changed. The original six saved rows remained intact.

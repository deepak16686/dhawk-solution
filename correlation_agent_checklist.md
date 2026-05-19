# Correlation Agent — Semantic Kernel on Microsoft AI Foundry

This checklist describes only the Correlation Agent flow.

## Correlation Score Meaning

- `Correlation Score = 0`: no direct recent change linkage found. RCA continues using non-change context, RAG, history, topology, and runbooks.
- `Correlation Score > 0`: change linkage exists. Matched change evidence is attached to the Diagnostic/RAG Agent input.
- `Ambiguous`: partial or conflicting change evidence exists. Route forward with warning and evidence details.

The Correlation Agent does not suppress alerts and does not execute remediation.

| Step | Activity | Integration Used | Validation |
|---|---|---|---|
| 1 | Receive non-noise situation | Agent orchestrator / Noise Agent output | Correlation Agent starts only when noise_score > 0 or uncertain |
| 2 | Load situation and identity fields | MoogsoftPlugin + HawkAIContextPlugin | Service, CI, app, environment, entity IDs loaded |
| 3 | Load service-to-repo mapping | CMDBTopologyPlugin / HawkAI DB | Affected service maps to application, config, IaC, and shared-library repos |
| 4 | Query recent deployments | RepoDeploymentPlugin / CI-CD API | Deployments found for the lookback window |
| 5 | Query commits and changed files | GitLab/GitHub/ADO read-only API | Commit IDs, changed files, branch, author, pipeline ID captured |
| 6 | Query config/IaC changes | RepoDeploymentPlugin / IaC repo | Infra/config/feature-flag change relevance determined |
| 7 | Query change ticket linkage | ChangeMgmtPlugin | Linked CR/CAB record returned when available |
| 8 | Query topology and ownership | CMDBTopologyPlugin | Owner, dependencies, upstream/downstream components loaded |
| 9 | Query historical similarity | HawkAIContextPlugin / RCA history | Similar past incident/change patterns returned |
| 10 | Calculate correlation score | Rule engine + Foundry model via SK | Score breakdown persisted for each factor |
| 11 | If score = 0 | Agent orchestrator | Route to Diagnostic/RAG as no-direct-change-link RCA |
| 12 | If score > 0 | Agent orchestrator | Matched change evidence attached and routed to Diagnostic/RAG |
| 13 | If ambiguous | Agent orchestrator | Route forward with warning and unresolved evidence |
| 14 | Save correlation output | HawkAI DB / AuditPlugin | CorrelationResult, ScoreBreakdown, MatchedChange, ToolCall logs saved |

## Score Factors

| Factor | Weight | What it checks |
|---|---:|---|
| Service / Repo Match | 25% | Does the alerting service map to the changed repo/component? |
| Deployment Time Proximity | 20% | Did the alert start close to deployment/change time? |
| Config / IaC Relevance | 15% | Were infrastructure/config/feature flag/scaling/routing files changed? |
| Change Ticket Linkage | 15% | Is there a linked CR/CAB/change record for the affected CI/service? |
| Ownership / Component Mapping | 15% | Does ownership/runtime entity/component mapping align? |
| Historical Similarity | 10% | Did similar past incidents occur after similar changes? |

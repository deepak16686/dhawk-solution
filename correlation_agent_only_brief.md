# Correlation Agent Only — Alert to Change Mapping

Purpose: map a Moogsoft alert/situation to repo, deployment, config, IaC, and change-ticket activity.

## Scope

The Correlation Agent runs after the Noise Agent when `noise_score > 0` or the noise decision is uncertain. It does not suppress alerts, perform full RCA, request approval, or execute remediation.

## Main Output

- `correlation_score`
- `branch`
- `matched_changes`
- `score_breakdown`
- `reasoning_summary`
- `next_route = DIAGNOSTIC_RAG_AGENT`

## Score Meaning

| Score | Meaning | Next Action |
|---:|---|---|
| `0` | No direct recent change linkage found | Continue Diagnostic/RAG using non-change RCA path |
| `>0` | Change linkage exists | Attach matched change evidence and continue Diagnostic/RAG |
| Ambiguous | Partial/conflicting evidence | Route forward with warning |

## Score Factors

| Factor | Weight |
|---|---:|
| Service ↔ repo match | 25% |
| Deployment time proximity | 20% |
| Config / IaC relevance | 15% |
| Change-ticket linkage | 15% |
| Owner / component mapping | 15% |
| Historical similarity | 10% |

## Required Integrations

- Moogsoft/HawkAI context for enriched situation
- GitLab/GitHub/Azure DevOps read-only repo access
- CI/CD deployment records
- Config repository read-only access
- IaC repository read-only access
- Change management / CR / CAB read-only access
- CMDB / topology / ownership mapping
- Historical incident and RCA history
- HawkAI DB write access for CorrelationResult and evidence

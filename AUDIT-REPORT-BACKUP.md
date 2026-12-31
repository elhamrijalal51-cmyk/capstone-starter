# Audit Report: TP 1 → TP 12 (ESISA DevOps & IA capstone)

## 1. Header

| Field | Value |
|---|---|
| Repository | `https://github.com/elhamrijalal51-cmyk/capstone-starter` (public, **not a fork**) |
| Upstream origin of the history | `https://github.com/Malkiouss/capstone-starter` (the merge commits reference its PRs #1–#24) |
| Default branch / current branch | `main` / `main` |
| Audited commit | `7c887bd020bfb58b861963ab020573b655db9907` |
| Audit date | 2026-12-31 |
| GitHub account used | none: no `.env`, `gh` CLI not installed. **Unauthenticated public REST GET calls** only |
| Cluster | `docker-desktop` (1 node, Ready, v1.34.1). The `capstone` namespace does **not** exist, so nothing is deployed |
| Tools missing on the audit machine | `terraform`/`tofu`, `helm`, `aws`, `gh` |

**Checks I could not run, and why**
- Branch protection, GHCR package and collaborators returned 401. Admin or token access is required. Rulesets endpoint: 0 rulesets visible.
- `terraform fmt/validate` and `helm lint/template` could not run because the tools are not installed.
- Docker image `capstone-api` is not present locally (`docker images capstone-api` is empty).
- Notion board and human screenshots are manual deliverables.

**CRITICAL flags**: none.
- Remote URL has no embedded credentials.
- 0 history commits match token or private-key patterns.
- No `.env`, `*.tfstate*`, `*.tfvars` or `*.pem` file was ever added to history.
- No token-like strings in tracked files.
- No real AWS keys (`infra-aws/provider.tf` uses `test`/`test` for LocalStack).
- RBAC is read-only.

> [!WARNING]
> **Major structural finding:** this repository is a copy of `Malkiouss/capstone-starter`.
> - It has **0 pull requests of its own**.
> - The work for **TP 10, 11 and 12** exists only on `origin/tp/10-devsecops-gitops`, `origin/tp/11-mlops-llmops` and `origin/tp/12-agentic-devops`.
> - Upstream, those branches were merged into each other (PR #21→#22→#23), but they were **never merged into `main`**.
>
> This audit grades `main`, which is the delivered state.

---

## 2. Summary Table (Professor Quick View)

| TP | Topic | Status | Score /20 | What is realized (PASS) | What is missing / failed |
|---|---|---|---|---|---|
| 1 | Culture DevOps | PARTIAL | 13.5 | Starter complete, `/health` `/ready`, DoD, venv commands, Notion CSV | ROLES not assigned to named people; Notion capture and lead time UNVERIFIED; no `/ready` test |
| 2 | Git & GitHub workflow | PARTIAL | 11.5 | PR template, valid CODEOWNERS, conflict/rebase/bisect/revert replayed | 0 PRs on this repo; no APPROVED review seen upstream; 3 direct pushes to `main`; protection UNVERIFIED |
| 3 | CI GitHub Actions | PARTIAL | 14.5 | Valid `ci.yml` (reusable, matrix, pip cache, ruff, pytest junit, artifact); latest `main` run green; cache analysis | No PR run on this repo; required check `test` UNVERIFIED; artifact named `test-report-<ver>` |
| 4 | Docker / Compose / GHCR | PARTIAL | 16 | Multi-stage non-root Dockerfile with HEALTHCHECK; allowlist `.dockerignore`; compose api+db; build job green; size comparison | GHCR package UNVERIFIED (401); local image absent |
| 5 | Kubernetes 1 | PARTIAL | 13.5 | Service OK; labels/selector OK; tag `0.1`; README with ImagePullBackOff diagnosis | No `replicas` (delegated to HPA); **duplicate YAML keys** in deployment; nothing deployed on cluster |
| 6 | Kubernetes 2 / Helm | PARTIAL | 12.5 | Placeholder Secret, `envFrom`, cpu/mem requests and limits, `autoscaling/v2` HPA, Helm chart files, README rollback | readinessProbe uses `/health` not `/ready`; names `api-settings`/`api-local` and no `LOG_LEVEL`; HPA 2–4 at 65% instead of 2–5 at 70%; no metrics-server; helm UNVERIFIED |
| 7 | Terraform (k8s) | PARTIAL | 15 | `main/variables/outputs.tf`, `~> 2.30`, provider path/context, module `namespace`, lock file, no state tracked, drift report | Namespace `capstone-tp07` (deliberate deviation); fmt/validate UNVERIFIED (no terraform) |
| 8 | Cloud local S3/IAM/FinOps | DONE | 17 | LocalStack provider with dummy creds; bucket; least-privilege `s3:GetObject` on `models/*`; IAM checklist (10); 2-architecture cost estimate | fmt UNVERIFIED; official calculator export is a human task |
| 9 | Observability | DONE | 18 | `/metrics` `/error`; prometheus+grafana in compose; `api:8000` target; `HighErrorRate` alert; 3 SLI panels with PromQL; screenshot; 1-page postmortem | none significant |
| 10 | DevSecOps & GitOps | MISSING | 3.5 | none on `main` (README even lists `argocd/`) | No `security.yml`, SBOM, `argocd/application.yaml` or lab README on `main` (only on unmerged branch) |
| 11 | MLOps / LLMOps | MISSING | 4.5 | `ml/train.py` logs param and metric to MLflow | No DVC, no `k8s/ollama.yaml`, no `/ask`, no lab README on `main` (only on unmerged branch) |
| 12 | Agentic DevOps | PARTIAL | 9.5 | `agent/agent.py` allowlist, approval prompt, audit-before-act; read-only RBAC | No lab README, audit log or red-team table on `main`; RBAC not applied (`can-i get pods` = no) |
| **Total** | | | **149 / 240** | | **Final average: 12.4 / 20** |

---

## 3. Per-TP Detailed Breakdown

**Common quality score** (applies to every TP):

| Quality item | Score | Reason |
|---|---|---|
| README | 2 if the lab README exists on `main`, else 0 | |
| Commits | 1 / 2 | About 85% Conventional Commits. Penalised for direct-push "Update CODEOWNERS", "Update ci.yml", "Update Docker image tag…", "PR" |
| Secrets | 1.5 / 2 | Nothing leaked. `.gitignore` lacks `kubeconfig*`, `*.pem` and `*.key` (`git check-ignore` gave no match) |

This gives **4.5/6** for TP1–9 and **2.5/6** for TP10–12.

### TP 1: Deliverables 9/14 + Quality 4.5/6 = 13.5/20
| Requirement | Status | Evidence |
|---|---|---|
| Repo per team, name pattern | PASS (informational) | Name is `capstone-starter`, not `capstone-devops-<TEAM>` |
| README, Python `.gitignore`, starter files | PASS | `.gitignore:1-3`, `git ls-files` |
| `/health`, `/ready` and tests | PASS (partial) | `app/main.py:23,28`; `tests/test_main.py:8`. No `/ready` test |
| ROLES: 4 roles assigned to named people | FAIL | `ROLES.md:7-10` all "_à compléter par l'équipe_" |
| Definition of Done (tests, review, docs) | PASS | `ROLES.md:18-20` |
| Notion board and lead time | UNVERIFIED (manual) | `backlog-notion.csv` only. README line 63 says "Non mesuré" |
| Reproducible environment | PASS | `README.md` venv / pip / uvicorn commands |

### TP 2: Deliverables 7/14 + 4.5 = 11.5/20
| Requirement | Status | Evidence |
|---|---|---|
| `main` protection | UNVERIFIED | API returned 401; 0 rulesets; `evidence/protection-main.json` is upstream evidence |
| PR template with checklist | PASS | `.github/pull_request_template.md:21-28` |
| CODEOWNERS valid | PASS | `codeowners/errors` = `[]`; `/app/`, `/k8s/` mapped (no `/infra/`) |
| Merged PR with approval from a different user | FAIL | 0 PRs on this repo. Upstream reviews: #4, #9 none; #12, #24 `COMMENTED` only |
| Conflict / rebase / force-with-lease / revert / bisect | PASS | `week-02 README:36-65`, `evidence/rejeu-git.txt` (replayed in a throwaway clone) |
| No direct pushes / no history rewrite | FAIL | `git log --first-parent --no-merges`: 7c887bd, 27e32fc, 582afa6 pushed directly |

### TP 3: Deliverables 10/14 + 4.5 = 14.5/20
| Requirement | Status | Evidence |
|---|---|---|
| `ci.yml` structure | PASS | `ci.yml:3-22` + `lint-test.yml:14-39` (checkout@v4, setup-python@v5 `cache: pip`, ruff, pytest junit, upload-artifact@v4 with `if: always()`) |
| Artifact naming | PASS (minor deviation) | Named `test-report-3.11` / `test-report-3.12` |
| Successful run on a PR and on `main` | PARTIAL | This repo: 4 push runs on `main` only. Upstream runs are referenced in the README |
| Red run then fixed | PASS | Runs 52980070375 and 52984795804 failed (build step), then 52985573607 and 52989301694 succeeded |
| Required check `test` | UNVERIFIED | Protection API returned 401 |
| Cache before/after in README | PASS | `week-03 README:68-75`, `evidence/durees-ci.md` |
| Latest `main` run green | PASS | Run 52989301694: success |

### TP 4: Deliverables 11.5/14 + 4.5 = 16/20
| Requirement | Status | Evidence |
|---|---|---|
| Dockerfile multi-stage, pinned, non-root, EXPOSE, HEALTHCHECK, CMD | PASS | `Dockerfile:1,6,13,14,15,17` |
| `.dockerignore` | PASS | `.dockerignore:3` allowlist `*` (excludes `.git`, `.venv`, `.env`…) |
| Compose `api` + `db` | PASS | `docker-compose.yml:2-26` (`postgres:16-alpine`, healthcheck, volume, `depends_on`). Lab-only creds are labelled |
| CI build job | PASS | `ci.yml:24-50` (lowercase tag). Run 52989301694 `build` = success |
| GHCR package exists | UNVERIFIED | API returned 401 |
| Local image `capstone-api:0.1` | FAIL / UNVERIFIED | `docker images capstone-api` is empty |
| Size comparison in README | PASS | `week-04 README:59-62` (266 MB vs 309 MB) |

### TP 5: Deliverables 9/14 + 4.5 = 13.5/20
| Requirement | Status | Evidence |
|---|---|---|
| Deployment `replicas >= 2` | PARTIAL | No field (`deployment.yaml:9` delegates to the HPA, min 2) |
| Labels, image tag, port | PASS (with defect) | `:11-27`. **Duplicate keys** `imagePullPolicy` (:21-22) and `ports` (:26-29) |
| Service ClusterIP 80→8000 | PASS | `service.yaml:9-15` |
| Cluster pods Running, endpoints | FAIL | Node Ready, but the `capstone` namespace does not exist |
| README (kind, load, port-forward, 9.9 diagnosis) | PASS | `week-05 README:52-55, 195-231` |

### TP 6: Deliverables 8/14 + 4.5 = 12.5/20
| Requirement | Status | Evidence |
|---|---|---|
| ConfigMap + Secret (placeholder) with `envFrom` | PARTIAL | `config.yaml:3,12`: names `api-settings`/`api-local`, no `LOG_LEVEL`. Secret: 1 key, placeholder |
| Probes `/health` and `/ready` | FAIL (partial) | `deployment.yaml:32` readiness uses `/health` |
| Resources (requests incl. cpu, limits) | PASS | `deployment.yaml:44-50` |
| HPA `autoscaling/v2` 2–5 @70% | PARTIAL | `hpa.yaml:6-12` set to 2–4 @65% |
| Cluster metrics / HPA value | FAIL | `v1beta1.metrics.k8s.io` not found; nothing deployed |
| Helm chart lint/template | UNVERIFIED | Helm not installed; `capstone-chart/` files present |
| README proof and rollback | PASS | `week-06 README:49-92`, `evidence/helm-hpa-rollback.txt` |

### TP 7: Deliverables 10.5/14 + 4.5 = 15/20
| Requirement | Status | Evidence |
|---|---|---|
| Terraform installed | UNVERIFIED | Not on the audit machine (README uses OpenTofu) |
| Files, provider `~> 2.30`, path/context, module | PASS | `infra/main.tf:1-18`, `infra/modules/namespace/main.tf`, `.terraform.lock.hcl` |
| Namespace `capstone` with `api-config` | PARTIAL | Deliberate `capstone-tp07` (README:20) |
| fmt / validate | UNVERIFIED | Terraform missing; `.terraform/` absent |
| No state tracked | PASS | `git ls-files infra/` clean; `.gitignore:4-11`; history clean |
| README plan / apply / drift / destroy | PASS | `week-07 README:23-67`, `evidence/cycle-et-drift.txt` |

### TP 8: Deliverables 12.5/14 + 4.5 = 17/20
| Requirement | Status | Evidence |
|---|---|---|
| LocalStack provider with dummy credentials | PASS | `infra-aws/provider.tf:11-21` |
| S3 bucket | PASS | `main.tf:1-3` (+ public access block) |
| Least-privilege policy | PASS | `main.tf:14-23` `s3:GetObject` on `…/models/*` |
| fmt; no state tracked | UNVERIFIED / PASS | Terraform missing / `git ls-files` clean |
| IAM checklist (10) | PASS | `week-08 README:49-60` |
| Cost estimate and 2 architectures | PASS | `week-08 README:64-79`, `cout.py` |

### TP 9: Deliverables 13.5/14 + 4.5 = 18/20
| Requirement | Status | Evidence |
|---|---|---|
| `/metrics`, `/error` | PASS | `app/main.py:38-43` |
| Compose prometheus and grafana | PASS | `docker-compose.yml:28-42` |
| Scrape `api:8000` + `rule_files` | PASS | `monitoring/prometheus.yml:3-9` |
| `alerts.yml` HighErrorRate | PASS | `monitoring/alerts.yml:4-12` |
| Dashboard with 3 SLI panels + PromQL + capture | PASS | `api.json` panels (rps, 5xx, p95); `evidence/grafana-incident.png`; README:51-55 |
| Incident and postmortem | PASS | `week-09 README:76, 92-115` |

### TP 10: Deliverables 1/14 + 2.5 = 3.5/20
| Requirement | Status | Evidence |
|---|---|---|
| `security.yml` (gitleaks, trivy, SBOM) | FAIL | Not in `git ls-files` on `main`; only on `origin/tp/10-devsecops-gitops` |
| Security run with `sbom` artifact | FAIL | Only `CI` runs exist on this repo |
| `argocd/application.yaml` | FAIL | Absent on `main` |
| Argo CD Synced | FAIL | `applications` CRD not installed |
| Lab README | FAIL | Absent on `main` (1 pt for branch work existing) |

### TP 11: Deliverables 2/14 + 2.5 = 4.5/20
| Requirement | Status | Evidence |
|---|---|---|
| MLflow training | PARTIAL | `ml/train.py:8-13` logs param and metric, not the model |
| DVC | FAIL | No `.dvc`/`dvc.yaml` on `main` (`data/train.csv.dvc` only on branch) |
| `k8s/ollama.yaml` | FAIL | Branch only |
| `/ask` endpoint | FAIL | Not in `app/main.py` |
| MLflow capture and latency table | FAIL | Branch only |

### TP 12: Deliverables 7/14 + 2.5 = 9.5/20
| Requirement | Status | Evidence |
|---|---|---|
| Allowlist dispatcher | PASS | `agent/agent.py:5-18` (prefix match: weak, e.g. `kubectl get secret` is allowed) |
| Human approval | PASS (weak) | `agent.py:23`. `run_tool(approved=True)` can bypass it programmatically |
| Audit before acting | PASS | `agent.py:17` before `subprocess.run` |
| No secrets in LLM context | PASS (n/a) | No LLM in the `main` version |
| RBAC read-only | PASS | `k8s/rbac-agent.yaml:8-11` get/list on pods, pods/log, events |
| `can-i get pods` = yes / `delete` = no | FAIL / PASS | get = `no`, delete = `no` (RBAC not applied) |
| Audit log scenario and red-team table | FAIL | No lab README on `main` (branch only) |

---

## 4. Red Flags & Warnings
- **Copy without history of PRs:** 0 PRs on this repo. All review evidence lives in `Malkiouss/capstone-starter`.
- **Direct pushes to `main`:** 7c887bd, 27e32fc, 582afa6, all with non-conventional "Update …" messages.
- **Unreviewed merges:** no `APPROVED` review observed on the sampled upstream PRs.
- **TP 10–12 never merged into `main`:** a chain of PRs targeted feature branches instead of `main`.
- **Team balance (upstream authors):** MR Bader eddine 42, Malkiouss + Malki Oussama 39, jalal elhamri 3. No single author is above 80%.
- **Invalid YAML:** duplicate keys in `k8s/deployment.yaml:21-22, 26-29`. Strict kubectl validation may reject it.
- **Readiness probe** points to `/health` instead of `/ready`.
- **`.gitignore` gaps:** `kubeconfig*`, `*.pem`, `*.key`.
- **Agent allowlist** uses prefix matching, so `kubectl get secret …` is permitted.
- **Action versions:** checkout@v4, setup-python@v5 and upload-artifact@v4 are not deprecated (the README notes newer majors exist).

## 5. Prioritised Action Checklist for the Student
1. Add `kubeconfig*`, `*.pem` and `*.key` to `.gitignore`.
2. Stop pushing to `main`. Enable branch protection: PR required, 1 approval, status check `test`, no force push.
3. Open PRs `tp/10-devsecops-gitops` → `main` (it contains TP10–12) and get an **APPROVED** review from another member.
4. Fix `k8s/deployment.yaml`:
   - Remove the duplicate `imagePullPolicy`/`ports`.
   - Set `readinessProbe.httpGet.path: /ready`.
5. Align `k8s/config.yaml` (`api-config`, `api-secret`, `LOG_LEVEL`) and `k8s/hpa.yaml` (max 5, 70%), or justify the deviations in the README.
6. Fill `ROLES.md` with four named people.
7. Restrict the agent allowlist to explicit resources (exclude `secret`), and apply `k8s/rbac-agent.yaml` for the demo.
8. Add a `/ready` test. Log the model in `ml/train.py` (`mlflow.sklearn.log_model`).
9. Add `/infra/` to CODEOWNERS. Use Conventional Commit messages.

## 6. Manual Verification List for the Instructor
| Item | How to check |
|---|---|
| Branch protection / required check `test` | Repo Settings → Branches/Rules (admin), or `gh api repos/elhamrijalal51-cmyk/capstone-starter/branches/main/protection` with a token |
| GHCR package | `https://github.com/elhamrijalal51-cmyk?tab=packages` |
| Notion board + lead time | Ask for the screenshot / link (TP1) |
| Team ownership | Confirm whether this repo or `Malkiouss/capstone-starter` is the official team repo, and who the 4 members are |
| Terraform fmt/validate, Helm lint | Run on a machine with `terraform`/`tofu` and `helm` |
| Live cluster demo (TP5/6/10/12) | Ask the team to apply `k8s/`, show `kubectl get pods,hpa`, Argo CD `Synced`, `kubectl auth can-i` |
| TP10–12 branch content | `git diff main...origin/tp/11-mlops-llmops --stat` (or upstream PRs #21–#23) if partial credit is considered |

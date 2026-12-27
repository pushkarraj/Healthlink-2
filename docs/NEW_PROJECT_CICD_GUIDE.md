# New Project → CI/CD to Google Cloud Run (GitHub Actions)

End-to-end setup for a Python (FastAPI) service: tests on every PR, build + deploy to
Cloud Run on every push to `main`. No long-lived keys — GitHub signs in to GCP with
OIDC (Workload Identity Federation). App secrets live in GCP Secret Manager.

```
PR ──► GitHub Actions: test
push main ──► test ──► docker build ──► Artifact Registry ──► Cloud Run ──► health check
                         ▲ auth via OIDC (no JSON key)
```

---

## 0. Prerequisites

Install and log in:

```bash
gcloud --version && gcloud auth login
gh --version && gh auth login
docker --version          # Docker Desktop running
```

## 1. Fill in these shell variables (used by every command below)

Paste into your terminal and edit the values. **Never put real secret values here.**

```bash
export PROJECT_ID="my-gcp-project-id"         # gcloud projects list
export REGION="us-central1"
export SERVICE="myapp"                         # Cloud Run service name
export AR_REPO="myapp"                         # Artifact Registry repo name
export GITHUB_REPO="my-github-user/myapp"      # owner/repo, exact case

export DEPLOYER_SA="github-deployer@${PROJECT_ID}.iam.gserviceaccount.com"
export RUNTIME_SA="${SERVICE}-runtime@${PROJECT_ID}.iam.gserviceaccount.com"
export PROJECT_NUMBER=$(gcloud projects describe "$PROJECT_ID" --format='value(projectNumber)')

gcloud config set project "$PROJECT_ID"
```

> zsh tip: never paste placeholders like `<SERVICE_ACCOUNT>` literally — `<` is a
> redirect and you get `no such file or directory`.

---

## 2. Create the project skeleton

```bash
mkdir myapp && cd myapp
git init -b main
python3.12 -m venv .venv && source .venv/bin/activate
mkdir -p app tests .github/workflows
```

### `requirements.txt`

```text
fastapi>=0.115.0
uvicorn[standard]>=0.30.0
pydantic-settings>=2.2.0
httpx>=0.28.0
pytest>=8.0.0
```

### `app/settings.py`

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        extra="ignore",
        env_ignore_empty=True,  # unset GitHub vars arrive as "" — fall back to defaults
    )

    log_level: str = "INFO"
    database_url: str = "sqlite:///./data/app.db"
    api_key: str = ""  # real value comes from Secret Manager in Cloud Run


settings = Settings()
```

### `app/main.py`

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/api/v1/health")
def health():
    return {"status": "healthy"}
```

### `tests/test_health.py`

```python
from fastapi.testclient import TestClient

from app.main import app


def test_health():
    r = TestClient(app).get("/api/v1/health")
    assert r.status_code == 200
    assert r.json()["status"] == "healthy"
```

Files named `test_*.py` must be real pytest tests. Scripts that call a live server go in
a file pytest won't collect (e.g. `tests/e2e_smoke.py`).

### `Dockerfile`

Cloud Run sends traffic to `$PORT` (default **8080**). Listen on it — don't hardcode.

```dockerfile
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 PIP_NO_CACHE_DIR=1
WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .
RUN useradd -m -u 1000 app && chown -R app:app /app
USER app

CMD exec uvicorn app.main:app --host 0.0.0.0 --port ${PORT:-8080}
```

### `.dockerignore` (required — otherwise `COPY . .` bakes secrets into the image)

```text
.env
.env.*
.venv
.git
.github
__pycache__
*.pyc
.DS_Store
tests
docs
```

### `.gitignore`

```text
.env
.venv
__pycache__
*.db
.DS_Store
```

Check locally:

```bash
pip install -r requirements.txt
pytest -q
docker build -t myapp:local .
docker run --rm -p 8080:8080 myapp:local      # then: curl localhost:8080/api/v1/health
```

Push to GitHub:

```bash
gh repo create "$GITHUB_REPO" --private --source=. --remote=origin
git add . && git commit -m "Initial commit" && git push -u origin main
```

---

## 3. GCP setup (run once per project)

### 3.1 Enable APIs

```bash
gcloud services enable \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  iam.googleapis.com \
  iamcredentials.googleapis.com \
  sts.googleapis.com
```

### 3.2 Artifact Registry repo (Container Registry `gcr.io` is shut down — don't use it)

```bash
gcloud artifacts repositories create "$AR_REPO" \
  --repository-format=docker --location="$REGION"
```

### 3.3 Service accounts

- **Deployer**: used by GitHub Actions to push images and deploy.
- **Runtime**: the identity the running app uses (reads secrets).

```bash
gcloud iam service-accounts create github-deployer --display-name="GitHub deployer"
gcloud iam service-accounts create "${SERVICE}-runtime" --display-name="${SERVICE} runtime"

# Deployer: manage Cloud Run
gcloud projects add-iam-policy-binding "$PROJECT_ID" \
  --member="serviceAccount:${DEPLOYER_SA}" --role="roles/run.admin"

# Deployer: push images to this repo only
gcloud artifacts repositories add-iam-policy-binding "$AR_REPO" --location="$REGION" \
  --member="serviceAccount:${DEPLOYER_SA}" --role="roles/artifactregistry.writer"

# Deployer: allowed to deploy services that run as the runtime SA
gcloud iam service-accounts add-iam-policy-binding "$RUNTIME_SA" \
  --member="serviceAccount:${DEPLOYER_SA}" --role="roles/iam.serviceAccountUser"
```

### 3.4 Workload Identity Federation (GitHub OIDC → GCP, no JSON keys)

```bash
gcloud iam workload-identity-pools create github \
  --location=global --display-name="GitHub Actions"

gcloud iam workload-identity-pools providers create-oidc github \
  --location=global --workload-identity-pool=github \
  --issuer-uri="https://token.actions.githubusercontent.com" \
  --attribute-mapping="google.subject=assertion.sub,attribute.repository=assertion.repository,attribute.ref=assertion.ref" \
  --attribute-condition="assertion.repository=='${GITHUB_REPO}'"

# Only this GitHub repo may act as the deployer SA
gcloud iam service-accounts add-iam-policy-binding "$DEPLOYER_SA" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/attribute.repository/${GITHUB_REPO}"

# Value for the GCP_WIF_PROVIDER GitHub variable:
echo "projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/providers/github"
```

### 3.5 App secrets in Secret Manager

`read -s` keeps the value out of your shell history and screen.

```bash
read -s "VAL?API_KEY value: "      # zsh   (bash: read -s -p "API_KEY value: " VAL)
printf '%s' "$VAL" | gcloud secrets create API_KEY --data-file=-
unset VAL

gcloud secrets add-iam-policy-binding API_KEY \
  --member="serviceAccount:${RUNTIME_SA}" --role="roles/secretmanager.secretAccessor"
```

Repeat for each secret. To rotate later:
`printf '%s' "$VAL" | gcloud secrets versions add API_KEY --data-file=-`

---

## 4. GitHub variables and secrets

With WIF, **GitHub needs no GCP secrets at all**. Put non-sensitive config in
**variables**; real app secrets stay in Secret Manager (step 3.5).

```bash
gh variable set GCP_PROJECT_ID   --body "$PROJECT_ID"
gh variable set GCP_REGION       --body "$REGION"
gh variable set AR_REPO          --body "$AR_REPO"
gh variable set SERVICE_NAME     --body "$SERVICE"
gh variable set GCP_DEPLOYER_SA  --body "$DEPLOYER_SA"
gh variable set GCP_RUNTIME_SA   --body "$RUNTIME_SA"
gh variable set GCP_WIF_PROVIDER --body "projects/${PROJECT_NUMBER}/locations/global/workloadIdentityPools/github/providers/github"

# App config (optional — code defaults are used when unset)
gh variable set LOG_LEVEL        --body "INFO"
gh variable set DATABASE_URL     --body "sqlite:///./data/app.db"

gh variable list
```

| Name | Type | Example | Used for |
|---|---|---|---|
| `GCP_PROJECT_ID` | variable | `my-gcp-project-id` | image path, deploy |
| `GCP_REGION` | variable | `us-central1` | AR host, Cloud Run region |
| `AR_REPO` | variable | `myapp` | image path |
| `SERVICE_NAME` | variable | `myapp` | Cloud Run service |
| `GCP_DEPLOYER_SA` | variable | `github-deployer@…` | OIDC login |
| `GCP_RUNTIME_SA` | variable | `myapp-runtime@…` | identity of running app |
| `GCP_WIF_PROVIDER` | variable | `projects/123/locations/global/…/providers/github` | OIDC login |
| `LOG_LEVEL`, `DATABASE_URL` | variable | `INFO` | app config |
| `API_KEY` | **GCP Secret Manager** | — | mounted into Cloud Run |

Only add a GitHub **secret** if tests truly need one: `gh secret set NAME` (prompts, hidden).
Make sure the workflow reads it as `secrets.NAME`, not `vars.NAME` — a mismatch silently
gives an empty string.

---

## 5. Workflow — `.github/workflows/deploy.yaml`

```yaml
name: CI/CD

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: true

env:
  REGION: ${{ vars.GCP_REGION }}
  SERVICE: ${{ vars.SERVICE_NAME }}
  IMAGE: ${{ vars.GCP_REGION }}-docker.pkg.dev/${{ vars.GCP_PROJECT_ID }}/${{ vars.AR_REPO }}/${{ vars.SERVICE_NAME }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt
      - run: pytest -v            # no "|| true" — a failing test must block the deploy

  deploy:
    needs: test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write             # required for OIDC
    steps:
      - uses: actions/checkout@v5

      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WIF_PROVIDER }}
          service_account: ${{ vars.GCP_DEPLOYER_SA }}

      - uses: google-github-actions/setup-gcloud@v3

      - run: gcloud auth configure-docker "${REGION}-docker.pkg.dev" --quiet

      - name: Build and push
        run: |
          docker build -t "$IMAGE:${{ github.sha }}" .
          docker push "$IMAGE:${{ github.sha }}"

      - name: Deploy
        run: |
          gcloud run deploy "$SERVICE" \
            --image "$IMAGE:${{ github.sha }}" \
            --region "$REGION" \
            --service-account "${{ vars.GCP_RUNTIME_SA }}" \
            --allow-unauthenticated \
            --memory 1Gi --cpu 1 --max-instances 3 --min-instances 0 \
            --set-env-vars "LOG_LEVEL=${{ vars.LOG_LEVEL }},DATABASE_URL=${{ vars.DATABASE_URL }}" \
            --set-secrets "API_KEY=API_KEY:latest"

      - name: Health check
        run: |
          URL=$(gcloud run services describe "$SERVICE" --region "$REGION" --format 'value(status.url)')
          echo "Deployed: $URL"
          curl -fsS --retry 5 --retry-delay 5 --retry-all-errors "$URL/api/v1/health"
```

> Every file in `.github/workflows/` must be a valid workflow (needs a `jobs:` block),
> or GitHub fails it on every push. Validate with `gh workflow view <file>` or
> [actionlint](https://github.com/rhysd/actionlint).

---

## 6. Ship it

```bash
git checkout -b feature/cicd
git add . && git commit -m "Add CI/CD"
git push -u origin feature/cicd
gh pr create --base main --fill       # --base main, or the test job won't trigger
gh pr checks --watch                  # test job runs
gh pr merge --squash                  # push to main → build + deploy
gh run watch                          # follow the deploy
```

Optional — require the test check before merging:

```bash
gh api -X PUT "repos/${GITHUB_REPO}/branches/main/protection" --input - <<'EOF'
{"required_status_checks":{"strict":true,"contexts":["test"]},
 "enforce_admins":false,"required_pull_request_reviews":null,"restrictions":null}
EOF
```

---

## 7. Verify / inspect

```bash
gcloud run services describe "$SERVICE" --region "$REGION" --format 'value(status.url)'
gcloud run services logs read "$SERVICE" --region "$REGION" --limit 50
gcloud artifacts docker images list "${REGION}-docker.pkg.dev/${PROJECT_ID}/${AR_REPO}"
gh run list --limit 5
gh run view <run-id> --log-failed
```

---

## 8. Troubleshooting (errors seen in practice)

| Symptom | Cause | Fix |
|---|---|---|
| `Permission 'artifactregistry.repositories.uploadArtifacts' denied … repositories/gcr.io` | Pushing to `gcr.io` (shut down) or deployer lacks writer | Use `REGION-docker.pkg.dev/...`; step 3.2 + writer binding in 3.3 |
| `container failed to start and listen on the port PORT=8080` | App hardcodes port 8000 | `--port ${PORT:-8080}` in CMD, or `gcloud run deploy --port 8000` |
| Workflow fails in 0s, "workflow file issue" | Invalid YAML / missing `jobs:` in some workflow file | Fix or delete that file |
| PR shows "No checks reported" | PR base isn't `main` | `gh pr edit <n> --base main` |
| Tests pass in CI but app is broken | `pytest … \|\| true` hides failures | Remove `\|\| true` |
| Settings empty in CI / Cloud Run | `vars.X` not set → `""` overrides defaults; or secret read as `vars.` | `env_ignore_empty=True`; set the variable; match `secrets.` vs `vars.` |
| `fixture 'xyz' not found` | Live-server script named `test_*.py` collected by pytest | Rename it so pytest skips it |
| `Permission denied on secret` at startup | Runtime SA lacks `secretAccessor` | Binding in step 3.5 |
| `iam.serviceAccounts.actAs` denied | Deployer can't use runtime SA | `serviceAccountUser` binding in 3.3 |
| `SSL: CERTIFICATE_VERIFY_FAILED` only in local Docker | Corporate TLS inspection | Local only — doesn't affect Cloud Run |
| `.env` found inside image | No `.dockerignore` | Add it (step 2); rotate any leaked keys |

### Notes

- **SQLite on Cloud Run is ephemeral**: data resets on every restart, and each instance
  has its own copy. Use Cloud SQL (Postgres) once data must persist.
- **Delete old JSON keys** once WIF works: `gcloud iam service-accounts keys list
  --iam-account "$DEPLOYER_SA"` → `keys delete <id>`, and remove any `GCP_SA_KEY` GitHub secret.

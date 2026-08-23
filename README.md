# GitHub-ProjectX — Hodlyholdings Power Platform CICD Demo

This repository demonstrates a complete **GitHub Actions CI/CD pipeline** for Microsoft Power Platform solutions at Hodlyholdings. It covers the full lifecycle: export from a development environment, source-control the unpacked solution, and deploy managed solutions to test and production environments.

---

## Repository Structure

```
.
├── .github/
│   └── workflows/
│       ├── export-and-branch.yml   # Export solution from dev and open a PR
│       └── deploy-solution.yml     # Pack and deploy solution to test/prod
├── deployment-settings/
│   ├── test.json                   # Environment variables & connection refs for test
│   └── prod.json                   # Environment variables & connection refs for prod
├── solution-config.json            # Solution metadata & secret-name reference
└── solutions/
    └── <SolutionName>/             # Unpacked solution source (created by export workflow)
```

---

## Prerequisites

| Requirement | Details |
|---|---|
| Power Platform service principal | App registration in Azure AD with `Dynamics CRM user_impersonation` permission |
| GitHub Environments | `development`, `test`, and `production` configured in repository Settings → Environments |
| Repository Secrets | See table below |

### Required Secrets

| Secret | Description |
|---|---|
| `CLIENT_ID` | Azure AD application (client) ID |
| `CLIENT_SECRET` | Azure AD client secret |
| `TENANT_ID` | Azure AD tenant ID |
| `TEST_ENVIRONMENT_URL` | URL of the test Power Platform environment (e.g. `https://org.crm.dynamics.com`) |
| `PROD_ENVIRONMENT_URL` | URL of the production Power Platform environment |

> The development environment URL is supplied as a workflow input at run-time and does not need to be stored as a secret.

---

## Workflows

### 1. Export and Branch (`export-and-branch.yml`)

Triggered **manually** via `workflow_dispatch`.

**What it does:**
1. Authenticates to the dev environment using the service principal.
2. Exports the solution in both **unmanaged** and **managed** formats.
3. Unpacks the unmanaged zip into source-controlled YAML/XML files under `solutions/<SolutionName>/`.
4. Opens a pull request with the exported changes for peer review.

**How to run:**
- Go to **Actions → Export Power Platform Solution → Run workflow**.
- Provide the solution name (e.g. `HodlyholdingsCore`) and the dev environment URL.

---

### 2. Deploy Solution (`deploy-solution.yml`)

Triggered automatically on **push to `main`** when files under `solutions/` change, or **manually** via `workflow_dispatch`.

**Jobs:**

| Job | Trigger | Environment | Notes |
|---|---|---|---|
| `build` | Always | — | Packs unmanaged source into managed & unmanaged ZIPs |
| `deploy-to-test` | Push to main or `target_environment=test` | `test` | Imports managed solution; uses `deployment-settings/test.json` |
| `deploy-to-prod` | `target_environment=prod` (manual only) | `production` | Requires `deploy-to-test` to succeed first |

**How to run a production deployment:**
- Go to **Actions → Deploy Power Platform Solution → Run workflow**.
- Set `target_environment` to `prod` and provide the solution name.

---

## Deployment Settings

Each environment has a corresponding file in `deployment-settings/` that maps Power Platform **environment variables** and **connection references** to environment-specific values. Update these files when environment URLs or connection IDs change.

```jsonc
// deployment-settings/test.json (example)
{
  "EnvironmentVariables": [
    { "SchemaName": "hodlyholdings_ServiceEndpointUrl", "Value": "https://test-api.hodlyholdings.internal" }
  ],
  "ConnectionReferences": [
    { "LogicalName": "hodlyholdings_sharedoffice365_", "ConnectionId": "<replace-with-connection-id>", ... }
  ]
}
```

> **Important:** `ConnectionId` values must be updated with real connection IDs before deploying to a new environment.

---

## Contributing

1. Make solution changes in your **developer sandbox**.
2. Run the **Export and Branch** workflow to pull the latest changes into source control.
3. Review and merge the generated PR.
4. The **Deploy Solution** workflow automatically deploys to test on merge.
5. Trigger a manual production deployment when the test verification is complete.
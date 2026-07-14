# Who Is Who — Architectural Overview

## Summary

A containerized internal web application that gamifies colleague discovery. Runs fully locally via Docker Compose, deploys to Azure Web App with `dev` and `production` slots via GitHub Actions. No separate container registry or database server needed.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                        CLIENT                           │
│                    React SPA (Vite)                     │
│         Profile · Search · Quiz · New Joiners           │
└────────────────────────┬────────────────────────────────┘
                         │ HTTPS / REST
┌────────────────────────▼────────────────────────────────┐
│                      BACKEND                            │
│                    FastAPI (Python)                     │
│      Auth · Profiles · Search · Quiz · Integrations    │
└──────────┬──────────────────────────┬───────────────────┘
           │                          │
┌──────────▼──────────────────────────▼───────────────────┐
│               Azure Storage Account                     │
│   Table Storage (profiles)  +  Blob Storage (photos)   │
│   Local: Azurite emulator                               │
└─────────────────────────────────────────────────────────┘
```

---

## Component Breakdown

### Frontend — React (Vite + TypeScript)

| Page | Description |
|---|---|
| Profile page | View and edit your own card (photo, hobbies, team, etc.) |
| Search page | Soundex / fuzzy name search + filter by characteristics |
| New joiners | Dashboard of recent hires with start date countdown |
| Quiz page | Plug-in mini-game modules (name↔photo, pet↔owner, T/F) |

Why React: extensible page routing makes it easy to drop in new mini-games or data views without touching the backend. Data engineers can build a new page as an isolated component.

### Backend — FastAPI (Python)

- `/profiles` — CRUD for profile data
- `/search` — fuzzy + soundex name search, characteristic filters
- `/quiz` — serve randomised question sets per game mode
- `/media` — upload/serve profile photos via blob storage
- `/integrations` — thin adapters for WHOZ, Odoo, TeamTailor (stubbed during hackathon)
- `/auth` — Azure Entra ID token validation via `msal`; local dev uses a bypass flag

### Database — Azure Table Storage

Replaces Cosmos DB. Table Storage is included in the same Storage Account as blob photos — no separate database service or server to manage.

Each profile is one table row with flexible columns (Table Storage is schemaless beyond the two required keys):

| PartitionKey | RowKey | display_name | team | hobbies | photo_url | ... |
|---|---|---|---|---|---|---|
| `profiles` | `simon.plancke@keyrus.com` | Simon Plancke | Data Engineering | `["cycling"]` | `https://...` | any field |

Adding new profile fields (pets, certifications, etc.) requires no schema migration — just write the new property.

Python SDK: `azure-data-tables` — same package and same calls for both local (Azurite) and Azure, only the connection string differs.

### File Storage — Azure Blob Storage

Profile photos stored in a private container; backend issues short-lived SAS URLs for reads. Local dev uses the same Azurite emulator as Table Storage.

### Auth — Azure Entra ID (SSO)

End-to-end login flow once SSO is wired up:

```
1. User hits the Web App URL
2. React (msal-react) detects no active session
     → redirects to Microsoft login (login.microsoftonline.com)
3. User logs in with their Keyrus Microsoft account
     (same account as Teams, Outlook — no new password)
4. Entra ID issues a JWT access token → redirects back to the app
5. React attaches the token to every API call:
       Authorization: Bearer <token>
6. FastAPI validates the token signature against Entra ID's public keys
     (no secret needed for validation — keys are public)
7. FastAPI extracts the user's email from the token claims
     → used as the Table Storage RowKey
8. Backend enforces: you can only edit the profile where RowKey == your email
```

**On first login — auto-populate from Microsoft Graph:**
The backend calls the Graph API (`/me`) using the same bearer token the user already has. This pulls display name, department, manager, and profile photo from the directory automatically. The user only needs to add personal extras (hobbies, pet, etc.).

**Group-based roles (post-hackathon):**
Azure AD group membership is included in the token claims — no extra infrastructure needed to add admin roles later (e.g., managing new joiner profiles).

**App Registration setup in Azure Portal:**
```
Entra ID → App Registrations → New Registration
  ├── Redirect URIs:
  │     https://<app>.azurewebsites.net/auth/callback       ← production slot
  │     https://<app>-dev.azurewebsites.net/auth/callback   ← dev slot
  ├── API Permissions:
  │     Microsoft Graph → User.Read  (to call /me)
  └── Client secret → stored as Web App environment variable (not in code)
```

Both slot URLs must be registered — Entra ID blocks redirects to unregistered URIs.

During hackathon: `DEV_BYPASS_AUTH=true` env flag skips token validation and injects a mock user, so the team can build without an App Registration being ready.

---

## Local Development (Docker Compose)

```
docker-compose up
```

| Service | Image | Port |
|---|---|---|
| `frontend` | node:22-alpine (Vite dev server) | 5173 |
| `backend` | python:3.12-slim (uvicorn) | 8000 |
| `azurite` | mcr.microsoft.com/azure-storage/azurite | 10000–10002 |

Azurite is Microsoft's official Azure Storage emulator — it runs both Blob and Table Storage locally, replacing both MongoDB and MinIO from a typical setup.

Environment variables via `.env` (committed `.env.example`, gitignored `.env`):

```env
DEV_BYPASS_AUTH=true
AZURE_STORAGE_CONNECTION_STRING=DefaultEndpointsProtocol=http;AccountName=devstoreaccount1;AccountKey=Eby8vdM02xNOcqFlqUwJPLlmEtlCDXJ1OUzFT50uSRZ6IFsuFq2UVErCz4I6tq/K1SZFPTOtr/KBHBeksoGMGw==;BlobEndpoint=http://azurite:10000/devstoreaccount1;TableEndpoint=http://azurite:10002/devstoreaccount1;
```

No separate database container, no separate storage container — Azurite handles both.

---

## Azure Deployment

```
Azure Resource Group: rg-whoiswho
├── Azure Storage Account
│   ├── Table Storage: profiles
│   └── Blob Storage: profile-photos
├── Azure Web App (Linux container, Standard S1)
│   ├── production slot  ←  live app
│   └── dev slot         ←  next version under test
└── Azure Entra ID App Registration
    └── Redirect URIs: production URL + dev slot URL
```

**Why Standard S1:** deployment slots require Standard tier or above. S1 (~€55/month) is the minimum tier that supports them. No other services needed.

**Container registry — GHCR (if using GitHub):** Images are **private by default** when the source repository is private, which it should be for an internal project. GHCR visibility follows the repo's visibility setting — no extra configuration needed to keep them private. Because the images are private, the Azure Web App must be configured with GHCR credentials to pull them (a GitHub PAT with `packages:read` stored as a Web App app setting). Images are always tagged `:latest` — previous versions are overwritten, no version history kept.

**Container registry — ACR Basic (if using Azure DevOps):** See the CI/CD section below.

---

## CI/CD

The pipeline flow is the same regardless of which platform is used. The slot swap is the rollback mechanism — no image version history needed because the previous production image stays warm in the dev slot until the next deploy overwrites it.

```
┌─────────────────────────────────────────────────────────────────┐
│  Push to main branch                                            │
│    → Build Docker image                                         │
│    → Push to registry as :latest (overwrites previous)         │
│    → Deploy to  dev  slot  (Web App pulls new image)           │
│    → Run smoke tests against dev slot URL                       │
└────────────────────────────┬────────────────────────────────────┘
                             │  Manual approval
┌────────────────────────────▼────────────────────────────────────┐
│  Swap dev ↔ production                                          │
│    → Instant, zero-downtime                                     │
│    → Old production is now in the dev slot                      │
│    → If issues: swap back (old version is still warm)           │
└─────────────────────────────────────────────────────────────────┘
```

### Option A — GitHub Actions + GHCR (if code lives on GitHub)

**Required secrets:**
```
AZURE_WEBAPP_PUBLISH_PROFILE   # downloaded from Azure Portal
AZURE_STORAGE_CONNECTION_STRING
GHCR_TOKEN                     # GitHub PAT with packages:read/write
```

GHCR credentials must also be added to the Web App app settings so Azure can pull the private image:
```
DOCKER_REGISTRY_SERVER_URL      = https://ghcr.io
DOCKER_REGISTRY_SERVER_USERNAME = <github-username-or-org>
DOCKER_REGISTRY_SERVER_PASSWORD = <same PAT>
```

### Option B — Azure Pipelines + ACR Basic (recommended if code lives on Azure DevOps)

Since Keyrus already has an Azure DevOps Business license, Azure Pipelines is included at no extra cost. The only addition is **ACR Basic (~€5/month)**, which is the simplest registry to integrate with both Azure Pipelines and Azure Web App (both authenticate via a single Azure service connection — no PATs to manage).

To avoid keeping version history, configure an ACR lifecycle policy to auto-purge untagged images after 1 day:
```json
{
  "rules": [{
    "name": "purge-untagged",
    "action": { "type": "Delete" },
    "filters": { "tagStatus": "untagged", "ageDays": 1 }
  }]
}
```
Images are always pushed as `:latest`, so only one tagged image ever exists per service.

**Azure Pipelines service connections needed:**
```
Azure Resource Manager connection  → to deploy to Web App and swap slots
ACR connection                     → to push/pull images
```

Both are configured once in Azure DevOps → Project Settings → Service Connections, using the same Azure subscription — no secrets need to be copy-pasted manually.

---

## Hackathon Scope (4 hours)

The goal is a working end-to-end slice: add your profile, search for a colleague, play one quiz mode.

| Hour | Deliverable |
|---|---|
| 0–0.5 | `docker-compose up` with seeded dummy data; everyone can see the running app |
| 0.5–1.5 | Profile page: view, edit, upload photo |
| 1.5–2.5 | Search page: fuzzy name search + one characteristic filter |
| 2.5–3.5 | Quiz page: name ↔ photo matching mini-game |
| 3.5–4 | Pipeline deploy to Azure Web App dev slot; live demo |

**Split the team by vertical slice** — each person or pair owns one page end-to-end (frontend component + FastAPI router + Table Storage query). This avoids merge conflicts and keeps everyone unblocked.

**Stub the integrations** (WHOZ, Odoo, etc.) as static JSON fixtures. The adapter layer exists but returns mock data — real API calls are a post-hackathon extension.

---

## Extension Roadmap (post-hackathon)

- Keyrus SSO go-live (replace `DEV_BYPASS_AUTH`)
- Integration adapters: WHOZ (skills), TeamTailor (pre-populate new joiner profiles), Odoo, Unit4
- Additional mini-games (T/F, pet↔owner match)
- Leavers page
- Historical project / client search
- Role-based visibility (data policy: professional data vs self-entered personal data)

---

## Tech Stack at a Glance

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | React + Vite + TypeScript | Extensible, component-based, team can add pages independently |
| Backend | FastAPI (Python 3.12) | Python-native for data engineers, async, auto-docs |
| Database | Azure Table Storage | Free within the Storage Account, flexible schema, no server to manage |
| Storage | Azure Blob Storage / Azurite | Same SDK locally and in Azure; Azurite also covers Table Storage locally |
| Auth | Azure Entra ID (MSAL) | Keyrus SSO, dev bypass for hackathon |
| Containers | Docker + Docker Compose | Single command local setup |
| Registry | GHCR (GitHub) or ACR Basic (Azure DevOps) | GHCR: free, private when repo is private; ACR Basic: ~€5/month, native Azure integration |
| CI/CD | GitHub Actions or Azure Pipelines | Azure Pipelines included in existing Business license; both follow the same slot-swap flow |
| Hosting | Azure Web App S1 (Standard) | Supports deployment slots; ~€55/month total |

**Estimated monthly cost:**
- With GitHub Actions + GHCR: **~€57/month** (Web App S1 ~€55 + Storage ~€2)
- With Azure Pipelines + ACR Basic: **~€62/month** (Web App S1 ~€55 + Storage ~€2 + ACR ~€5)

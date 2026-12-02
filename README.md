# Editorzzz – Admin and Judge Console

The internal console for [Editorzzz](https://editorzzz.com), a contest platform for video and photo editors. Admins use it to create and run contests, approve results, moderate the community and manage users. Judges use it to score entries through a private link.

It consists of a Go (Gin) REST API and a Next.js dashboard. The user-facing app and API live in a separate repository: [editorzzz-mainserver](https://github.com/ayushmehta03/editorzzz-mainserver).

## Features

**Contest management**
- Create judge-based and vote-based contests, edit them, and browse upcoming, active and completed contests.
- Review judged contests and approve results. Approval completes the contest, makes its leaderboard live and adds each entrant's points to their profile score in one bulk write.
- Publish vote-based leaderboards, view submissions with their vote counts and adjust points where needed.

**Judging**
- Each judged contest gets a private judge link built from a random UUID.
- Judges are invited by email through Resend.
- Judges can view submissions, save scores and remarks, reject entries, and submit final scores, which locks them.

**Users and moderation**
- List and search users, ban or unban accounts, and set a user's hiring status.
- Review, open and resolve reports, and delete submissions.
- Create and manage the featured post shown in the main app.

**Dashboard**
- Platform statistics with charts (Recharts).

**Engineering**
- Admin-only routes protected by JWT and a role check (`admin`).
- Unit tests for slug generation, auth and role checks, and request validation.
- CI/CD with GitHub Actions, SonarCloud, Docker and Jenkins, plus a Kubernetes manifest (see [CI/CD](#cicd)).

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | Go 1.25, Gin |
| Database | MongoDB (official Go driver) |
| Auth | JWT with role-based access |
| Email | Resend API |
| Frontend | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| UI | Framer Motion, Recharts, lucide-react |
| Media | Cloudinary |
| CI/CD | GitHub Actions, SonarCloud, Docker (multi-arch), Jenkins |
| Orchestration | Kubernetes manifest |
| Hosting | Linux VPS, processes kept running with tmux |

## Project structure

```
editorzzAdmin/
├── backend/
│   ├── cmd/server/main.go          # Entry point: env, CORS, MongoDB, routes
│   ├── internal/
│   │   ├── controllers/            # Admin, judge, contest, vote and user handlers + tests
│   │   ├── database/               # MongoDB connection
│   │   ├── middleware/             # JWT auth and admin-only check
│   │   ├── models/                 # Admin, tournament and user models
│   │   ├── routes/                 # Auth, contest, judge, vote and user route groups
│   │   └── utils/                  # JWT helpers, judge invitation email
│   └── Dockerfile                  # Multi-stage build to a small Alpine image
├── client/editorzzz-adminc/
│   ├── app/                        # Dashboard, contests, judging, voting, users, reports pages
│   ├── components/                 # Contest cards, edit modal, protected route
│   ├── lib/                        # API client, Cloudinary upload
│   └── Dockerfile                  # Multi-stage Next.js build
├── deployment/
│   ├── JenkinsFile                 # Test, build and push pipeline
│   └── deployment.yml              # Kubernetes Deployment
└── .github/workflows/              # CI, SonarCloud and Docker workflows
```

## Getting started

### Prerequisites

- Go 1.25 or later
- Node.js 20 or later
- MongoDB (the same database as the main server)
- A Resend account for judge invitation emails

### Backend

```bash
cd backend
# create a .env file with the variables listed below
go mod download
go run ./cmd/server    # or: air  (hot reload)
```

The API starts on port `1001` unless `PORT` is set.

### Client

```bash
cd client/editorzzz-adminc
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:1001" > .env.local
npm run dev            # runs on http://localhost:4000
```

### Tests

```bash
cd backend
go test ./internal/controllers -v
```

## Environment variables

### Backend (`backend/.env`)

| Variable | Description |
| --- | --- |
| `MONGODB_URI` | MongoDB connection string |
| `DATABASE_NAME` | Database name |
| `JWT_SECRET` | Secret used to sign JWTs |
| `PORT` | API port (default `1001`) |
| `ENV` | Set to `production` to skip loading `.env` and read variables from the environment |
| `RESEND_API_KEY` | Resend API key for judge invitations |
| `EMAIL_FROM` | Sender address for judge invitations |

### Client (`client/editorzzz-adminc/.env.local`)

| Variable | Description |
| --- | --- |
| `NEXT_PUBLIC_API_URL` | Base URL of the admin API |

## API reference

Admin routes need an `Authorization: Bearer <token>` header from an account with the `admin` role.

### Auth (`/api/auth`)

| Method | Route | Description |
| --- | --- | --- |
| POST | `/login` | Admin login |
| GET | `/me` | Current admin from the token |

### Contests (`/api/admin`)

| Method | Route | Description |
| --- | --- | --- |
| POST | `/createtournament` | Create a judge-based contest and invite the judge |
| POST | `/create-vote-contest` | Create a vote-based contest |
| PUT | `/update-tournament/:id` | Edit a contest |
| GET | `/active-tournaments` | Active contests |
| GET | `/upcoming-tournaments` | Upcoming contests |
| GET | `/completed-tournaments` | Completed contests |
| GET | `/get-approveTournament` | Judged contests waiting for approval |
| GET | `/review/:id` | Review judged results |
| PUT | `/approve/:id` | Approve results and complete the contest |
| PUT | `/vote/approve/:id` | Publish a vote-based leaderboard |
| GET | `/leaderboard/:id` | Contest leaderboard |

### Voting (`/api/admin/vote`)

| Method | Route | Description |
| --- | --- | --- |
| GET | `/tournaments` | All vote-based contests |
| GET | `/submissions/:id` | Submissions with vote counts |
| POST | `/submissions/score/:submission_id` | Adjust a submission's points |
| GET | `/leaderboard/:id` | Vote leaderboard |
| GET | `/total-votes/:id` | Total votes in a contest |

### Users and moderation (`/api/admin`)

| Method | Route | Description |
| --- | --- | --- |
| GET | `/dashboard` | Platform statistics |
| GET | `/users` | All users |
| GET | `/users/search` | Search users by username |
| PATCH | `/users/:id/ban` | Ban or unban a user |
| PATCH | `/users/:id/hiring` | Update a user's hiring status |
| GET | `/reports` | All reports |
| GET | `/reports/:id` | Report details |
| PATCH | `/reports/:id/resolve` | Resolve a report |
| DELETE | `/submission/:id` | Delete a submission |
| POST | `/create-feature-post` | Create the featured post |
| GET | `/fetch-current-featurep` | Current featured post |

### Judging (`/judge`)

These routes do not use admin login. Access is controlled by the private judge slug in the invitation link.

| Method | Route | Description |
| --- | --- | --- |
| GET | `/:slug` | Open the judge panel for a contest |
| GET | `/:slug/submissions` | Submissions to score |
| POST | `/save-scores` | Save scores and remarks |
| POST | `/submissions/reject` | Reject a submission |
| POST | `/:slug/final-submit` | Submit and lock final scores |

## CI/CD

| Pipeline | Trigger | What it does |
| --- | --- | --- |
| Backend API CI (`controllers_test.yaml`) | Every push | Builds the Go backend and runs the controller tests |
| SonarCloud SAST (`sonar.yml`) | Push or pull request to `main` | Runs static analysis with a MongoDB 7 service container |
| Build and Push Docker Images (`docker_deploy.yml`) | After the SonarCloud workflow succeeds | Builds multi-arch (`linux/amd64`, `linux/arm64`) images for the backend and frontend with Buildx and pushes them to Docker Hub |
| Jenkins (`deployment/JenkinsFile`) | GitHub push | Runs backend unit tests in a Go container, builds both images tagged with the build number and `latest`, and pushes them to Docker Hub |

Docker images:
- Backend: `ayushmehta1/editorzzz-adminb`
- Frontend: `ayushmehta1/editorzzz-adminc`

## Deployment

Production runs on a Linux VPS. The admin API and the dashboard each run in their own tmux session, so they keep running after the SSH connection closes.

```bash
# API
tmux new -s editorzzz-admin-api
cd backend
go build -o editorzzz-admin ./cmd/server
ENV=production ./editorzzz-admin    # export the backend variables first
# detach with Ctrl+b, then d

# Dashboard
tmux new -s editorzzz-admin-web
cd client/editorzzz-adminc
npm ci && npm run build
npx next start -p 4000
# detach with Ctrl+b, then d
```

For container-based setups, the same services can run from the Docker images above. `deployment/deployment.yml` defines a Kubernetes Deployment with two replicas, running the backend (port 1001) and the dashboard (port 4000) with environment variables from a secret named `editorzzz-env`.

## Related

- [editorzzz-mainserver](https://github.com/ayushmehta03/editorzzz-mainserver) – user-facing app and API.

## Author

Ayush Mehta – [GitHub](https://github.com/ayushmehta03) · [LinkedIn](https://linkedin.com/in/ayush-mehta-7357ba314)

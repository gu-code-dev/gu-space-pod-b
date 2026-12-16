# GU-space

University chat for students and faculty: official email sign-in, channels, search and AI catch-up.

> Galgotias University · .NET Full Stack capstone · Build, Understand, Defend

## Contents

- [The problem](#the-problem)
- [What you will build](#what-you-will-build)
- [Why not just ask a chatbot?](#why-not-just-ask-a-chatbot)
- [AI in this project](#ai-in-this-project)
- [Tech stack](#tech-stack)
- [Quick start](#quick-start)
- [Solution structure](#solution-structure)
- [Your pod's variant](#your-pods-variant)
- [Explore ideas](#explore-ideas)
- [Documents](#documents)
- [Course coverage](#course-coverage)

---

## The problem

- Students and faculty run daily talk on personal WhatsApp groups.
- Faculty share personal phone numbers with hundreds of students.
- One class group mixes notices, doubts and jokes. A deadline sinks under a long scroll.
- People who leave the university keep the groups and their history.
- GU-space gives the university one chat app with separate spaces: faculty, students, training and more.
- People sign in with the university email and find anyone by name.

## What you will build

- **University email sign-in:** Only people in the directory with a university email can sign in.
- **People directory:** Admins import students and staff from a CSV file. Anyone can search it.
- **Spaces:** Separate spaces, such as Faculty, Students 2026, .NET Training or CSE. Each space has its own members, channels and admins.
- **Space access:** People join by rule (role, department, batch), by invite or freely. Space roles: admin, member and read-only.
- **Isolation:** People outside a space never see its channels, files or messages. Search and AI follow the same rule.
- **Direct and group messages:** One-to-one chats and small groups of up to 8 people.
- **Channels:** Each space holds open, private and announcement channels. Only faculty and admins post in announcement channels.
- **Auto spaces and channels:** The directory decides membership. A CSE third-year student joins the Students space and `#cse-y3` on first sign-in.
- **Messages and threads:** Text, thread replies, reactions, edits within 15 minutes and files up to 10 MB.
- **@mentions:** `@name`, `@channel` and `@here`. Only faculty and admins use `@channel` in large channels.
- **Search:** Word search across the messages you can read, with from, in, file and date filters.
- **Live updates:** SignalR pushes new messages, typing signs and read status to open screens.
- **Notifications:** Unread badges in the app and an email digest of missed mentions.
- **Moderation and records:** Report or hide a message, keep an audit log and export a channel.
- **AI catch-up:** Deadline cards, a ranked catch-up view and a short summary of busy channels.

## Why not just ask a chatbot?

- A chatbot cannot deliver a message to a whole class in real time.
- A chatbot cannot decide who may read a private channel.
- A chatbot cannot keep the Faculty space hidden from students.
- In GU-space, the database stores every message with its permissions.
- Search runs in SQL and returns only messages that the user can read.
- The LLM only summarizes and rewrites text. Counts and dates come from the database.

---

## AI in this project

| Feature | Approach | Why this approach |
|---|---|---|
| Message type: deadline, question, notice or chat | Trained: ML.NET text classification | Fast and offline. You can measure its accuracy. |
| Catch-up order | Trained: ML.NET FastTree on read and reply history | It learns from real use. It must beat newest first. |
| Flood alerts | Trained: ML.NET spike detection on messages per minute | It flags floods without reading the text |
| Catch-up summary | AI call: LLM summary, each point linked to its messages | People check each point with one click |
| Search in plain words | AI call: LLM turns a sentence into filter chips | SQL runs the search, not the LLM |
| Polite rewrite and Hindi-English translation | AI call: LLM drafts, the sender approves | LLMs handle language well |

- The LLM provider is a setting: Ollama (local and free), Azure OpenAI, OpenAI or a fake client.
- Tests and CI use the fake client. They need no key.
- Numbers come from the database or a trained model. The LLM never makes up a number.
- `AI_GUIDE.md` explains the models, the LLM calls and the AI-native UX rules.

## Tech stack

| Layer | Tools |
|---|---|
| Backend API | ASP.NET Core Web API on .NET 10 (LTS), controllers, Razor admin pages |
| Data | SQL Server 2022, EF Core, migrations, views, stored procedures |
| Validation and errors | FluentValidation, ProblemDetails, global exception middleware |
| Auth | JWT access tokens, refresh tokens, role and resource policies |
| Logging | Serilog with correlation ids |
| Messaging | RabbitMQ |
| Gateway | YARP reverse proxy |
| Machine learning | ML.NET, Microsoft.Extensions.ML |
| LLM | Microsoft.Extensions.AI (`IChatClient`) |
| Real time | ASP.NET Core SignalR, with a Redis backplane in M8 |
| Local email | Mailpit container for email digests |
| Frontend | Angular 22, TypeScript, RxJS, signals, Bootstrap 5 |
| Tests | xUnit, Moq, WebApplicationFactory, Testcontainers, Jasmine, Karma |
| Quality | dotnet format, SonarCloud or SonarQube, coverlet |
| DevOps | Docker, Docker Compose, GitHub Actions, GHCR, Kubernetes (kind or minikube) |
| Cloud (design only) | Azure |

---

## Quick start

```bash
git clone https://github.com/gu-code-dev/gu-space-pod-b.git
cd gu-space-pod-b
cp .env.example .env                    # set local passwords

docker compose --profile infra up -d    # SQL Server, RabbitMQ, Ollama
dotnet build
dotnet test

cd web/gu-space-web
npm ci
npx ng serve                            # http://localhost:4200
```

- The repo starts as a scaffold.
- Every project exists, builds and passes its first tests.
- The issues add the features, one milestone at a time.
- The Compose `full` profile works after you add the Dockerfiles.
- `DEVELOPMENT_GUIDE.md` has the full setup.

## Solution structure

```
GuSpace.sln
src/
  GuSpace.Domain/            entities, value objects, rules, events
  GuSpace.Application/       services, DTOs, validators, interfaces
  GuSpace.Infrastructure/    EF Core, repositories, RabbitMQ, ML and LLM clients
  GuSpace.Api/               controllers, middleware, auth, Razor admin pages
  GuSpace.NotifierService/ notifier service (reads mention events, sends email digests)
  GuSpace.Gateway/           YARP gateway
  GuSpace.ML/                model input and output classes
  GuSpace.ML.Trainer/        console app that trains and checks models
tools/GuSpace.DataGen/       data importer and generator
tests/
  GuSpace.UnitTests/
  GuSpace.IntegrationTests/
web/gu-space-web/          Angular app
models/                  trained model files
data/                    sample data
deploy/k8s/              Kubernetes manifests
docs/                    plans, reviews and logs
```

---

## Your pod's variant

- This repository belongs to **Pod B**.
- Your variant: **Read-confirmed notices**. Faculty see who has not read a notice. NotifierService sends reminders. Faculty can schedule messages.
- The other pod builds **Doubt queue for office hours** in its own repository.
- Both pods build the same core issues.

## Explore ideas

- **When:** Start only after faculty accept M6.
- **How many:** Pick at most two.

### Ideas

- Sign in with the university Google or Microsoft account through OpenID Connect.
- Send web push alerts from an installable PWA.
- Add voice notes with local speech-to-text through an ONNX model.
- Add a bot API, so the training portal can post notices into channels.
- Give outside trainers guest access to one space, from an approved partner email domain.

## Documents

| File | Use it for |
|---|---|
| `MILESTONES.md` | Key output, acceptance criteria and defense questions for each milestone |
| `POD_GUIDE.md` | Roles, ways of working, timeline and Q&A rules |
| `ISSUES_TRACKER.md` | All issues at a glance |
| `GITHUB_ISSUES.md` | Full text of each issue |
| `AI_GUIDE.md` | Trained models, LLM calls and AI-native UX rules |
| `CONTRIBUTING.md` | Branches, commits, PRs and coding rules |
| `DEVELOPMENT_GUIDE.md` | Setup and daily workflow |

## Course coverage

| Course modules | Where you use them |
|---|---|
| 1 to 2: C#, modern .NET | M1 domain model, data generator, async, LINQ, configuration |
| 3 to 4: Git, tooling | M1 branches, PR flow, CI, debugging exercises |
| 5: SQL | M2 schema, constraints, views, procedures, transactions, indexes |
| 6: ASP.NET Core, EF Core | M3 REST API, DTOs, versioning, concurrency, Razor admin |
| 7, 9, 10: Security, logging, SOLID | M4 JWT, policies, Serilog, patterns |
| 8: Testing | M4 onward, coverage gate in CI |
| 11 to 15: HTML, CSS, JS, TS, Angular | M6 Angular app and tests |
| 16 to 17: Integration, microservices | M7 end-to-end flow, NotifierService, gateway |
| 18: Docker, CI/CD, Kubernetes | M1 Compose and CI, M8 images, CD and Kubernetes |
| 19: Cloud | M8 cloud plan and cost |
| 20: OWASP | M4 and M8 security review, including the LLM Top 10 |
| 21: AI | M5 model training, M7 LLM features and AI-native UX |
| 22: Agile | Board, standups, PR reviews and retros |

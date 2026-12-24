# GU-space

University chat for students and faculty: official email sign-in, channels, search and AI catch-up.

> Galgotias University · .NET Full Stack capstone · Build, Understand, Defend

## Contents

- [Start here](#start-here)
- [Words you will see](#words-you-will-see)
- [The problem](#the-problem)
- [What you will build](#what-you-will-build)
- [The final demo as a story](#the-final-demo-as-a-story)
- [Why not just ask a chatbot?](#why-not-just-ask-a-chatbot)
- [The big picture](#the-big-picture)
- [One request, step by step](#one-request-step-by-step)
- [AI in this project](#ai-in-this-project)
- [Tech stack](#tech-stack)
- [Your first day](#your-first-day)
- [Solution structure](#solution-structure)
- [How you work on an issue](#how-you-work-on-an-issue)
- [The road: 8 milestones](#the-road-8-milestones)
- [Your pod's variant](#your-pods-variant)
- [Explore ideas](#explore-ideas)
- [Documents](#documents)
- [Course coverage](#course-coverage)

---

## Start here

- This repo holds your pod's capstone project: **GU-space**.
- Your pod builds it in 8 milestones, about one week each.
- Read this README first. It explains the words, the parts and your first day.
- Then read `POD_GUIDE.md` for roles and `CONTRIBUTING.md` for the PR rules.
- Then open issue #1 with your whole pod.

## Words you will see

- The word **project** has two meanings here. The table keeps them apart.

| Word | What it means | In this repo |
|---|---|---|
| Capstone project | The whole product your pod builds in 8 milestones | GU-space |
| Repo (repository) | The GitHub folder that holds all code, docs and issues | `gu-space-pod-b` |
| Pod | Your team of 4 or 5 students. The pod shares this repo | Pod B |
| Solution | One `.sln` file that lists every .NET project | `GuSpace.sln` |
| .NET project | One folder with a `.csproj` file. It builds one part of the system | `src/GuSpace.Api` |
| Layer | A group of .NET projects with one job, such as rules or database | Domain, Application, Infrastructure, Api |
| Issue | One task with a why, steps, files, tests and a done list | #1 to #38 |
| Milestone | A group of issues for one week, with a Q&A at the end | M1 to M8 |
| Branch | Your own line of work. It keeps `dev` safe until review | `feature/issue-4-domain-model` |
| PR (pull request) | Your request to merge a branch into `dev` | Opened on GitHub |
| CI | GitHub Actions builds and tests every PR | The green or red check |
| Maintainer | The person who reviews and merges PRs | Faculty, later a student co-maintainer too |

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

## The final demo as a story

- At the end, your pod shows the panel this story:

1. A faculty member signs in with a university email and finds a student by name.
2. The faculty member posts a lab deadline in `#cse-y3` and tags the class.
3. Every open student screen shows the message within 2 seconds.
4. The deadline card appears. The faculty member confirms the date.
5. A student opens catch-up. Each summary point links to its message.
6. Search finds the deadline from a plain sentence.
7. A non-member searches and never sees a private channel's message.
8. A student opens the app and never sees the Faculty space.
9. A hostile message fails to change the summary.

## Why not just ask a chatbot?

- A chatbot cannot deliver a message to a whole class in real time.
- A chatbot cannot decide who may read a private channel.
- A chatbot cannot keep the Faculty space hidden from students.
- In GU-space, the database stores every message with its permissions.
- Search runs in SQL and returns only messages that the user can read.
- The LLM only summarizes and rewrites text. Counts and dates come from the database.

---

## The big picture

```mermaid
flowchart LR
  U0(["Student"]) --> Web
  U1(["Faculty"]) --> Web
  U2(["DeptAdmin"]) --> Web
  U3(["Admin"]) --> Web
  Web["Angular web app"] --> GW["YARP gateway"]
  GW --> Api["GuSpace.Api"]
  GW --> Svc["GuSpace.NotifierService"]
  Api --> SQL[("SQL Server")]
  Api -- events --> MQ[["RabbitMQ"]] --> Svc
  Svc --> SQL2[("NotifierService database")]
  Api --> ML["trained ML.NET models"]
  Api --> LLM["LLM through IChatClient"]
```

- **Users** (Student, Faculty, DeptAdmin, Admin) open the Angular app in a browser.
- **The gateway** is the one front door. It sends each call to the right service.
- **GuSpace.Api** holds most features. It saves data in SQL Server.
- **GuSpace.NotifierService** is a separate service. It gets events through RabbitMQ.
- **Trained models** give numbers. **The LLM** helps only with words.

## One request, step by step

- This is the main path through the system. The end-to-end issue builds it.

1. The user starts at the compose box.
2. The call reaches `MessagesController`.
3. The message service runs the rules.
4. EF Core and SQL Server save the change.
5. The answer goes SignalR, back to every open screen.

```mermaid
sequenceDiagram
  participant U as Student
  participant W as the compose box
  participant A as MessagesController
  participant S as the message service
  participant D as EF Core and SQL Server
  U->>W: fill and submit
  W->>A: HTTP call with JWT
  A->>S: call the use case
  S->>D: save
  D-->>S: saved
  S-->>A: result
  A-->>W: 201 Created
  W-->>U: show the result
```

## AI in this project

| Feature | Approach | Why this approach |
|---|---|---|
| Message type: deadline, question, notice or chat | Trained: ML.NET text classification | Fast and offline. You can measure its accuracy. |
| Catch-up order | Trained: ML.NET FastTree on read and reply history | It learns from real use. It must beat newest first. |
| Flood alerts | Trained: ML.NET spike detection on messages per minute | It flags floods without reading the text |
| Catch-up summary | AI call: LLM summary, each point linked to its messages | People check each point with one click |
| Search in plain words | AI call: LLM turns a sentence into filter chips | SQL runs the search, not the LLM |
| Polite rewrite and Hindi-English translation | AI call: LLM drafts, the sender approves | LLMs handle language well |

- **Trained model:** you train it on data with ML.NET. It gives numbers, ranges and labels.
- **LLM call:** a language model turns words into fields or writes a sentence.
- The LLM provider is a setting: Ollama (local and free), Azure OpenAI, OpenAI or a fake client.
- Tests and CI use the fake client. They need no key.
- Numbers come from the database or a trained model. The LLM never makes up a number.
- `AI_GUIDE.md` explains the models, the LLM calls and the AI-native UX rules.

```mermaid
flowchart LR
  Q{"What does the feature need?"} -- a number or a label --> M["trained ML.NET model"]
  Q -- words --> L["LLM call"] --> C["your code checks the reply"]
```

## Tech stack

| Layer | Tools | What it does for you |
|---|---|---|
| Backend API | ASP.NET Core Web API on .NET 10 (LTS), controllers, Razor admin pages | Answers every request from the app |
| Data | SQL Server 2022, EF Core, migrations, views, stored procedures | Stores data and keeps it correct |
| Validation and errors | FluentValidation, ProblemDetails, global exception middleware | Rejects bad input with clear messages |
| Auth | JWT access tokens, refresh tokens, role and resource policies | Knows who you are and what you may do |
| Logging | Serilog with correlation ids | Records what happened, so you can find bugs |
| Messaging | RabbitMQ | Carries messages between services |
| Gateway | YARP reverse proxy | One front door for all services |
| Machine learning | ML.NET, Microsoft.Extensions.ML | Trains and runs your own models in C# |
| LLM | Microsoft.Extensions.AI (`IChatClient`) | Calls a language model for words, never numbers |
| Real time | ASP.NET Core SignalR, with a Redis backplane in M8 | Extra tool for this project |
| Local email | Mailpit container for email digests | Extra tool for this project |
| Frontend | Angular 22, TypeScript, RxJS, signals, Bootstrap 5 | The screens users see on phone and laptop |
| Tests | xUnit, Moq, WebApplicationFactory, Testcontainers, Jasmine, Karma | Prove the code works, on every PR |
| Quality | dotnet format, SonarCloud or SonarQube, coverlet | Check style, coverage and risky code |
| DevOps | Docker, Docker Compose, GitHub Actions, GHCR, Kubernetes (kind or minikube) | Build, ship and run the system the same way everywhere |
| Cloud (design only) | Azure | Where the system would run for real users |

---

## Your first day

1. **Install the tools**
   - Git, the .NET 10 SDK, Node.js 22.24.0 or later in the 22.x LTS line, and Docker Desktop.
   - Check with `dotnet --version`, `node --version` and `docker --version`.
2. **Get the code**
   - Run the clone commands below.
   - You should see the solution file and the `src` folder.
3. **Create your settings**
   - Copy `.env.example` to `.env`.
   - `.env` holds local passwords. Git never commits it.
4. **Start the databases**
   - Docker starts SQL Server, RabbitMQ and Ollama.
   - Wait until `docker compose ps` shows `healthy`.
5. **Build and test**
   - `dotnet build` should end with `0 Warning(s)` and `0 Error(s)`.
   - `dotnet test` should show every test as passed.
6. **Run the API**
   - Open http://localhost:5080/swagger.
   - You should see the Swagger page.
7. **Run the web app**
   - Open http://localhost:4200.
   - You should see the Angular start page.
8. **Pick your first issue**
   - Open the Issues tab. Start with #1 as a pod.
   - Read `CONTRIBUTING.md` before your first PR.

```bash
git clone https://github.com/gu-code-dev/gu-space-pod-b.git
cd gu-space-pod-b
cp .env.example .env                    # set local passwords

docker compose --profile infra up -d    # SQL Server, RabbitMQ, Ollama
docker compose ps                       # wait for "healthy"
dotnet build                            # expect 0 warnings, 0 errors
dotnet test                             # expect all tests passed

dotnet run --project src/GuSpace.Api        # terminal 1: http://localhost:5080/swagger

cd web/gu-space-web                       # terminal 2
npm ci
npx ng serve                            # http://localhost:4200
```

- The repo starts as a scaffold.
- Every .NET project exists, builds and passes its first tests.
- The issues add the features, one milestone at a time.
- The Compose `full` profile works after you add the Dockerfiles.
- `DEVELOPMENT_GUIDE.md` has the full setup and fixes for common problems.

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

- Each folder under `src/`, `tests/` and `tools/` is one **.NET project** with a `.csproj` file.
- The table shows the job of each one and what it may reference.

| .NET project | Its job | What goes inside | May reference |
|---|---|---|---|
| `GuSpace.Domain` | The business rules | Entities, value objects, enums, rules, events | Nothing |
| `GuSpace.Application` | The use cases | Services, DTOs, validators, interfaces | Domain |
| `GuSpace.Infrastructure` | Talks to the outside world | EF Core, repositories, RabbitMQ, ML and LLM clients | Application, ML |
| `GuSpace.Api` | Answers HTTP requests | Controllers, middleware, auth, Razor admin pages | Application, Infrastructure |
| `GuSpace.NotifierService` | Notifier service (reads mention events, sends email digests) | Message handlers, its own DbContext | Domain |
| `GuSpace.Gateway` | The single front door | YARP routes and clusters | Nothing |
| `GuSpace.ML` | Model input and output shapes | Input and output classes | Nothing |
| `GuSpace.ML.Trainer` | Trains and checks the models | Training commands, metrics, the quality gate | ML |
| `GuSpace.DataGen` | Makes and imports data | Import and generate commands | Domain |
| `GuSpace.UnitTests` | Fast tests with no database | xUnit and Moq tests | Domain, Application |
| `GuSpace.IntegrationTests` | Tests with a real API and database | WebApplicationFactory and Testcontainers tests | Api |

```mermaid
flowchart TB
  Api["GuSpace.Api"] --> App["GuSpace.Application"]
  Api --> Infra["GuSpace.Infrastructure"]
  Infra --> App
  App --> Dom["GuSpace.Domain"]
  Infra --> MLp["GuSpace.ML"]
  Trainer["GuSpace.ML.Trainer"] --> MLp
  Svc["GuSpace.NotifierService"] --> Dom
```

- Arrows point from the user to the used .NET project.
- `GuSpace.Domain` has no arrows out. It must stay free of EF Core, HTTP and other .NET projects.

---

## How you work on an issue

```mermaid
flowchart LR
  A["Pick an issue"] --> B["Create a branch from dev"]
  B --> C["Code + tests"] --> D["Run build, format, tests"]
  D --> E["Open a PR to dev"] --> F{"CI green?"}
  F -- no --> C
  F -- yes --> G["Maintainer reviews"] --> H{"Changes asked?"}
  H -- yes --> C
  H -- no --> I["Merge into dev"] --> J["Close the issue"]
```

1. Assign the issue to yourself on GitHub.
2. Create the branch named in the issue: `git switch dev && git pull && git switch -c <branch>`.
3. Write the code and the tests. Commit in small steps.
4. Run `dotnet build`, `dotnet format` and `dotnet test` before you push.
5. Open a PR to `dev`. Write `Closes #<number>` in the description.
6. Fix any red CI check and any review comment.
7. The maintainer merges. GitHub closes the issue.

## The road: 8 milestones

```mermaid
flowchart LR
  M1["M1 Scaffold"] --> M2["M2 Database"] --> M3["M3 REST API"] --> M4["M4 Security and tests"]
  M4 --> M5["M5 AI models"] --> M6["M6 Angular"] --> M7["M7 Integration and AI"] --> M8["M8 Production and demo"]
```

| Milestone | You build | You have at the end |
|---|---|---|
| M1 | Scaffold, Pipeline and Domain Model | A layered solution in Docker and CI, a chat domain model and one term of generated chat. |
| M2 | Database Design and Data | A schema for people, channels and messages, with word search, unread counts and a safe post. |
| M3 | REST API | A documented API for spaces and chat, with cursor paging, safe edits and permission-aware search. |
| M4 | Security, Testing, Logging and Clean Code | A secure, tested and observable backend that passes the quality gate. |
| M5 | AI I - Train and Serve the Models | Three trained models, served by the API and checked in CI. |
| M6 | Angular Front End | A responsive Angular chat app with spaces, channels, threads, @mentions and search. |
| M7 | Integration, Microservice and AI II | Live chat, a notifier service, and AI-native catch-up, search and rewrites. |
| M8 | Production Readiness and Demo | Images, CI/CD, Kubernetes with a Redis backplane, a cloud plan, a security review and the final demo. |

- `MILESTONES.md` lists the acceptance criteria and defense questions for each milestone.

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

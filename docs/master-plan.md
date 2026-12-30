# Project Hub: master plan

Version 3, 30 December 2026. This version sets the PO / BA's time, narrows when the AI Architect joins, and uses the course's own limits for the way of working. The working prototype and its functional guide show the screens. This file says what to build, how, and in what order.

**How to read the labels**

| Label | Meaning |
|---|---|
| **Decided** | Leonardo has chosen it. Change it only on purpose, and update this file |
| **Prototype** | It works this way in the prototype and has not been rejected. Treat it as the starting point |
| **Proposed** | A recommendation in this plan. It still needs a yes or no |
| **Open** | Nobody has chosen yet. See [section 16](#16-open-decisions) |

**Where to look**

| If you want to | Read |
|---|---|
| Understand the product | Sections 1 to 6 |
| Build it | Sections 7 to 14 |
| Know what to do next | Sections 15 and 16 |
| Give rules to an AI coding assistant | Section 17 |

---

# Part A. The product

## 1. What Project Hub is

A person describes a business need. Project Hub finds solutions the team has already built, helps the person combine reusable pieces into a new project, and sends it to Pre-sales. Pre-sales turns it into a team, hours, dates and a price, and decides what the client sees.

**The problem it solves**

- Clients don't know what already exists, so they ask for things from zero.
- Pre-sales rebuilds each estimate by hand in a spreadsheet.
- Nobody counts the needs that no solution covers.

**What makes it different**

- One path from the need to the estimate, with nothing typed twice.
- Reuse is backed by evidence: a piece is "Proven" because it runs in production, not because someone says so.
- No client sees a figure that Pre-sales did not release.
- Every number can be explained. AI never calculates an estimate.

**What it is not**

- Not a shopping cart (Decided). Projects are saved and can be sent together.
- Not a task manager (Decided). The plan shows how work moves, without task lists.

## 2. Who uses it

**Decided:** four roles. External and internal clients have the same rights for now, but stay separate so one can change later.

| Role | Who it is | What they do |
|---|---|---|
| External client | A person in a client company | Describes needs, builds puzzles, sends and follows requests |
| Internal client | A person inside the company | The same as an external client |
| Pre-sales | The person who estimates and prices | Positions, teams, dates, prices, and what the client sees |
| Admin | The owner of the catalog | Solutions, pieces, templates, rules, rates and calendar |

**What each role can see**

| Information | Clients | Pre-sales | Admin |
|---|---|---|---|
| Published solutions and their connections | Yes | Yes | Yes |
| Projects | Only their own | Once sent, plus their own | Once sent, plus their own |
| Requests | Only their own | All | All |
| Hours, weeks, team, dates and prices | Only what Pre-sales released | Yes | Yes |
| Rates and internal notes | Never | Yes | Yes |
| Change catalog, rules and rates | No | No | Yes |

The client rows are **Decided**. The Admin column follows the **prototype**.

## 3. The main journey

**Decided:** this happy path was approved on 29 December 2026.

```mermaid
flowchart TB
    A[1. Describe the need] --> B[2. Add context, answer a few questions]
    B --> C[3. Confirm needs: Must or Should]
    C --> D[4. Compare ranked solutions]
    D --> E[5. Build the puzzle]
    E --> F[6. Review what is missing]
    F --> G[7. Read the Idea Blueprint]
    G --> H[8. Send to Pre-sales]
    H --> I[9. Pre-sales estimates and plans]
    I --> J[10. Pre-sales chooses what to release]
    J --> K[11. Client reads the returned version]
    K -->|changes the project| E
```

Steps 1 to 4 are called **Guide me**. A person can also start from an existing solution, from a template or from an empty puzzle. All four starts lead to the same puzzle.

**A short AI interview in Guide me (Decided, 30 December 2026).** In step 2, the AI asks the client follow-up questions about their need only. It never asks about, or mentions, team, effort, dates of delivery or price. Section 11 has its rules.

**When nothing fits (Decided).** If every result is weak, the page says "Nothing we've built covers this yet". It starts a puzzle with the known and new pieces, shows no size, and proposes a discovery phase. The missing need is counted for Admin.

**Other journeys**

- **Pre-sales on their own.** Create an estimate from scratch, for a client, a prospect or internal use, and share it later.
- **Explore.** Browse solutions and see how they connect through shared pieces.
- **Maintain the catalog.** Admin adds pieces and solutions without a developer.

## 4. Features

"Release" is **proposed**. Section 15 gives the build order.

| Area | What it includes | Release |
|---|---|---|
| Sign-in and access | Microsoft and Google login, invitations, roles, organizations | 1 |
| Home | Introduces the product and leads to search or Guide me | 1 |
| Solutions | Search, filters by type, challenge and status, chips by need, detail page with reusable pieces, likes | 1 |
| Guide me | Free text, context, short AI interview, confirmed needs, ranked results, Solution DNA sliders | 1 |
| Puzzle | Add, connect, undo, fill in details, add something not listed | 1 |
| Idea Blueprint | Goal, scope, first user stories, open questions | 1 |
| My projects | Saved projects, continue where you left off, send together | 1 |
| Requests | Follow the status and read the returned version | 1 |
| Pre-sales workspace | Received requests and own estimates, positions, discovery team, scenarios, plan, return | 1 |
| Excel export | The whole request, with live formulas | 1 |
| Admin | Solutions, pieces, templates, rules, rates, calendar, notices, change log | 1 |
| Connections and Insights | How solutions connect, heatmap, missing needs | 2 |
| Pictures and video | Real media on solution pages, uploaded in Admin | 2 |
| Way of working | A Pre-sales tab: AI interview, six scores, four suggestions, named owners with a light RACI | 2 |
| AI chat | Do the same things by conversation | 2, likely |
| Microsoft Project export | The plan as an XML file | Later |
| Proposal document, margin and discount | A PDF or Word proposal, with price adjustments | Later |
| MCP server | Lets outside AI assistants search the catalog | Optional |

## 5. Product rules

### Pieces and the puzzle

- **Pieces are reusable modules**, such as "Email intake" or "Approval workflow". The prototype has 25, in six families.
- **Each piece says what it takes and what it gives**: files, data, text, signed-in user, access rules or events. The connector shape shows the type, and only matching shapes join. Loops are not allowed.
- **Each piece has its own questions.** "Not sure yet" is always a valid answer and becomes an open question.
- **Evidence is calculated**, never typed:

| Level | Condition |
|---|---|
| Proven | Runs in at least 2 solutions in production |
| Adaptable | Built before, needs work to reuse |
| New | Nobody has built it |

- **Errors stop a request; warnings travel with it.** Nothing ever stops saving. When required details are missing, the person answers them on the send page or leaves them for Pre-sales.
- **Life of a piece:** draft, in review, published, retired. A piece in use cannot be deleted. Solutions are published or hidden.

### Matching

Matching uses fixed rules, not AI. The figures below are Admin settings and are **not validated yet**.

1. Each confirmed need weighs 2 points if Must, 1 if Should.
2. A solution covers a need when it contains the pieces that answer it. Coverage is covered points divided by total points.
3. Coverage sets the strength:

| Strength | Condition |
|---|---|
| Strong | At least 75%, with every Must covered |
| Partial | At least 50%, with no more than one Must missing |
| Weak | Everything else |

4. **Solution DNA (Decided: keep it)** only reorders solutions of the same strength. Its six sliders are speed to implement, automation level, Microsoft integration, ease of use, scalability and customization.
5. "This may already exist" appears when a published solution has at least 50% of a puzzle's pieces, from three different pieces on.

### Estimates

**Decided:** the method mirrors the Pre-sales spreadsheet. Only Pre-sales and Admin see it.

- **Rate cards.** Hourly rate per position. A position is a skill and a level: 10 skills at 3 levels, plus Entry level, which makes 31. Several cards can exist, for example one per client type. The new positions below are added to these.
- **Calendar.** Working days per month and productive hours per day, 6 by default. Months can be added and past ones hidden.
- **Positions in each piece.** Every line has a position, a % of time and days. People in a piece work at the same time, so a piece lasts as long as its longest line.

```text
hours of a line  = days x productive hours per day x %
hours in a month = working days x productive hours per day x % that month
cost             = hours x rate
build weeks      = hours of the slowest skill / (people in that skill x weekly hours)
```

- **First range, before a team exists.** Piece hours x reuse factor x context, plus 30% for management, testing and discovery. The reuse factor is 0.8 to 1.0 for Proven and 1.0 to 1.25 for Adaptable.
- **Scenarios.** Base, With AI and Lean to start. Pre-sales can add more, change team or rate card, and try at least three flat rates in each. "With AI" takes 20% off the skills where AI helps, an example value.
- **Team templates.** Standard, Lean and Premium, or a copy adjusted for one project.
- **Plan.** Discovery, Build and Stabilise. Discovery starts at 3 weeks. Stabilise is 20% to 25% of the build, with 2 weeks as a minimum.
- **Every weeks figure says where it comes from**, and a typed value is marked as typed.
- **"Cannot be estimated" is a real result.** It applies when details are missing or most pieces are new. It shows the reasons, never zero hours.

### Positions for working with AI

**Decided (30 December 2026):** the build team gains two positions, and a third joins only when needed. Discovery already has a PO / BA; the prototype's build scenarios don't.

| Position | What it does | When it joins the build |
|---|---|---|
| PO / BA (product owner / business analyst) | Owns the goal and the spec, and decides what gets built next | Every build |
| AI quality engineer | Writes examples of right and wrong answers, and measures the AI's results | Builds with an AI piece |
| AI Architect | Chooses the models, how data reaches them, and the limits on cost and security | Only when an AI piece is New, or when several AI pieces work together and at least one of them isn't Proven |

**Decided (30 December 2026):** the PO / BA gets 20% of a person's time, also in builds shorter than three months. That is about six hours a week.

**Proposed starting values,** not checked against real projects:

- **AI quality engineer:** 20% of a person's time, or 10% when the build is shorter than three months.
- **AI Architect:** takes the Architect's place in discovery, then stays at 10% during the build.
- **Prices until real rates exist:** PO / BA as Sr PMO, and AI quality engineer as Sr QA Automation. The AI Architect has no suggested rate yet.

### Way of working

**Decided (30 December 2026):** a tab in the Pre-sales request, between Discovery team and Team scenarios. It suggests how the team should work, using six scores, four suggestions and named owners. Clients never see it. It is based on the course "Adapting Teamwork for AI-Assisted Software Development" (DeepLearning.AI with Microsoft). Don't present it to clients as an official standard.

**1. Score the work.** Each score goes from 1 to 5. Nothing is chosen in advance.

| Score | 1 means | 5 means |
|---|---|---|
| Blast radius: how much damage can a mistake do? | Nobody depends on it | Legal, financial or safety damage |
| Team breadth: specialists or generalists? | Each person covers one skill | Each person covers many |
| Coupling: can the work be split? | Independent slices | One tightly joined block |
| Urgency: speed or quality first? | No fixed date | A date that cannot move |
| Spec ambiguity: is "done" clear? | Written rules exist | Nobody can say yet |
| Reversibility: what does undoing cost? | Permanent | Undone in minutes |

**2. Read the suggestions.** Code calculates them; AI does not. The limits below come from the course's own matrices. Keep them in Admin settings, because they haven't been tested on Project Hub's projects.

| Suggestion | Options | Limits |
|---|---|---|
| Team | Squad, partnership or builders | Squad if breadth is 2 or less, or blast radius is 5. Otherwise partnership if breadth is 3 or blast radius is 4. Builders in the rest |
| Collaboration | Sequential, parallel or co-authoring | Sequential if coupling is 3 or less and urgency is 2 or less. Otherwise parallel if coupling is 2 or less, and co-authoring if it is higher |
| Process | What guides the building: prompts, mockups, a spec, behavior cases or tests | Ambiguity 3: behavior cases. Ambiguity 1 or 2: mockups if reversibility is 4 or more, otherwise tests first. Ambiguity 4 or 5: prompts if reversibility is 4 or more, otherwise a spec |
| AI's role | AI decides, AI proposes, or people decide | People decide if blast radius is 4 or more, or reversibility is 2 or less. AI decides if blast radius is 2 or less and reversibility is 4 or more. Otherwise AI proposes and a person approves |

A suggestion starts a conversation. Pre-sales can choose something else and note why. **Proposed:** no suggestion changes hours, weeks or price by itself.

**3. Name the owners, with a light RACI.** RACI says who does the work (Responsible), who answers for it (Accountable), who gives an opinion before (Consulted) and who hears about it after (Informed).

- It has six to eight decisions, not tasks. **Proposed list:** what gets built, architecture, which data the AI may see, whether the AI's answers are good enough, when testing is finished, release, and undoing a release.
- Each row has exactly one Accountable, always a person and never the AI.
- Project Hub drafts it from the team in the scenario, and Pre-sales corrects it. It shows positions, not names.
- Saving stays off, and says why, while a decision has nobody Accountable.
- With a team of two or three, skip the RACI and name one lead per stage.
- **Proposed:** review it when the team or scenario changes, and hand it to the delivery team with the request.

### What the client sees

**Decided:** the client's Idea Blueprint shows goal, scope, stories and open questions. It shows no hours, weeks, team, dates, price or hint of effort.

When returning a version, Pre-sales picks a level (Prototype). It starts at level 1:

| Level | The client sees |
|---|---|
| 1. No money shown | A message |
| 2. Size | Level 1, plus delivery hours and weeks. Dates only if Pre-sales ticks them |
| 3. Price range | Level 2, plus a lowest and a highest price |
| 4. Full quote | Level 2, plus the price of one chosen team |

- At any level, Pre-sales can include or leave out the discovery proposal, which shows its weeks and team size.
- Without an estimate, only level 1 is available.
- A preview shows exactly what the client will read, and Pre-sales confirms before returning it.
- Rates, margins and internal notes are never included.

### Requests

```mermaid
stateDiagram-v2
    [*] --> Submitted
    Submitted --> UnderReview: Pre-sales takes it
    UnderReview --> VersionReturned: Pre-sales validates and returns
    Submitted --> Closed: with a reason
    UnderReview --> Closed: with a reason
    VersionReturned --> Closed: with a reason
```

- A request keeps a fixed copy of the project. Later changes need a new version.
- Sending twice by accident creates one request.
- Closing needs a reason, and a closed request is not reopened. Reasons: accepted, a solution already exists, not viable for now, answered, withdrawn.
- Demo requests and simple messages use the same inbox, without an estimate.

## 6. Experience rules

**Decided:**

- A disabled button always says why, next to it.
- The main "New ..." button stays in the same place on sibling pages.
- Every page except Home has a breadcrumb, at the same size.
- Pages are minimal, with bold only where it is needed.
- Solution cards show type and status as tags and list "Built with" technologies.
- Every graph has a "How to read it" line.
- The brand is Project Hub. Sample people, clients, projects and rates are always fictional.

**Proposed for every release:** keyboard access, reduced motion, readable on a phone (building the puzzle is easier on a computer), and a list beside every graph.

---

# Part B. How to build it

## 7. Technology

| Part | Choice | Status |
|---|---|---|
| Site | React and TypeScript, with D3 for the graphs | Decided |
| Site tools | Vite, TanStack Query, React Router, API client generated by Orval | Proposed |
| API | Python with FastAPI | Decided |
| API tools | Pydantic 2, SQLAlchemy async, Alembic, `uv`, Ruff, mypy strict | Proposed |
| Database | Azure SQL | Decided |
| Sign-in | OAuth login with Microsoft and Google accounts | Decided |
| AI | OpenAI API, called directly from the server | Decided |
| AI libraries | None at first. Add LangChain or LangGraph only if a real need appears | Decided |
| Working without AI | Word rules and manual selection | Decided |
| Hosting | One container on Azure, with separate test and production copies | Proposed |
| Checks and deployment | GitHub Actions | Proposed |
| Content management | The built-in Admin area, not an outside CMS | Decided |

## 8. Architecture

```mermaid
flowchart TB
    U[Clients, Pre-sales, Admin] --> W[React site<br/>pages, puzzle, graphs, chat]
    W -->|session cookie| API[API: sign-in, permissions, routers]
    API --> IDP[Microsoft or Google login]
    API --> SVC[Services: use cases]
    API -.-> CHAT[Chat, likely]
    CHAT -.->|approved tools only| SVC
    SVC --> GW[AI gateway: limits, filtering, fallback]
    CHAT -.-> GW
    GW --> LLM[OpenAI]
    SVC --> DOM[Domain: matching, coverage, hours, prices, plan]
    SVC --> REPO[Repositories]
    REPO --> DB[(Azure SQL)]
    SVC --> FILES[(File storage)]
    SVC --> JOBS[Background jobs: email, large exports]
    MCP[MCP server, optional] -.-> SVC
```

Dotted lines are parts that may come later or not at all.

**In words**

- **Site.** Shows pages, the puzzle and graphs. It contains no pricing rules and never calls the AI provider or the database.
- **API.** The only way in. It signs people in, checks permissions and ownership, and picks the response shape for each audience.
- **Services.** One use case each, such as "return a version". A use case is one database transaction.
- **Domain.** Pure rules with no database, web or AI code. This is where matching, hours, prices and dates are calculated.
- **Repositories.** The only code that reads and writes the database. They return domain objects, not rows.
- **AI gateway.** The only code that calls the AI provider. It filters data, applies limits, records usage and switches to the fallback.
- **Background jobs.** Slow work that runs after the API has answered. Start with a job table in the database.

**Why this shape.** Buttons, chat and an optional MCP server all use the same services, so none can skip a rule. It stays **one deployable application**; the boxes are folders, not separate services.

### Folders

```text
backend/src/project_hub/
  api/            routers, request and response shapes, error mapping
  auth/           login, sessions, permissions
  core/           settings, logging
  domain/         catalog, matching, projects, requests, estimates, rates, users
  services/       use cases, plus audit, exports and insights
  repositories/   database access, one folder per entity
  ai/             gateway, prompts, usage, chat
  storage/        pictures, video, exported files
  jobs/           email and slow exports
  db/             connections, migrations
  injections/     the one place that decides which implementation is used
frontend/src/
  app/            routes and access guards
  features/       home, catalog, guide-me, projects, requests, estimates, insights, admin, chat
  shared/         components, state types, styles, dates
docs/             this plan, glossary, decision records
```

### Backend practices

- **Thin routers.** Read the request, call a service, shape the answer.
- **Business errors, not web errors, in services.** One table turns them into 400, 404, 409 or 422.
- **States as separate types.** A returned request always has an author and a date, because the type requires them. "Cannot be estimated" is a type with reasons.
- **Validation as small rules.** Each puzzle check is one function, and the service runs the list.
- **Settings checked at startup.** A missing secret stops the application instead of failing later.
- **Wiring in one place.** Tests replace only the database, the login provider, AI and email.

```python
# domain/requests.py  (sketch)
class UnderReviewRequest(RequestBase):
    status: Literal["Under review"] = "Under review"
    assignee_id: UUID

    def return_version(self, by: UUID, at: datetime, release: Release) -> "ReturnedRequest": ...

class ReturnedRequest(RequestBase):
    status: Literal["Version returned"] = "Version returned"
    assignee_id: UUID
    returned_by: UUID
    returned_at: datetime
    release: Release          # exactly what the client may see
```

### Frontend practices

- **One folder per feature.** Features do not import each other. Shared code goes in `shared/`.
- **Generated API client**, never edited by hand. CI fails if it is out of date.
- **Named states** (idle, loading, loaded, failed) instead of several booleans.
- **Filters and wizard steps live in the address**, so refresh and Back keep the person's place.
- **D3 calculates, React draws the page around it.** Keep graph calculations in plain functions.
- **Design tokens** for color, spacing and type, taken from the prototype.

## 9. Data

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : has
    USER ||--o{ LOGIN_IDENTITY : "signs in with"
    ORGANIZATION ||--o{ PROJECT : owns
    USER ||--o{ PROJECT : creates
    PROJECT ||--o{ PROJECT_PIECE : contains
    PIECE ||--o{ PROJECT_PIECE : "is used as"
    SOLUTION }o--o{ PIECE : "is made of"
    PIECE ||--o{ PIECE_POSITION : "is built by"
    PROJECT ||--o{ REQUEST : "is sent as"
    REQUEST ||--o| ESTIMATE : gets
    ESTIMATE ||--o| WAY_OF_WORKING : has
    ESTIMATE ||--o{ SCENARIO : compares
    RATE_CARD ||--o{ SCENARIO : prices
    REQUEST ||--o{ RETURNED_VERSION : returns
```

| Table | What it keeps | Who can read it |
|---|---|---|
| Organization | Name, type, state | Admin |
| User, login identity | Name, email, organization, role; provider, issuer and subject ID | The person, Admin |
| Project | Owner, goal, needs with priority, context, start point, version | Owner. Pre-sales and Admin once sent |
| Project piece and connection | Piece, place on the table, answers, priority, what feeds what | Same as the project |
| Request | Number, type, fixed copy of the project, status, history, person in charge | Owner, Pre-sales, Admin |
| Internal note | Note on a request | Pre-sales, Admin |
| Estimate, scenario | Positions, % and days, discovery team, team by month, rate card or flat rate, plan | Pre-sales, Admin |
| Way of working | Six scores with their source and reason, suggestions, choices made, owners and RACI | Pre-sales, Admin |
| Interview | Questions, answers, and the score or need each one supports | Guide me: owner, plus Pre-sales and Admin once sent. Way of working: Pre-sales, Admin |
| Returned version | Exactly what was released, by whom and when | Owner, Pre-sales, Admin |
| Solution | Name, area, type, status, descriptions, pieces, needs, DNA, technologies, likes | Everyone, once published |
| Solution effort | Real hours and weeks | Pre-sales, Admin |
| Piece | Family, what it takes and gives, questions, user story, state, version, owner | Everyone, once published |
| Piece position | Position, % of time, days | Pre-sales, Admin |
| Need, template | Business words and the pieces that answer them; ready-made sets | Everyone, once published |
| Rate card, calendar | Rates per position; working days and hours | Pre-sales, Admin |
| Rules | The values in section 5 | Admin |
| Missing need | What people asked for and nobody has built | Admin |
| Notice, job | Recipient, subject, state, tries | Admin |
| Audit log | Who, role, what, when | Admin |

**Data rules**

- **A request keeps a snapshot** of its pieces, rates, calendar and rules. A later change never alters a price already given.
- **Sensitive fields live in their own tables** (effort, notes, rates), so a catalog query cannot return them by accident.
- **Use `Decimal` for money** and store hours in one unit. Format only on screen.
- **Change the schema only with Alembic**, in two steps: add the new column first, remove the old one in a later release.
- **Back rules with database constraints**, such as unique request numbers. "Look first, then insert" fails when two people act at once.
- **Loading sample data is a separate command**, never part of startup.

## 10. Sign-in, permissions and security

### Login

**Decided:** people sign in with a Microsoft or a Google account. Project Hub never stores a password.

OAuth grants access but does not prove who someone is, so use **OpenID Connect**, the sign-in standard built on it.

```mermaid
sequenceDiagram
    participant B as Browser
    participant A as Project Hub API
    participant P as Microsoft or Google
    B->>A: Choose Microsoft or Google
    A->>B: Redirect with state, nonce and PKCE challenge
    B->>P: Person signs in
    P->>B: Redirect back with a one-time code
    B->>A: Code and state
    A->>P: Exchange code, PKCE verifier and client secret
    P->>A: ID token
    A->>A: Check token, find active user, load permissions
    A->>B: Project Hub session cookie
```

**Proposed:**

- **The API does the login.** Provider tokens never reach the browser. Current OAuth guidance strongly recommends this for apps that handle personal data ([RFC 10017](https://datatracker.ietf.org/doc/rfc10017/)).
- **Check the ID token fully**: signature, issuer, audience, expiry and nonce. Use a maintained library.
- **Microsoft needs one extra check.** When any organization's accounts are accepted, compare the issuer with the tenant ID inside the token.
- **Signing in does not grant access.** Admin sends a single-use invitation that expires. It sets the organization and role.
- **Identify people by issuer and subject ID**, not email. Someone signed in can add their second account from their profile. Never merge accounts because emails match.
- **Session in a `Secure`, `HttpOnly` cookie**, with protection against cross-site requests. A removed permission must stop working at once, not at the next login.
- **The first Admin is created by a setup command.**

### Permissions

The API asks for an action, never for a role name. Roles are groups of permissions stored as data.

| Permission | Clients | Pre-sales | Admin |
|---|---|---|---|
| `catalog.view`, `project.edit.own`, `request.submit` | Yes | Yes | Yes |
| `request.review`, `estimate.edit`, `price.view` | No | Yes | Yes |
| `version.return` | No | Yes | Proposed: no |
| `catalog.manage`, `rate_card.manage`, `rules.manage`, `user.manage` | No | No | Yes |

### Security rules

- **Every query for projects, requests and conversations filters by organization and owner.** For someone else's record, answer 404 so its existence is not revealed.
- **Each audience has its own response shape.** Hiding a field on the page is not enough, because the browser would still receive it.
- **The audit log records** price views, rate and rule changes, catalog changes, role changes and returned versions.
- **Secrets stay in a secret store**, never in code, the site or logs.
- **The database account used by the app is limited.** Migrations use a separate one.
- **The container** runs as a non-root user, without debug ports or tests inside.
- **Any development login** cannot start in a deployed environment.

```python
# api/requests/schemas.py  (sketch)
class ClientBlueprint(ApiModel):        # never add effort or money here
    goal: str
    scope: list[str]
    stories: list[str]
    open_questions: list[str]
```

## 11. AI

**AI reads, asks and explains. Code decides.** Matching, coverage, hours, prices and dates never come from a model.

| Use | What the AI receives | What it returns | Without AI |
|---|---|---|---|
| Read a need | The text and the list of known needs | Need IDs, each with the words it came from | Word rules, or pick from a list |
| Explain a match | The need and catalog text | One line on why it fits | A sentence built from the covered needs |
| Suggest DNA scores | A solution's description | A draft that Admin approves | Admin types them |
| Interview a client in Guide me | The need, chosen context and answers | The next question about the need | Fixed questions for each need, up to three |
| Interview Pre-sales | The goal, puzzle details and answers, without names | The next question, and a proposed score with the words behind it | Six rows of score buttons |
| Chat (likely) | The conversation and approved results | Answers and proposed changes | Guide me and search |

**Rules**

- The person always confirms what the AI understood before matching starts.
- Unknown IDs returned by the model are discarded.
- Never send names, organizations, rates, prices or a whole request to the AI. An interview sends only the text listed above.
- Ask people not to write personal data. This is a reminder, not a control.
- Prompts are versioned files. The model, time limit and monthly spending limit are settings.
- One setting turns AI off completely, and the application still works.

### AI interview

**Decided (30 December 2026):** Pre-sales gets a full interview before scoring. Clients get a shorter one in Guide me, only about their need. The AI pushes back on vague or incomplete answers, because the first answer is often the comfortable one.

**Proposed rules for both:**

- **Code picks the topic and the AI words the question.** It asks only what the puzzle, goal or team can't answer, and stops when no answer would change anything.
- **One question at a time.** Pre-sales gets six at most. Clients get three at most, the limit Guide me already has.
- **Each challenge gives its reason**, such as a gap, a vague word or a contradiction.
- **"I don't know" is a useful answer.** It becomes an open question.
- **The person confirms every score or need**, with their own words shown beside it.
- **It can be skipped**, and never reads the client's files.

**Risk:** a confident question can push someone toward an answer. Compare scores with and without the interview during the paper trial in section 15.

### Chat inside Project Hub

**Likely, not final.** Leonardo said the AI will "maybe" be used through a chat. It is a second way to do the same things, so the normal screens stay.

```mermaid
sequenceDiagram
    participant U as Person
    participant C as Chat service
    participant G as AI gateway
    participant S as Services
    U->>C: "We type invoices by hand"
    C->>C: Check permission, organization and usage limit
    C->>G: Filtered message and allowed tools
    G-->>C: Request: search solutions
    C->>S: Search as this person
    S-->>C: Ranked matches with reasons
    C->>G: Results without private data
    G-->>C: Explanation
    C-->>U: Streamed answer with solution cards
    U->>C: Add this one to my project
    C-->>U: Proposed change with a Confirm button
    U->>S: Confirm
    S-->>U: Project updated
```

- **Small tools with clear names**: `search_solutions`, `get_solution`, `check_coverage`, `propose_project_change`.
- **Permissions apply to every tool call.** The person and organization come from the session, never from the model.
- **Clients get no tool that returns effort or money.** If they ask, the chat says Pre-sales adds it and offers to send a request.
- **Pre-sales prices stay out of the AI.** A price card comes straight from the service to the screen.
- **Changes need a click**, through a normal API call that checks permissions again.
- **All text is untrusted.** A message or description may try to trick the model. Permissions and confirmation must hold anyway.
- **Limits** on message length, tool calls, time and monthly use.
- **People know they are talking to AI**, and can delete their conversations.

It adds five tables: conversations, messages, tool calls, proposed changes and AI usage. Answers stream as server-sent events, which may need a small handwritten client.

**Search** starts with keywords and fixed scoring, because the catalog is small. Add search by meaning only if real questions show that keywords miss good matches.

**MCP (Decided: optional).** If added, its tools call the same services with the same checks. No feature may depend on it.

## 12. Tests

Write these first. They protect the rules that would hurt most if broken.

1. A client response never contains hours, weeks, team, dates or money unless Pre-sales released them. Test each of the four levels.
2. A client cannot open another client's project, request or conversation.
3. The same inputs always give the same estimate. Compare with finished projects from the Pre-sales spreadsheet.
4. Changing a rate card, the calendar or a rule does not change a request already priced.
5. Each request state accepts only its allowed actions, and sending twice creates one request.
6. Login fails for a wrong issuer, wrong audience, expired token or uninvited person, with both providers.
7. Everything in release 1 works with AI turned off.
8. A client response never contains way-of-working scores, suggestions, positions or owners, and the client interview never mentions effort or price.
9. The same six scores always give the same four suggestions.
10. A RACI cannot be saved with no Accountable or two in a row, or with the AI as Accountable.
11. The PO / BA, AI quality engineer and AI Architect join a scenario only under the conditions in section 5.

**How to test**

- Matching, coverage, hours, prices and dates are pure functions, so most tests need no database or browser.
- Test database code on SQL Server in CI. SQLite hides real errors.
- Use real code in tests, and replace only outside services.
- Write the main journeys as readable scenarios and run a few in a browser against the real API.
- Use a fake AI model in normal tests. Keep about 30 example needs with their expected matches, and run them on the real model when a prompt or model changes.
- For the chat, also check that hidden instructions in a description cause no change, and that nothing is saved before the person confirms.

The prototype's rules in `core.js`, `positions.js` and `plan.js` give the first expected results.

## 13. Delivery and running it

- **One command per task**, the same on a laptop and in CI: start, check, test, migrate.
- **On every pull request:** lint, types, tests, generated client and migration checks.
- **Release:** the same tagged version goes to test, then to production after an approval. Rolling back means deploying the previous tag.
- **Migrations run before the new version starts.** If one fails, the old version keeps serving.
- **Backups:** agree how often, and test restoring one before launch.
- **Monitoring:** errors, slow requests, failed jobs, AI spending and a health check.

| Setting | What it is | Secret |
|---|---|---|
| `APP_URL` | Public address | |
| `DATABASE_URL` | Address and account of the database | Yes |
| `MICROSOFT_CLIENT_ID`, `GOOGLE_CLIENT_ID` | One app registration per provider and environment | |
| `MICROSOFT_CLIENT_SECRET`, `GOOGLE_CLIENT_SECRET` | Their secrets | Yes |
| `SESSION_SECRET` | Protects open sessions | Yes |
| `OPENAI_API_KEY` | Key of the AI provider | Yes |
| `AI_ENABLED`, `AI_MODEL`, `AI_TIMEOUT`, `AI_MONTHLY_LIMIT` | AI switch, model and limits | |
| `EMAIL_KEY` | Key of the email service | Yes |
| `EMAIL_FROM` | Sender address | |
| `STORAGE_URL` | Where files are kept | Yes, if it includes a key |

**If something stops working**

| Part | What people see |
|---|---|
| Login provider | Nobody new can enter. Open sessions continue |
| AI | Guide me uses word rules |
| Email | The request is saved. The notice waits and is sent again |
| Database | The page says it cannot save and lets the person retry |

## 14. Content and data needed

The value of Project Hub depends on real data. This work can start before the code.

1. Solutions with their pieces, status, real hours and weeks.
2. Positions, % and days for each piece. Start with the pieces used most.
3. Rate cards for the 31 positions, plus PO / BA, AI quality engineer and AI Architect.
4. Calendar with holidays.
5. Rules, checked against two or three finished projects.
6. Organizations, people, roles, and who receives each notice.

At least two people should hold the Admin role, so the catalog never depends on one.

---

# Part C. Getting there

## 15. Build order

**Proposed.** Each phase ends with something that can be shown. Phases 0 to 5 make release 1.

| Phase | Build | Done when |
|---|---|---|
| **0. Foundation** | Repository, folders, one-command start, CI, empty app deployed to test, database with first migration | A change goes from a pull request to the test site without manual steps |
| **1. Access** | Microsoft and Google login, invitations, organizations, permissions, audit log | An invited person signs in with either provider, an uninvited one cannot, and access tests pass |
| **2. Catalog** | Solutions, pieces, needs and templates in Admin, Solutions pages, search, import of real data | Admin publishes a piece and a solution without a developer, and a client finds them |
| **3. From need to request** | Guide me with its short interview, AI gateway with fallback, matching, puzzle, review, Idea Blueprint, My projects, send | A client completes the journey to "Submitted", with AI on and off |
| **4. Pre-sales** | Rate cards, calendar, positions, the new AI positions, scenarios, discovery, plan, snapshots, Excel export | A finished project gives the same result as the spreadsheet |
| **5. Return and launch** | Money levels, preview, returned version, email, Home, monitoring, trial with real users | The full journey works between two people in different organizations, and all tests in section 12 pass |
| **6. Insights and media** | Connections, chosen views, heatmap, missing needs, picture and video upload | A visitor can explain how two solutions connect |
| **7. Chat** | Chat panel, tools, confirm step, limits | The chat does what Guide me does, and its security tests pass |
| **8. Way of working** | Pre-sales interview, scores, suggestions, owners and RACI | Pre-sales uses it on real requests, and follows the suggestions or explains why not |
| **Later** | Microsoft Project export, proposal document, margin and discount, usage limits by plan, optional MCP | Decided one by one |

**Why this order**

- Access comes first because adding client separation later means touching every query.
- The catalog comes before matching because matching needs real pieces.
- The chat comes late because its tools are services from phases 2 to 5. For an early demo, a chat that only searches can follow phase 3.
- The new positions belong to phase 4 because they change the team and the price.
- Way of working comes after release 1 because it needs scenarios to work with. It doesn't depend on phases 6 and 7, so it can come before them.

**Paper trial, before phase 8.** Two people separately score three to five finished projects. Go on if their scores differ by one point at most and the suggestions match what worked. This needs no code and can start now.

**First week**

1. Settle the open decisions marked "Phase 0" and "Phase 1" below.
2. Create the repository structure and copy the rules from section 17.
3. Register the app with Microsoft and Google for the test site.
4. Take one finished project and collect its pieces, positions, hours and price. It becomes the first estimate test.

## 16. Open decisions

| Decision | Needed before | Suggestion |
|---|---|---|
| Where it is hosted, and in which region | Phase 0 | Azure, near the database |
| Connect to Microsoft and Google directly, or through a login service | Phase 1 | Directly. With two providers it avoids another service |
| Can a client invite colleagues from their organization? | Phase 1 | Admin only at first |
| Do people in the same organization see each other's projects? | Phase 1 | No. Only the owner, until sharing is designed |
| Who owns the catalog every week? | Phase 2 | One Admin and one substitute |
| May the text of a need go to an outside AI provider? | Phase 3 | Keep word rules until it is approved |
| Are the matching values right (75%, 50%, 2 and 1)? | Phase 3 | Test with real past needs |
| Are position, % and days the right way to estimate a piece? | Phase 4 | Try it with one finished project |
| Which management percentage is right? The prototype adds 30% in the first range but 15% for project management in scenarios | Phase 4 | Compare both with finished projects |
| Are the reuse factors and the 20% saving with AI right? | Phase 4 | Same check |
| Should the 20% saving with AI also apply to testing? | Phase 4 | No, until finished projects confirm it |
| What rates do the three positions get, and what % do the AI quality engineer and AI Architect get? | Phase 4 | Start with the values in section 5 |
| Should connected pieces make the build longer? Today's formula assumes all pieces overlap. For the sample invoice project it gives 9 weeks, against about 22 if none overlap | Phase 4 | Yes. Set how much with finished projects |
| Does a large quote need a second approval? | Phase 5 | Not at first |
| Does a returned version expire? | Phase 5 | Yes, with a date set by Pre-sales |
| Which Home design to keep? | Phase 5 | Winding path with the puzzle |
| How long is data kept? | Phase 5 | Delete nothing automatically until decided |
| Which Insights views to keep? | Phase 6 | Constellation, Shared pieces and Heatmap |
| Which solution page design: large viewer, small strip or text only? | Phase 6 | Large viewer |
| Is the chat confirmed, and for which roles? | Phase 7 | Clients first, reusing Guide me |
| Do the course's limits for the four suggestions suit these projects? | Phase 8 | Check them in the paper trial |
| Which finished projects can be used for the paper trial? | Phase 8 | Three to five, of different sizes |
| Should six extra checks adjust the suggestions? They cover missing skills, new pieces, compliance, testable results, data allowed for AI, and an approver who can judge | Phase 8 | Try the basic version first |
| May suggestions change the estimate, such as weeks or the AI saving? | Phase 8 | Only when Pre-sales accepts each change |
| When does a build need an AI engineer? | Phase 8 | Only when an AI piece is new |
| Usage limits and how the product makes money | Later | Measure real use first |

**Main risks**

| Risk | How to reduce it |
|---|---|
| Catalog or hours are incomplete | Start collecting now, and begin with the most used pieces |
| Estimates look exact but are not validated | Show ranges and their source, and compare with finished projects |
| A client sees something they should not | Separate response shapes, separate tables and the tests in section 12 |
| Too much for one person to build | Finish release 1 before Insights and chat |

## 17. Rules for the repository

Copy this into `AGENTS.md` or `CLAUDE.md`, and keep that file under two pages.

```markdown
## Product
- Read docs/master-plan.md before adding a feature. "Decided" items change
  only with Leonardo's approval.
- Clients never receive hours, weeks, team, dates or money unless Pre-sales
  released them.
- Clients never receive way-of-working scores, suggestions or owners.
- Sample data is fictional.

## Architecture
- Routers call services. Services call repositories. Never skip a layer.
- domain/ has no database, web or AI imports.
- Repositories return domain objects, never database rows.
- Services raise business errors; one table maps them to HTTP codes.
- One use case is one database transaction.
- No feature may depend on an MCP server.

## Security
- Login is OpenID Connect with Microsoft or Google, handled by the API.
- Identify a login by issuer and subject. Never link accounts by email alone.
- Provider tokens never reach the browser. No tokens in localStorage.
- Every endpoint needs sign-in unless listed as public.
- Check permissions by action, never by role name.
- Check organization and ownership on every project, request and conversation.
- Record price views, rate changes and returned versions in the audit log.
- Never log tokens, secrets or prices.

## AI
- Only the AI gateway calls the AI provider.
- AI reads and explains; code calculates scores, hours, prices and dates.
- In interviews, code picks the topic, AI words the question, and the person
  confirms each score or need.
- AI is never Accountable for a decision.
- Never send names, organizations, rates or prices to the AI.
- The chat proposes changes; the person confirms them.
- The app must work with AI turned off.

## Data
- Change the schema only with Alembic, in backward-compatible steps.
- Use Decimal for money. Store one unit and format it on screen.
- A request keeps a snapshot of its pieces, rates, calendar and rules.

## Frontend
- Features do not import other features. Shared code goes in shared/.
- Never edit generated API files.
- Model loading and request states as named states, not several booleans.
- A disabled button always says why beside it.

## Quality
- Matching, coverage, hours, prices and dates are pure functions with tests.
- Test database code on SQL Server.
- Local commands and CI commands are the same.
```

## 18. Keeping this plan useful

- When an open decision is made, move it to its section, label it **Decided** and add the date.
- When code and plan disagree, fix one of them in the same pull request.
- Explain larger technical choices in a short record in `docs/adr/`.
- Keep a glossary in `docs/glossary.md` with one meaning for each word, starting with piece, need, puzzle, solution, scenario, Idea Blueprint, returned version and way of working.

# CTT Assistant

Technical documentation for **CTT Assistant**, a Microsoft Copilot Studio agent (GitHub Copilot harness) that answers attendee questions about **Cloud Tech Tallinn 2027** (4-5 February 2027, Tallinn Creative Hub, Kursi tn 3, Tallinn). The project is authored and deployed with the MSAGENT CLI (`msagent`).

## 1. Overview and purpose

CTT Assistant helps attendees with sessions, speakers, the schedule, rooms, the venue, travel, hotels, tickets and sponsorship. It also:

- builds a personal conference plan from the attendee's favourite topics (skill *plan-my-conference*);
- adds a chosen session to the attendee's Outlook calendar, after the attendee confirms it (workflow tool *Add a session to my calendar*);
- remembers each attendee's favourite topics and conference plan (memory).

**Time zone rule:** all dates and times are Tallinn time (`Europe/Tallinn`, EET, UTC+2 during the conference). The agent states times as Tallinn time and never converts them unless asked.

## 2. Architecture

| Area | Configuration |
|---|---|
| Runtime | Copilot Studio agent, `authoringModel: CliCopilot` (GitHub Copilot harness), recognizer `CLICopilotRecognizer`, template `cliagent-1.0.0` |
| Model | Auto mode (`configuration.agentSettings.model.series: Auto`) |
| Knowledge | One public website source: `https://cloudtechtallinn.com/` (`WebsiteKnowledgeSource`). The agent answers only from it. |
| Memory | Enabled (`configuration.agentSettings.enableMemory: true`) |
| Channels | Microsoft Teams (`MsTeams`) and Microsoft 365 Copilot (`Microsoft365Copilot`) |
| Tool | Attached workflow *Add a session to my calendar* (`WorkflowTool`) using the Office 365 Outlook connector |
| Deployment | Development draft only (`development` slot). The agent is **not** published. |

## 3. Instructions and welcome message

The instructions (`settings.mcs.yml`) define:

- **Role and scope:** official conference assistant for Cloud Tech Tallinn 2027.
- **Grounding:** answer only from the official website; say so when information is not there, point to `https://cloudtechtallinn.com/contact/`, and never invent sessions, speakers, times, rooms or prices.
- **Time zone:** always Tallinn time.
- **Memory:** reuse the attendee's favourite topics and plan across conversations.
- **Planning:** use the *plan-my-conference* skill for personal plans and recommendations.
- **Calendar:** confirm title, start/end time (Tallinn time) and location with the attendee, and call the calendar tool only after an explicit confirmation.
- **Style:** friendly, concise and accurate.

The **welcome message** is the `OnConversationStart` topic `topics/ConversationStart.mcs.yml`:

> Welcome to Cloud Tech Tallinn 2027! I can answer your questions about sessions, speakers, the schedule, rooms, the venue, travel, hotels, tickets and sponsorship. I can also build a personal conference plan around your favourite topics and add sessions to your calendar. All times are Tallinn time.

## 4. Conference planning skill

`behaviors/plan-my-conference/SKILL.md` (anchor: `skill.mcs.yml`, `InlineAgentSkill`, upload layout) plans the conference from the attendee's favourite topics:

1. Use the topics named by the attendee or remembered from earlier conversations; ask once for 2-5 topics if none are known, and save them to memory.
2. Search the website schedule for matching sessions and record title, speaker, day, start/end time, room and floor.
3. Rank by topic match, cover both days, never schedule overlapping sessions (clashes become alternatives) and leave room for breaks.
4. Return a plan grouped by day (`HH:MM-HH:MM (Tallinn time) - Title - Speaker - Room, floor`), alternatives, and a one-line reason per session.
5. Offer to add sessions to the calendar. Missing data is reported, never invented.

## 5. Workflow: Add a session to my calendar

Attached workflow under `workflows/AddASessionToMyCalendar-<workflow-id>/` (`workflow.json` + `metadata.yml`), exposed to the agent by `capabilities/tools/AddASessionToMyCalendar.mcs.yml` (`kind: WorkflowTool`). The tool and the metadata reference the same workflow ID, with matching input and output names.

**Flow**

1. The attendee chooses a session.
2. The agent confirms the session's title, time and location with the attendee.
3. **Only after the attendee confirms**, the agent calls the workflow, which creates an Outlook calendar event.

**Inputs** (trigger *When an agent calls the flow*)

| Input | Content |
|---|---|
| `Title` | Session title |
| `Start` / `End` | Session start and end, Tallinn time, ISO 8601 without offset (for example `2027-02-04T10:45:00`) |
| `Location` | Room, floor, Tallinn Creative Hub, Kursi tn 3, Tallinn |

**Output:** `text` (confirmation message returned to the agent).

**Outlook action:** Office 365 Outlook *Create event (V4)* (`V4CalendarPostItem`) on the default calendar. The event time zone is the Tallinn zone, `(UTC+02:00) Helsinki, Kyiv, Riga, Sofia, Tallinn, Vilnius`, which is the display name of the Windows time zone `FLE Standard Time`. The connector only accepts this display name, not the Windows ID, so the event shows at the right time in any calendar.

**Connection reference:** `<schema-name>.shared_office365.<reference-id>` (connector `shared_office365`), declared in `infrastructure/connections/`. It is bound to an existing Office 365 Outlook connection (`<connection-id>`) with `msagent deployment connection update --connection-id`; no new connection is created.

## 6. Project folder structure

```text
.
├── .gitignore                         # excludes local registration, .mcs and assets
├── README.md                          # this document
└── ctt-assistant/                     # MSAGENT project root
    ├── icon.png                       # agent icon (PNG, < 100 KB)
    ├── .config/agent.config.json      # local registration (not committed)
    ├── assets/                        # source logo and spec (not committed)
    └── CTT Assistant/                 # authored agent workspace
        ├── settings.mcs.yml           # model, memory, channels, instructions
        ├── agent.sync.yaml            # generated layout marker
        ├── icon.png                   # agent icon synced with the draft
        ├── topics/ConversationStart.mcs.yml
        ├── behaviors/plan-my-conference/{SKILL.md,skill.mcs.yml}
        ├── capabilities/
        │   ├── knowledge/<schema-name>.<website-source>.mcs.yml
        │   └── tools/AddASessionToMyCalendar.mcs.yml
        ├── infrastructure/connections/<connection-reference>.sync.yaml
        ├── workflows/AddASessionToMyCalendar-<workflow-id>/{workflow.json,metadata.yml}
        └── .mcs/                      # generated sync state (not committed)
```

## 7. Prerequisites and setup

1. Install the .NET 10 SDK, then the CLI:

   ```text
   dotnet tool install --global Microsoft.Agents.Hosting.Cli --prerelease
   msagent --version
   ```

2. Sign in and select the environment (tenant `<tenant-id>`, environment `<environment-id>`):

   ```text
   msagent auth create
   msagent auth status
   msagent env select <environment-id>
   ```

   Check that the signed-in profile is on tenant `<tenant-id>` before any change.
3. Bind the Office 365 Outlook connection (use an existing connection, do not create one):

   ```text
   msagent deployment connection list --deployment-name development --json
   msagent deployment connection update --deployment-name development --connector shared_office365 --connection-id <connection-id>
   ```

4. **Fresh clone:** `.config/agent.config.json` and `.mcs/` are not committed. Register the cloned workspace, then create or reuse the deployment slot:

   ```text
   cd ctt-assistant
   msagent agent init --agent-type MCSAgent --agent-name "CTT Assistant" --mcs-agent-source "CTT Assistant"
   msagent deployment create --deployment-name development --deployment-type dev
   ```

   If the agent already exists in the environment, clone it instead with `msagent agent create --project <project> --mcs-clone-agent-id <cloud-agent-id>`.

## 8. Build, deploy and test

```text
msagent agent show
msagent agent deploy --deployment-name development
msagent deployment connection list --deployment-name development --json
msagent agent pull
msagent test ask --deployment-name development --query "What is Cloud Tech Tallinn 2027?" --json --non-interactive
```

- `agent deploy` without `--publish` only updates the development draft; it can activate the attached workflow (approved for the development deployment). **Do not publish** without explicit approval.
- Every connection reference must be bound and `ready`, and the workflow must be `activated`.
- `msagent test ask` needs a published agent; on an unpublished draft use the Copilot Studio test pane (workflow runs use the signed-in user's Outlook connection and create a real event).

## 9. Evaluation

Evaluation set **CTT Smoke Tests**: 5 generated conversations of 2 turns each, run against the development draft.

```text
msagent agent eval run --generate 5 --turns 2 --name "CTT Smoke Tests" --watch
msagent agent eval run --testset "CTT Smoke Tests" --watch     # rerun the existing set
msagent agent eval list
msagent agent eval show --help
```

Evaluations use Copilot Credits; the cost is reported when a run finishes. Generated tests do not replace manual checks of the knowledge answers, the planning skill and the calendar tool.

## 10. Source control conventions

- Repository: `https://github.com/yhabersaat/CTT2027.git`. The Git working copy is the folder that contains `ctt-assistant/`; only `README.md` and `.gitignore` live at the repository root.
- `.gitignore` excludes, in any subfolder: `**/.config/agent.config.json`, `**/.mcs/` and `**/assets/`.
- Commit only the agent definition, with no credentials or real IDs in documentation: `settings.mcs.yml`, `agent.sync.yaml`, capabilities, knowledge, topics, behaviors and skills, workflows, connection references, `icon.png` and `README.md`.
- `main` holds the base; work happens on feature branches (this one is `feature/ctt-assistant`) and reaches `main` through a pull request. Never commit directly to `main`.
- Pull requests describe the change, list the files, include the evaluation results (run ID, score, credits, failing conversations) and the verification results. They are merged by a reviewer, not by the author.

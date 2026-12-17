# CTT Assistant: agent specification

> **How to use this spec**
> Read the supplied `agent.md` and use the **msagent-assistant** plugin for this task.
> Invoke the matching skill and follow its required references. If native skill invocation is unavailable, follow the plugin's `adapters/README.md` fallback.
> If prerequisites or capabilities are missing, report them. Do not install, upgrade, sign in, or switch accounts implicitly.

---

## 1. Project settings

| Setting | Value |
|---|---|
| Agent name | **CTT Assistant** |
| Tenant ID | `969a0592-dc74-4b35-953c-2d05393ea401` |
| Power Platform environment | `6564291d-0842-e132-a92b-0b5429b30ef2` |
| Project folder (agent and workflow) | `C:\dev\msagent-cli\ctt2027\ctt-assistant` |
| Git working copy | `C:\dev\msagent-cli\ctt2027` |
| Model | Auto mode |
| Channels | Microsoft Teams and Microsoft 365 Copilot |
| Memory | Enabled |
| Deployment | Development draft only. **Do not publish.** |
| Git repository | https://github.com/yhabersaat/CTT2027.git |

**Target checks**

- Create every generated file, for the agent and for the workflow, under `C:\dev\msagent-cli\ctt2027\ctt-assistant`. Only `README.md` and `.gitignore` sit at the repository root.
- Before any change in the cloud, run `msagent auth status` and confirm the signed-in profile is on tenant `969a0592-dc74-4b35-953c-2d05393ea401`. Then select environment `6564291d-0842-e132-a92b-0b5429b30ef2` and confirm the deployment targets it.
- If the tenant or environment does not match, stop and report it. Do not switch accounts or tenants implicitly.

---

## 2. Purpose and knowledge

Create a conference assistant agent that answers attendee questions about **Cloud Tech Tallinn 2027**: sessions, speakers, schedule, rooms, venue, travel, hotels, tickets and sponsorship.

- **Knowledge source:** the official website https://cloudtechtallinn.com/
- **Description and instructions:** generate them yourself from this spec and the website content.
- **Grounding:** the agent only answers from the website, and says so when the information is not there.
- **Memory:** the agent remembers each attendee's favourite topics and conference plan.

### Time zone rule

All dates and times use the **Tallinn time zone** (`Europe/Tallinn`, EET, UTC+2 during the conference). This applies everywhere: the agent's instructions and answers, the welcome message, the planning skill, the calendar workflow and the evaluation set. The agent always states times as Tallinn time and never converts them to the attendee's own time zone unless asked.

---

## 3. Welcome message

Generate a short welcome message (two or three sentences) and set it as the agent's conversation start message. It should:

- greet attendees,
- say what the agent can help with,
- mention that it can build a personal conference plan and add sessions to their calendar.

---

## 4. Skill: plan my conference

Generate a skill that plans the conference for a participant based on their favourite topics.

---

## 5. Tool: Add a session to my calendar

Create a tool as a **Copilot Studio workflow attached to this agent**, named **Add a session to my calendar**.

**Flow**

1. The attendee chooses a session.
2. The agent confirms the session's title, time and location with the attendee.
3. Only after the attendee confirms, the agent calls the workflow, which creates an Outlook calendar event.

**Workflow inputs**

| Input | Content |
|---|---|
| Title | Session title |
| Start / End | Session start and end times, in Tallinn time |
| Location | Room, floor, Tallinn Creative Hub, Kursi tn 3, Tallinn |

**Outlook event**

- Create the event with its time zone set to `FLE Standard Time` (the Windows time zone for Tallinn), so it shows at the right time in any calendar.
- Use the existing **Office 365 Outlook** connection `46a2f15d44b647ce9bf9f5f9b67ce9e8` (connector `shared_office365`) in this environment.
- Bind the workflow's connection reference to it with `msagent deployment connection update --connection-id`. Do not create a new connection.
- Activating this attached workflow on the development deployment is approved.

---

## 6. Agent icon

Generate an icon (PNG, **max. 100 KB**) and save it to `C:\dev\msagent-cli\ctt2027\ctt-assistant\assets\icon.png`.

- It must be inspired by the conference logo at `C:\dev\msagent-cli\ctt2027\ctt-assistant\assets\cttt_logo_primary_blue.png`: the Tallinn Old Town skyline silhouette (spires and towers) in the logo's blue `#0071CD`.
- Keep it simple and square so it stays readable at small sizes in Teams and Copilot. Leave out the "Est.2023" line and small text.
- Do not commit the source logo file to the repository.

---

## 7. Quality bar: fully functional, no errors

The agent and the workflow must be fully functional, with **no error returned from the debugger**. Before reporting success:

1. Follow the create-agent workflow and deploy the development draft.
2. Resolve every error and warning from validation and from the deployment diagnostics.
3. Check `msagent deployment connection list --deployment-name dev_slot --json`: every connection reference must be bound and ready.
4. Confirm the attached workflow is active and that its tool and metadata reference the same workflow ID, with matching input and output names.
5. Test the agent on the draft: a knowledge question, the planning skill, and the calendar tool end to end. Use one test event for the "Building Copilot Studio Agents as Code" session (Thu 4 Feb 2027, 10:45–11:30 Tallinn time, Black Box, 1st floor), then report it.
6. If a check needs a step the CLI cannot do on an unpublished draft, say which check and what to verify in the Copilot Studio test pane. Do not publish to work around it.
7. Fix and redeploy until everything passes, and report what was verified.

---

## 8. Evaluation

Generate an evaluation set named **CTT Smoke Tests** through the MSAgent CLI, based on the agent's context:

- **5 conversations** of **2 turns** each,
- run against the development draft.

---

## 9. Source control

Put the agent project under Git and integrate it with https://github.com/yhabersaat/CTT2027.git, following the *Source Control with msagent cli* guidance.

### 9.1 Repository setup

- Use `C:\dev\msagent-cli\ctt2027` as the Git working copy, with the agent project in its `ctt-assistant` subfolder. Clone the repository there, or initialise Git there if the repository is empty, and set it as the `origin` remote.
- Add a `.gitignore` at the repository root that excludes, in any subfolder:
  - `**/.config/agent.config.json`
  - `**/.mcs/`
  - `**/assets/` (the source conference logo)
- If the repository is still empty and has no `main` branch, first create `main` with a single initial commit that holds only the `.gitignore`, so the pull request has a base.

### 9.2 What to commit

Commit only the agent definition, with no credentials:

- `settings.mcs.yml`, `agent.sync.yaml`
- capabilities, knowledge, behaviors and skills, workflows
- connection references
- `icon.png`
- `README.md`

### 9.3 README.md: technical documentation

Write `README.md` at the repository root as the technical documentation of the agent, based on the generated source files. Use placeholders such as `<environment-id>` and `<connection-id>` instead of real IDs, and include no credentials. Cover:

1. Overview and purpose
2. Architecture: runtime and Auto model, knowledge source, memory, channels
3. Summary of the instructions and the welcome message
4. The conference planning skill
5. The *Add a session to my calendar* workflow: inputs, Outlook action, connection reference, confirmation step
6. Project folder structure
7. Prerequisites and setup: MSAgent CLI install, sign-in, environment, connection binding, `agent init` for a fresh clone
8. Build, deploy and test commands
9. Evaluation: CTT Smoke Tests and how to rerun it
10. Source control conventions: `.gitignore`, branches, pull requests

### 9.4 Branch and pull request

- Create a new branch `feature/ctt-assistant` from `main`, commit the code there, and push it. Do not commit anything else to `main`.
- After the **CTT Smoke Tests** evaluation has finished, open a pull request from `feature/ctt-assistant` into `main`. Its description must:
  - summarise the agent: purpose, knowledge source, Teams and Copilot channels, memory, Auto model, welcome message, planning skill, calendar workflow;
  - list the files added, including the README technical documentation;
  - include the evaluation results: run ID, overall score, credits used, and any failing conversations;
  - state the verification results from section 7;
  - state that the PR is ready to merge because the evaluations have run.
- **Do not merge it yourself.**

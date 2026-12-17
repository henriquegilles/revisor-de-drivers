**English** · [Português (Brasil)](README.pt-BR.md)

![Driver Health Check for Windows with OpenBot](docs/cover.svg)

# Windows PC health check

Use a local OpenBot agent to investigate a Windows PC. Choose what to check and get a report showing the evidence, what is still unknown and which action to take first.

[See a sample report](#inside-a-diagnosis) · [Set up your agent](#installation)

## Inside a diagnosis

Suppose a device starts failing after an update. The agent identifies the board family, but the exact hardware revision is unknown. Here is how that uncertainty appears in a fictional report.

| Action | Finding | Next step |
| --- | --- | --- |
| **01 · Driver** | Package compatibility depends on the board revision. | Confirm the revision before recommending an update. |
| **02 · Temperature** | The sensor returned no reading. | Check whether the sensor is available to the agent. |
| **03 · Installed software** | An editor is installed, but its usage history is incomplete. | Ask whether the person still uses it. |

**Coverage matters.** In this example, only one of ten hardware checks could be evaluated. It passed. The report includes both counts so you can see how much of the machine was actually checked.

## What can I investigate?

| Symptom | What to check |
| --- | --- |
| Slow startup | Startup apps, services and resource usage. |
| A peripheral fails after an update | Device model, hardware revision, installed driver and manufacturer compatibility information. |
| A game starts freezing | Memory, available temperature readings and errors recorded around the freezes. |
| An unstable connection | Network conditions and latency measured during the session. |

<details>
<summary><strong>What does advanced mode add?</strong></summary>

After the initial report, select the modules that fit your case.

- **Understand the PC.** Review the health dashboard, usage profile, hardware details and software classifications.
- **Investigate a problem.** Explore security findings, compare previous reports, estimate the impact of actions or choose a specialized analysis mode.
- **Follow up.** Request scheduled maintenance or export a report in the format you need.

</details>

## Installation

You need a local OpenBot agent with access to the Windows PC you want to check. The agent instruction files are written in Portuguese.

1. **Add the rules.** Incorporate [AGENTS.md](AGENTS.md) into the agent’s existing instructions, preserving the rules already in use.
2. **Install the skill.** In the agent’s skills directory, create a folder named `analise-completa-de-pcs` and copy [SKILL.md](SKILL.md) into it.
3. **Start a conversation.** Ask the agent:

> Run a full health check on this PC and give me the report in English.

On the first visit, choose individual categories or all basic checks. Standard mode ends with numbered actions. If you enable advanced mode, the ten-module menu appears after the initial report. To explore a recommendation, ask “Explain action 02 and how I could undo it.”

> [!NOTE]
> Choosing categories authorizes read-only collection within that scope. Changes, stress tests, scheduling and exports require specific permission. Available readings depend on the PC’s tools, permissions and sensors.

## Try it with fictional data

Copy this prompt into the agent to try the report format:

> Simulate a diagnosis without inspecting the computer. The board family is known but its revision is unknown. The temperature sensor returned no reading. An installed editor has no recent usage record. Only one of ten hardware checks was evaluated, and it passed. What would you recommend and what remains unknown? Reply in English.

Compare the result with the table above. The revision should remain pending, the temperature unknown and the editor’s usage unconfirmed. The dashboard should show how many checks were evaluated.

## Sharing

Share the repository link for installation, or use the fictional example above for a public demonstration. Keep real reports, logs and device identifiers out of the public repository.

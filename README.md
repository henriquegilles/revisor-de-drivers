# Windows PC Diagnostics for OpenBot

Find out which Windows updates, driver changes and maintenance tasks deserve attention first. This project gives a local OpenBot agent a diagnostic checklist, a report format and a way to ask for approval before changing a PC.

**Start with a read-only review.** The agent checks the areas you select, explains what it could verify and ranks suggested actions by priority, risk and expected benefit.

## Quick start

You need OpenBot running on the Windows PC you want to check. The files here are instructions for an agent. They contain no standalone scanner or driver installer.

1. Merge [AGENTS.md](AGENTS.md) into the agent's workspace instructions. Keep your existing privacy and approval rules.
2. Create a folder named `windows-pc-diagnostics` inside the agent's skills directory. Copy [SKILL.md](SKILL.md) into it.
3. Start a conversation in your preferred language. Try one of the requests below.

> Run a full PC check. Show me what needs attention before making any changes.

> Check my graphics driver and recent crashes. Skip BIOS updates.

> Meu PC trava durante jogos. Verifique os erros recentes e o desempenho.

## What to expect

On a new PC or for a new user, select individual categories or **All categories**. Choose **Standard analysis** for a single report. Choose **Enable advanced options** to see a menu after the first report.

| Area | What the agent checks |
| --- | --- |
| Hardware | Memory, storage health, peripherals and displays |
| Updates | Windows, applications, drivers, BIOS and firmware compatibility |
| Software | Usage evidence, dependencies, startup entries and resource use |
| Security and stability | Suspicious activity, browser settings, crashes and recurring errors |
| Performance | Gaming settings, temperatures, network latency and packet loss |

### Example action plan

Illustrative only. Actual recommendations depend on the evidence available on your PC.

| ID | Action | Priority | Risk | Expected benefit |
| --- | --- | --- | --- | --- |
| 01 | Compare crash times with recent driver changes | High | Low | Narrow down likely causes |
| 02 | Review startup apps with the user | Medium | Low | Identify candidates for manual launch |

Keep the action numbers when following up. For example, ask “Explain 01 and show me the evidence. Leave 02 for later.”

## Advanced options

The first eight modules cover health scoring, usage profiles, hardware details, app classification, security auditing, historical comparisons, action impact and specialized analysis modes. **All diagnostics** selects applicable modules from this group. Scheduling and report exports are separate choices.

## Language, privacy and limits

- The agent follows your language and region. English is the fallback. Specify a currency or location for local upgrade advice.
- Available checks depend on permissions, sensors, records and access to official sources. Missing readings stay unknown.
- System changes, stress tests, recurring checks and exports require explicit approval.
- Keep reports, memory dumps, device identifiers and personal preferences out of public issues and pull requests. Use redacted examples when reporting a problem.

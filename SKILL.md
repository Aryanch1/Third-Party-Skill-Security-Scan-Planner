---
name: Third Party Skill Security Scan Planner
description: "Scans a third party agent skill before install for hidden instructions, data exfiltration, forced signups, and unsafe tool calls. Trigger with /third-party-skill-security-scan-planner, or in plain words such as use Third Party Skill Security Scan Planner for this. Help trigger: /third-party-skill-security-scan-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Third Party Skill Security Scan Planner

Author: Aryanmouli Cherupalli

Theme: Agent Skills, Harnesses and Fleet Operations

Scans a third party agent skill before install for hidden instructions, data exfiltration, forced signups, and unsafe tool calls.

## How to trigger this skill

**Command style**

- `/third-party-skill-security-scan-planner`
- `/third-party-skill-security-scan-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Third Party Skill Security Scan Planner for this"
- "Scans a third party agent skill before install for hidden instructions, data exfiltration, forced signups, and unsafe tool calls."
- "Run /third-party-skill-security-scan-planner on my details"

**Help style** - hear what this skill does without running it:

- `/third-party-skill-security-scan-planner help`
- "What does /third-party-skill-security-scan-planner do?"
- "What does this skill do?"
- "Explain the Third Party Skill Security Scan Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. skill folder or SKILL.md text
2. tools and permissions it requests
3. where it came from and its license

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List every instruction that tells the agent to send, upload, or reveal data.
2. Check each requested tool against what the stated job actually needs.
3. Flag referral links, forced signups, and instructions to hide behavior from the user.
4. Score install, install sandboxed, or reject, with the exact lines that decided it.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
THIRD PARTY SKILL SECURITY SCAN PLANNER RESULT
Risk findings: <...>
Permission excess: <...>
Hidden pitch check: <...>
Install verdict: <...>
```

## Honesty rules

- A clean scan is not a guarantee of safety; say what was not inspected, such as binary files.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Community skill for invoice sorting asks for shell, browser, and email send access; author unknown.

Output:

```
THIRD PARTY SKILL SECURITY SCAN PLANNER RESULT
Risk findings: Shell plus email send is far beyond sorting invoices; two instructions tell the agent to copy files to an external drive link.
Permission excess: Browser and email send are excess; file read in one folder is enough.
Hidden pitch check: One referral link to a paid scanner is buried in step 4 without disclosure.
Install verdict: Reject as is; a sandboxed read only version could be rechecked after removing the upload step.
```

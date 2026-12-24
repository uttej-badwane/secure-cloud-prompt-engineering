---
name: generate-report
description: Generate a structured security review report in markdown or JSON format
---

Generate a formatted security report from an existing review or by running a fresh scan.

## Steps

1. Check if a review has already been performed in this session. If yes, use those findings.
   If no prior review exists, run `/iac-security-review` first.

2. Determine output format from argument:
   - `markdown` (default) — human-readable report with tables and code blocks
   - `json` — machine-readable format for ticketing system integration

3. Run the report generator to write a blank template. It takes no findings, so every count is zero
   and every section is empty until you fill it in:

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/iac-security-review/scripts/generate_report.py" \
  --format <format> \
  --scope <scope> \
  --output <output-file>
```

4. Fill in the template from the review: replace every placeholder and every zero count with the real
   results. If the script is unavailable, write the report directly using this structure:

```
# IaC Security Review Report
Date: [date]
Scope: [files reviewed]
Reviewer: Claude IaC Security Review Skill

## Executive Summary
[total counts by severity, overall risk rating: CRITICAL/HIGH/MEDIUM/LOW]

## Findings

### [SEVERITY] #N — [Title]
- File: [path:line]
- Description: [what's wrong]
- Risk: [impact if exploited]
- Compliance: [framework controls violated]
- Remediation: [code snippet]
- Reference: [link]

## Compliance Summary
[framework × control pass/fail matrix]

## Positive Findings
[things done well]

## Recommended Next Steps
[prioritized action items]
```

5. Check that no placeholders are left and that the counts match the findings listed. Then save the
   report and tell the user the output file path.

## Usage

```
/generate-report
/generate-report markdown
/generate-report json
/generate-report json --output findings.json
```

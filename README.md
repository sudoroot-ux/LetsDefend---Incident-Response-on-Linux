# Incident Response on Linux

> **Portfolio consolidation:** The maintained technical analysis is now available in the [Blue Team Portfolio](https://github.com/sudoroot-ux/blue-team-portfolio/tree/main/dfir/linux-incident-response). This repository preserves the original illustrated report and its history.

**Independent LetsDefend learning portfolio · Kadir Oruç**

Linux host triage. This repository documents an authorised training exercise, not a production incident or professional engagement.

[Read the original technical report (PDF)](./Incident_Response_on_Linux_Writeup.pdf)

## Executive summary

The report records account, web-directory, systemd, cron and SSH authorised-key artefacts, including a suspicious PHP filename and scheduled network destination.

## Scope and evidence

- Evidence source: Thirteen lab terminal screenshots.
- Original report: linked above; preserved unchanged.

## Investigation approach

Review account records, web paths, service logs, scheduled jobs and SSH key provenance; correlate ownership and timestamps before escalating.

## Defensive interpretation

A suspicious artefact is not proof of execution. Preserve logs and file metadata before isolation or remediation.

## Limitations and confidence

Read-only training investigation; no payload execution, outbound connection or remediation was performed.

The PDF is the primary record for screenshot references and detailed reasoning. This overview does not introduce new lab results or assert independent reproduction.

## Further reading

- [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — incident response context.
- [MITRE ATT&CK](https://attack.mitre.org/) — behaviour-based mapping when supported by evidence.

## Responsible publication

Training material only. Do not use lab indicators as production blocklists or interpret suggested actions as completed remediation. Consult the platform's disclosure rules before redistributing lab solutions.

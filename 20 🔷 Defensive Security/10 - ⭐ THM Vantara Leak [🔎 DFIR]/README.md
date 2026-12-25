# Vantara Leak DFIR Investigation

DFIR investigation of TryHackMe's "The Vantara Leak" challenge.

Unlike a typical CTF, this investigation was conducted without using the challenge's built-in questions. Using the provided KAPE triage, I built an incident timeline with minimal hints by forming hypotheses, testing them against available artifacts, and continuously revising them.

## Findings Summary

1. An attacker dropped a malicious payload onto the endpoint via SMB.
2. The attacker authenticated over RDP as `daniel.avery` to execute the malicious payload.
3. The payload dropped a second-stage binary and established two persistence mechanisms
4. The attacker ran discovery commands and then staged a sensitive finance document for exfiltration
5. The attacker attempted lateral movement using harvested credentials.

Full detail is in the attached report.

## Full Details

- [`vantara-leak.pdf`](vantara-leak.pdf): Full investigation report
- [`vantara-leak.jpg`](vantara-leak.jpg): PDF report as an image (if the link doesn't work)
- [`working-notes.pdf`](working-notes.pdf): Investigator's working notes (full log with screenshots)
- [`working-timeline.md`](working-timeline.md): Investigator's working timeline (also available as [`working-timeline.csv`](working-timeline.csv))

## Disclaimer

This is a fictional scenario from a TryHackMe training room. All entities, company names, and data referenced are simulated and used for educational purposes only.

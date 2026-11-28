# AI-Assisted Triage in Network Security

**July 2026 · Lab 8 presentation · Network Security and Software · B.S. Cybersecurity**

I presented how artificial intelligence can help analysts identify patterns, group related alerts, and summarize incidents. I used Microsoft Security Copilot as an example and discussed the risks of false positives, missed detections, and overreliance on suggested responses.

## What I covered

| Presentation topic | Practical takeaway |
| --- | --- |
| Alert triage | Group related alerts and use a summary to find the events and assets that warrant attention first. |
| Microsoft Security Copilot | Use the incident summary as a starting point and verify key claims against the underlying evidence. |
| Automation and analyst oversight | Assign clear responsibilities for reviewing conclusions and approving actions that affect users or endpoints. |

## Example triage decision

Consider an illustrative alert for unusual network activity after hours. The AI-generated summary suggests a possible compromise. I would check the alert timestamp, device owner, and the underlying network and endpoint logs. I would then check whether an approved maintenance change explains what happened.

If the evidence supports escalation, I would document what I confirmed, what remains uncertain, and what action I recommend. An authorized analyst would make the containment decision. The result is a handoff another analyst can follow, with the supporting events attached to the incident record.

The original work was a research presentation. The scenario above demonstrates how I would apply its conclusions in a security operations setting.

## References

- [Microsoft Learn overview of Security Copilot in Defender](https://learn.microsoft.com/en-us/defender-xdr/security-copilot-in-microsoft-365-defender)
- [Microsoft Learn guide to reviewing incident summaries](https://learn.microsoft.com/en-us/microsoft-365/security/defender/security-copilot-m365d-incident-summary)


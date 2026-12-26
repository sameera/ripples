# Features

Each feature is a GitHub issue of type `Feature`, filed closed, that records its folder path. Epics
and stubs name their feature issue in their own body; the folder README keeps the capability
statement and points at its issue. List a feature's work with
`nexus feature-issue epics --feature <N>` and `nexus feature-issue stubs --feature <N>`.

| Feature | Capability |
| --- | --- |
| [Third-Party DSU Ingestion](third-party-dsu-ingestion/README.md) | A third-party DSU tool posts each person's daily answers to Ripples through an API whose contract Ripples defines. |
| [DSU Pilot Skill](dsu-pilot-skill/README.md) | Retired with the pivot to Raiden: a skill each engineer runs from their Nexus hub to build a Teams-ready daily stand-up through an interview that only the engineer can answer. |
| [Raiden Updates](raiden-updates/README.md) | The `/dsu` skill interviews an engineer about their sprint work and saves the updates they approve to Raiden. |
| [Substantive Check-In](substantive-check-in/README.md) | Retired with the v1 web app: a person posts a daily update against a work item they own, and the agent probes it at most twice for a real declaration. |

# Documentation directory

**Cross-project reference planning.** Keep product setup and behavior in the repository that owns them. Add an index entry when a maintained page has a clear owner.

## Canonical references

| Project | Reference |
| --- | --- |
| Prism AI | [Windows handbook](https://github.com/prismai-labs/Prism-Ai/tree/Main/docs) |
| Prism Zero | [Validation record](https://github.com/prismai-labs/prism-zero/blob/main/VALIDATION.md) |
| Prism SDK | [Usage and scope](https://github.com/prismai-labs/prism-sdk#usage-example) |

## Planned documentation structure

Add a page only when it has a clear owner and source of truth:

- `architecture/` — cross-component architecture and reviewed diagrams
- `decisions/` — dated architecture decision records
- `developer/` — setup, testing, and contribution guidance shared across repositories
- `operations/` — verified deployment, recovery, and maintenance runbooks

No production deployment or hosted API is implied by this structure.

# Live demo teardown readback

- **Date and task** — 6 December 2026, P2.1, the Spain Central live demo from the Downloads extraction.
- **Acceptance** — The user's saved report matches the demo recovery file. All 76 checks passed across 100 HTTPS requests with zero unexpected server errors. The worker reported `SIMULATED` after 51.268 seconds, and test-booking cleanup passed.
- **Teardown checkpoint** — The user reported two attempts that stopped while waiting for deletion to be verified. The saved checkpoint was `DELETING` at `delete:environment`, with four of 26 manifest entries marked deleted and no active lock.
- **Read-only verification** — The public host no longer resolved. Exact Azure reads confirmed that both the demo Container App and its managed environment were absent. The resource group's metadata matched the saved baseline. Eight resources, one budget, and seven scoped role assignments still existed, all matching entries in the demo manifest.
- **Next check** — Resume the same `destroy --apply` command with the demo config and recovery file. Verify `RESOURCES_REMOVED_GROUP_PRESERVED` followed by an empty group inventory. The readback and offline preview did not make Azure changes.

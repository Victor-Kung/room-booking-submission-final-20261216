# R2.2 Azure release gate

Reviewed 13 December 2026.

## Previous live-demo cleanup

The earlier [6 December readback](AZURE_LIVE_DEMO_TEARDOWN_READBACK_2026-12-06.md) captured an intermediate cleanup pause. The original Downloads extraction's private `.deployment_state.demo.json` now records the following terminal result:

| Recorded field | Value |
| --- | --- |
| Status | `RESOURCES_REMOVED_GROUP_PRESERVED` |
| Group lifecycle | `existing_empty` |
| Deletion verification | 6 December 2026, 17:07:53 CET |
| Manifest | 26 of 26 `DELETED` |
| Final preserved inventory | 0 resources, 0 budgets, 0 group-scoped role assignments |

The original deployer's terminal record is written after resource, budget, role and original-group ownership checks. This is a read of that saved verification. A fresh Azure inventory is needed immediately before any next deployment.

## Revised release

The prior approval was for that demo lifecycle. A new approved start/end window and spending limit, current Students credit and billing-currency check, and explicit confirmation of the revision's target are missing. The local Docker engine socket also did not respond. Run the existing target preflight and build check after these inputs are in place, before provisioning. No Azure operations were run during this revision.

An unconfigured `infra/deploy.py plan` passed offline and the revised 13-file Functions source ZIP built. Live acceptance would require a named image and matching own-ACR digest, one real Queue-trigger invocation joined by event ID to the managed assignment and durable outcome, a live duplicate-delivery check, and final scoped teardown readback. The revised release stays local until these checks pass. [Azure deployment and cleanup](../../infra/README.md).

On 13 December, the report review checked the public pricing and SLA references. The public pricing pages give offer-dependent estimates, and the November retail-meter snapshot remains the priced scenario for the previously deployed release. Actual student-subscription spend remains open after the saved Cost Management 429. [Container Apps pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/) · [Functions pricing](https://azure.microsoft.com/en-us/pricing/details/functions/) · [Table Storage pricing](https://azure.microsoft.com/en-us/pricing/details/storage/tables/) · [December 2026 Microsoft SLA publication](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services).

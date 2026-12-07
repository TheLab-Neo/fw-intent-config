# fw-intent-config (lab)

Source of truth for the **intended state** of the firewall platform: device records, the management IP plan, the software standard and estate-wide settings. Every change goes through a pull request and the change pipeline. Firewall team and pipeline bot only.

LAB DATA ONLY: all names, addresses and versions are fictional.

| Path | Holds |
| --- | --- |
| `global/settings.yml` | estate-wide system settings (DNS, NTP, syslog, banner, timezone) |
| `global/software-standard.yml` | approved and target PAN-OS versions per platform |
| `regions/<region>/region.yml` | regional Panorama and management ranges, regional overrides |
| `regions/<region>/sites/<site>/site.yml` | site management subnet and gateway, site overrides |
| `regions/<region>/sites/<site>/devices/<host>.yml` | one record per firewall |
| `governance/standards.md` | the rules the validation enforces |
| `.github/workflows/` | thin callers of the fw-automation reusable workflows |

## Workflows

| Workflow | Trigger | Does |
| --- | --- | --- |
| `request-change` | manual (ServiceNow stand-in) | bot edits the data and opens a PR |
| `change-pipeline` | every PR to main | validate, plan, gates, execute, verify, merge |
| `drift-check` | daily 09:00 IST and manual | compares main with the devices, opens an issue on drift |
| `rollback` | manual, CAB-gated | restores one device from its backup |
| `lab-seed` | manual | creates the simulated devices on the lab VM |
| `runner-check` | manual | smoke test of the self-hosted runner |

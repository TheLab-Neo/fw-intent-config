# Firewall platform standards (lab)

These standards are enforced by `fw-automation/scripts/validate_data.py` on every pull request.

| Standard | Rule | Layer |
| --- | --- | --- |
| Hostname | `fw-<site><unit letter>`, for example `fw-lab01a`; must match the file name | standards |
| Site name | three letters + two digits, for example `lab01` | schema |
| Device group | `<region>-<site>` | standards |
| Template stack | `<region>-<site>-stack` | standards |
| Management IP | inside the site's `mgmt_subnet`, which is inside the region's `mgmt_ranges`; unique across all non-decommissioned devices | standards, uniqueness |
| Gateway and prefix | equal to the site's `mgmt_gateway` and subnet length | references |
| PAN-OS version | listed as approved for the platform in `global/software-standard.yml`; a warning when it is not the target | standards |
| HA pair | peer exists in the same site, points back, same platform, opposite priority | references |
| Removal | device files are never deleted; set `status: decommissioned` | scope |
| Settings precedence | global < region < site < device | rendering |

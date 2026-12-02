# Fleet: `advancedbuild1` OS + Git MOTD (no applications)

Define a **Fleet** on the RHEM gateway that targets devices with a label selector and rolls out:

1. **OS** — catalog item `advancedbuild1` @ `1.0.0` ([advanced image build + promotion](README.image-builds-advanced.md)).
2. **Host config** — Git-sourced `/etc/motd` from this repository (no `spec.template.spec.applications` entries).

You can create and apply the fleet **before any image-mode device exists**. Membership stays empty until a device is enrolled, approved, in **image mode**, and labeled to match `spec.selector.matchLabels`.

## Parameter checklist

| Parameter | Where | Lab value |
| --- | --- | --- |
| Fleet name | `metadata.name` | `fleet-advanced` |
| Device selector | `spec.selector.matchLabels` | `fleet: fleet-advanced` (label on **devices** in Phase B) |
| OS catalog ref | `spec.template.spec.os.catalogItemRef` | `default` / `advancedbuild1` / `"1.0.0"` |
| Applications | `spec.template.spec.applications` | **Omitted** — OS + config only |
| Git MOTD config | `spec.template.spec.config[].gitRef` | Repository `rh-edge-manager-demo-git`, `targetRevision: main`, `path: fleet-host-configs/fleet-advanced` (maps to `/etc/motd` on devices) |

Optional for a home lab: `configProviders`, `spec.resources`, `rolloutPolicy` — defer until you run multiple devices.

## Prerequisites

### Gateway (Phase A — no device required)

| Step | Check |
| --- | --- |
| RHEM installed, API reachable | [README.rhem-install-rpm.md](README.rhem-install-rpm.md), `flightctl login` or Ansible `rhem_flightctl_connection.yml` |
| OS in catalog | `advancedbuild1` in `default` @ `1.0.0` — [README.image-builds-advanced.md](README.image-builds-advanced.md) or `ansible/playbooks/rhem-image-builds-advanced.yml` (`promotion`, `verify`) |
| MOTD on `main` | [`fleet-host-configs/fleet-advanced/etc/motd`](fleet-host-configs/fleet-advanced/etc/motd) pushed before devices reconcile |
| Git `Repository` (optional manual) | [`repositories/rh-edge-manager-demo-git.yaml`](repositories/rh-edge-manager-demo-git.yaml) applied when using Git config |

### First device (Phase B — later)

| Step | Check |
| --- | --- |
| Image-mode device | Enrolled, **approved**, `status.capabilities.osMode: image` |
| Labels | `fleet: fleet-advanced` (must match selector) |
| Selector hygiene | No second fleet selecting the same device (`MultipleOwners`) |

## Optional: `flightctl` catalog checks (when the gateway is available)

Run these on the **RHEM gateway** (or any host where `flightctl` is logged in to the same API) **before** you apply the fleet—or anytime you want to confirm the Software Catalog matches this fleet template. You do **not** need an enrolled device. If you only use Ansible from the controller, skip this section and use the [controller verify playbook](#phase-a--prepare-the-fleet-no-image-mode-device) instead.

### Before you run

1. RHEM API is up (`flightctl login` if the session expired — [README.rhem-use.md](README.rhem-use.md)).
2. OS catalog item came from [README.image-builds-advanced.md](README.image-builds-advanced.md) (or `ansible/playbooks/rhem-image-builds-advanced.yml` with promotion enabled).

On the host where you run `flightctl`:

```bash
dnf list installed flightctl-cli
```

### Quick presence check

```bash
flightctl get catalog/default
flightctl get catalogitem advancedbuild1 --catalog default
```

`NotFound` or a missing name in the list means the item is not in the catalog yet—fix that before applying [`fleets/fleet-advanced.yaml`](fleets/fleet-advanced.yaml).

### Confirm version (YAML)

The fleet manifest pins **`advancedbuild1`** at version **`1.0.0`** (catalog channel `testing` on the item; the fleet OS ref uses catalog + item + version only).

```bash
flightctl get catalogitem advancedbuild1 --catalog default -o yaml
```

| Catalog item | Expected for this fleet | What to look for in YAML |
| --- | --- | --- |
| `advancedbuild1` | OS @ `1.0.0` | Published version `1.0.0` after advanced build promotion; lab RHEL bootc image in `default` |

### If the item is missing

Follow [README.image-builds-advanced.md](README.image-builds-advanced.md) through build, push, and `CatalogItem` promotion, or:

```bash
cd ansible
ansible-playbook playbooks/rhem-image-builds-advanced.yml --tags promotion,verify --ask-vault-pass
```

### Controller alternative (no gateway SSH)

```bash
cd ansible
ansible-playbook playbooks/rhem-image-builds-advanced.yml --tags verify --ask-vault-pass
```

## Canonical manifest

Repo file: [`fleets/fleet-advanced.yaml`](fleets/fleet-advanced.yaml).

## Git-sourced MOTD for this fleet

RHEM treats `gitRef.path` as a **directory in the repo** whose contents are written relative to the device root (`/`). For this fleet:

| Repo path | On the device |
| --- | --- |
| [`fleet-host-configs/fleet-advanced/etc/motd`](fleet-host-configs/fleet-advanced/etc/motd) | `/etc/motd` |

The fleet template references that directory via `spec.template.spec.config[].gitRef` in [`fleets/fleet-advanced.yaml`](fleets/fleet-advanced.yaml). The gateway registers the HTTPS Git remote as [`repositories/rh-edge-manager-demo-git.yaml`](repositories/rh-edge-manager-demo-git.yaml).

Official reference: [Manage device configuration from a Git repository](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/configure-con_config_git_repo).

### Apply and verify (gateway)

```bash
dnf list installed flightctl-cli
flightctl apply -f repositories/rh-edge-manager-demo-git.yaml
flightctl get repository/rh-edge-manager-demo-git
flightctl apply -f fleets/fleet-advanced.yaml
flightctl get fleet fleet-advanced -o yaml
```

If `ACCESSIBLE` is false, fix egress and DNS from the RHEM gateway to the Git host before enrolling devices.

### Ansible (controller)

```bash
cd ansible
ansible-playbook playbooks/rhem-fleet-advanced.yml --tags repository,fleet --ask-vault-pass
ansible-playbook playbooks/rhem-fleet-advanced.yml --tags verify --ask-vault-pass
```

Variables: [`ansible/inventory/group_vars/rhem_servers/rhem_fleet_advanced.yml`](ansible/inventory/group_vars/rhem_servers/rhem_fleet_advanced.yml). Set `rhem_fleet_advanced_git_config_enabled: false` to omit the `config` block from the rendered fleet.

## Phase A — Prepare the fleet (no image-mode device)

### 1. Confirm catalog item

When the gateway is reachable:

```bash
flightctl get catalogitem advancedbuild1 --catalog default
```

Or use the controller verify tag on the advanced image-build playbook (see above).

### 2. Apply the fleet

**Manual** (manifest in repo root):

```bash
flightctl apply -f fleets/fleet-advanced.yaml
```

**Ansible** (controller API):

```bash
cd ansible
ansible-playbook playbooks/rhem-fleet-advanced.yml --ask-vault-pass
```

Template: [`ansible/templates/fleets/fleet-advanced.yaml.j2`](ansible/templates/fleets/fleet-advanced.yaml.j2). Tags: `repository` or `git-repository` (Git remote), `fleet` (apply), `verify` (REST read-back). The fleet playbook uses the same Git `Repository` resource as the Grafana fleet when git MOTD is enabled.

Set `rhem_fleet_advanced_enabled: false` to skip the playbook.

### 3. Verify control plane only

```bash
flightctl get fleet fleet-advanced -o yaml
flightctl get devices -l 'fleet=fleet-advanced'
```

An **empty device list is expected** until Phase B.

```bash
cd ansible
ansible-playbook playbooks/rhem-fleet-advanced.yml --tags verify --ask-vault-pass
```

Verify asserts: OS `catalogItemRef` matches `advancedbuild1` @ `1.0.0`, **no applications**, and Git MOTD config when enabled.

## Phase B — First image-mode device (when you have hardware or a VM)

1. Provision from **`advancedbuild1`** — bootc image, QCOW2 from [README.image-builds-advanced.md](README.image-builds-advanced.md), or lab install media.
2. Complete enrollment and **approve** the request ([Enrollment methods](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/discover-con_enrollment_methods)).
3. Confirm image mode: `flightctl get device/<name> -o yaml` → `status.capabilities.osMode: image`.
4. Add label **`fleet: fleet-advanced`** on the `Device` resource.
5. Watch rollout: `status.updated.status` → `UpToDate` (no application health summary expected).
6. On the device: `cat /etc/motd` and confirm SELinux is enforcing.

```bash
flightctl get devices -l 'fleet=fleet-advanced'
```

On the device (RHEL):

```bash
cat /etc/motd
getenforce
```

To change the banner without editing fleet YAML: update [`fleet-host-configs/fleet-advanced/etc/motd`](fleet-host-configs/fleet-advanced/etc/motd), push `main`, and wait for reconcile.

## Related documentation

| Topic | Link |
| --- | --- |
| OS catalog (`advancedbuild1`) | [README.image-builds-advanced.md](README.image-builds-advanced.md) |
| Grafana / application fleet (contrast) | [README.fleets-basic.md](README.fleets-basic.md) |
| Ansible fleet playbook | [ansible/README.md](ansible/README.md) |
| Managing device fleets | [Product doc — managing device fleets](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/plan-managing_device_fleets) |
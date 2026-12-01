# Software Catalog: quadlet application (Grafana demo)

Register an **application** catalog item with `spec.type: quadlet` so fleets deploy Grafana through Podman Quadlet (systemd) instead of a raw single-container app type. This lab item mirrors the manual demo:

```bash
podman run -d --rm --name grafana-demo -p 3000:3000 docker.io/grafana/grafana:latest-distroless-slim
```

Catalog registration only. Assigning the item to a fleet or device is a separate step — see [README.fleets-basic.md](README.fleets-basic.md) for the combined `testbuild1` + Grafana fleet (you can apply that fleet with **zero** matching devices; membership fills in after enrollment and labels).

**Fleet `catalogItemRef`:** On `flightctl-agent` 1.4.1, rolling out this quadlet item via `catalogItemRef` fails during device prefetch ([EDM-7035](https://redhat.atlassian.net/browse/EDM-7035)). This lab fleet uses **inline** `.container` instead; the catalog item remains for UI/API demos. Prior fleet template: [`fleets/backup/`](fleets/backup/).

## Quadlet vs container catalog type

| Field | OS image catalog (this repo) | Grafana (this doc) |
|-------|------------------------------|--------------------|
| `spec.type` | `os` | `quadlet` |
| `spec.category` | `system` | `application` |
| Artifact | bootc container in your registry | `docker.io/grafana/grafana` |
| Fleet `appType` | N/A (OS slot) | `quadlet` (must match catalog `type`) |

The workload image is still declared as artifact `type: container` with a versionless `uri`; the catalog version supplies the tag in `references.container`.

## Prerequisites

- RHEM installed and reachable over HTTPS from the Ansible controller (`https://` + your `rhem_fqdn`).
- After [ansible/playbooks/rhem-install-rpm.yml](ansible/playbooks/rhem-install-rpm.yml): PAM user credentials in `ansible/inventory/group_vars/rhem_servers/vault.yml`.
- Controller: Python 3.12+, Galaxy collection `flightctl.core`, and pip packages in [ansible/requirements-controller.txt](ansible/requirements-controller.txt) (see [ansible/README.md](ansible/README.md)).
- Optional on the RHEM host: `flightctl login` and `flightctl get catalog/default` (every org gets a `default` catalog).

## Manifest in this repo

[`catalog/applications/grafana-demo/catalogitem.yaml`](catalog/applications/grafana-demo/catalogitem.yaml) defines:

- Catalog item name: `grafana-demo` in catalog `default`
- Version `1.0.0` on channel `testing`, OCI tag `latest`
- `defaults.config.runAs: root` (quadlet catalog defaults allow `envVars`, `runAs`, `volumes` only)
- Port `3000:3000` and quadlet unit content belong in the **fleet/device** application spec when you deploy (separate task)

## Publish to the Software Catalog

### Ansible (recommended for this lab)

After [ansible/playbooks/rhem-install-rpm.yml](ansible/playbooks/rhem-install-rpm.yml):

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
python3 -m pip install -r requirements-controller.txt
ansible-playbook playbooks/rhem-catalog-grafana-demo.yml --ask-vault-pass
```

The catalog playbook runs API modules on **localhost** using `rhem_flightctl_connection.yml` and the repo manifest file (no manifest copy to the gateway). See [ansible/README.md](ansible/README.md) for tags and variables (`rhem_catalog_grafana.yml`, `rhem_flightctl_connection.yml`).

### Manual (`flightctl` on the RHEM host)

```bash
flightctl get catalog/default
flightctl apply -f catalog/applications/grafana-demo/catalogitem.yaml
flightctl get catalogitem grafana-demo --catalog default
flightctl get catalogitems --catalog default
```

Confirm in the Flight Control UI under **Software Catalog** → **Grafana demo (quadlet)**.

### Verification

Controller (repeat apply should report no change when the spec already matches):

```bash
cd ansible
ansible-playbook playbooks/rhem-catalog-grafana-demo.yml --tags verify --ask-vault-pass
python3 --version
```

RHEM gateway host (optional CLI):

```bash
flightctl get catalogitem grafana-demo --catalog default -o yaml
```

## Fleet (OS + Grafana + Excalidraw)

Full procedure (Phase A without a device, Phase B when you enroll one): **[README.fleets-basic.md](README.fleets-basic.md)**. Canonical manifest: [`fleets/lab-testbuild1-grafana.yaml`](fleets/lab-testbuild1-grafana.yaml) — Grafana **inline**, Excalidraw **`catalogItemRef`** (EDM-7035 repro); prior layouts in [`fleets/backup/`](fleets/backup/).

After **`testbuild1`**, **`grafana-demo`**, and **`excalidraw-demo`** exist in the catalog, apply the fleet from the Ansible controller (no `flightctl apply` on the gateway):

```bash
cd ansible
ansible-playbook playbooks/rhem-fleet-grafana-demo.yml --ask-vault-pass
```

Variables: `inventory/group_vars/rhem_servers/rhem_fleet_grafana.yml`. The application block matches the manual example below (`appType` must be `quadlet`).

## Manual fleet manifest (reference)

Reference the catalog item; `appType` must be `quadlet`:

```yaml
spec:
  template:
    spec:
      applications:
        - name: grafana-demo
          appType: quadlet
          catalogItemRef:
            catalog: default
            item: grafana-demo
            version: "1.0.0"
            channel: testing
          ports:
            - "3000:3000"
```

On this lab gateway (RHEM 1.4), do **not** combine `catalogItemRef` with quadlet `inline` in the same application block — the API returns a schema `oneOf` error. Product shape: `catalogItemRef` + `ports` only (blocked on devices by prefetch — [EDM-7035](https://redhat.atlassian.net/browse/EDM-7035)). **This repo fleet:** `inline` only ([`fleets/lab-testbuild1-grafana.yaml`](fleets/lab-testbuild1-grafana.yaml)). Alternative without catalog: `image` + `inline` (not both `catalogItemRef` and `inline`).

Devices need outbound access to pull `docker.io/grafana/grafana:latest-distroless-slim` unless you change `artifacts[].uri` in the catalog item to a mirror (for example `micro.lan:5000/...`).

**Verification (control plane):**

```bash
flightctl get fleet lab-testbuild1-grafana -o yaml
getenforce
```

## Lab notes

- **`latest` tag**: fine for a home lab; pin a tag or digest for reproducibility.
- **Grafana login**: default UI credentials are `admin` / `admin` (change on first login).
- **Related docs in this repo**: [README.fleets-basic.md](README.fleets-basic.md), [ansible/README.md](ansible/README.md) (API playbooks), [README.image-builds-advanced.md](README.image-builds-advanced.md), [README.scratchpad.md](README.scratchpad.md).

---

## Excalidraw demo (quadlet)

Register a second **application** catalog item for upstream Excalidraw, matching this manual Podman run (container listens on port 80; publish on host **5000**):

```bash
podman run -d --rm --name excalidraw-demo -p 5000:80 docker.io/excalidraw/excalidraw:latest
```

Catalog registration only (no fleet in this repo yet). Same quadlet vs container notes as Grafana above; assign via fleet/device `ports` when you deploy (for example `"5000:80"`).

### Manifest in this repo

[`catalog/applications/excalidraw-demo/catalogitem.yaml`](catalog/applications/excalidraw-demo/catalogitem.yaml) defines:

- Catalog item name: `excalidraw-demo` in catalog `default`
- Version `1.0.0` on channel `testing`, OCI tag `latest`
- Artifact `docker.io/excalidraw/excalidraw`
- `defaults.config.runAs: root`

### Publish Excalidraw to the Software Catalog

#### Ansible (recommended)

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
python3 -m pip install -r requirements-controller.txt
ansible-playbook playbooks/rhem-catalog-excalidraw-demo.yml --ask-vault-pass
```

Variables: `inventory/group_vars/rhem_servers/rhem_catalog_excalidraw.yml`. Set `rhem_catalog_excalidraw_enabled: false` to skip.

#### Manual (`flightctl` on the RHEM host)

```bash
flightctl get catalog/default
flightctl apply -f catalog/applications/excalidraw-demo/catalogitem.yaml
flightctl get catalogitem excalidraw-demo --catalog default
flightctl get catalogitems --catalog default
```

Confirm in the Flight Control UI under **Software Catalog** → **Excalidraw demo (quadlet)**.

#### Verification

Controller:

```bash
cd ansible
ansible-playbook playbooks/rhem-catalog-excalidraw-demo.yml --tags verify --ask-vault-pass
```

RHEM gateway host (optional CLI):

```bash
flightctl get catalogitem excalidraw-demo --catalog default -o yaml
getenforce
```

### Fleet reference (manual)

This lab fleet references the **catalog** for Excalidraw (not inline) to mirror the Grafana `catalogItemRef` shape that triggers [EDM-7035](https://redhat.atlassian.net/browse/EDM-7035) on devices. See [`fleets/lab-testbuild1-grafana.yaml`](fleets/lab-testbuild1-grafana.yaml). Roll back mistaken inline deploy: [`fleets/backup/lab-testbuild1-grafana.inline-excalidraw-2026-11-30.yaml`](fleets/backup/lab-testbuild1-grafana.inline-excalidraw-2026-11-30.yaml).

```bash
flightctl apply -f fleets/lab-testbuild1-grafana.yaml
flightctl get fleet lab-testbuild1-grafana -o yaml
getenforce
```

```yaml
        - name: excalidraw-demo
          appType: quadlet
          catalogItemRef:
            catalog: default
            item: excalidraw-demo
            version: "1.0.0"
            channel: testing
          ports:
            - "5000:80"
```

Ansible: `ansible/playbooks/rhem-fleet-grafana-demo.yml`; `rhem_fleet_excalidraw_app_deploy_via_catalog_ref: true` in `rhem_fleet_grafana.yml`. Set `rhem_fleet_excalidraw_enabled: false` to drop the app.

Devices need outbound access to pull `docker.io/excalidraw/excalidraw:latest` unless you mirror the image in `artifacts[].uri`.
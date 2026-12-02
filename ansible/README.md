# Ansible: RHEM connected RPM install

Automates the connected install described in [../README.rhem-install-rpm.md](../README.rhem-install-rpm.md) on a single RHEL 10 host (gateway + local `flightctl` CLI).

## Prerequisites (manual)

- RHEL 10 with sudo over SSH, Podman, active Edge Manager subscription, and firewall managed by firewalld.
- DNS `A`/`AAAA` for `rhem_fqdn` pointing at this host.
- `registry.redhat.io` credentials for `podman login`.
- Ansible control node with `ansible-playbook`, collections from `requirements.yml`, and **Python 3.12+** when using `flightctl.core` playbooks (catalog, and future fleet/image API automation).

## Layout

| Path | Purpose |
|------|---------|
| `requirements.yml` | Galaxy collections |
| `inventory/hosts.yml` | Target host(s) in group `rhem_servers` (`rhem_fqdn` per host) |
| `inventory/group_vars/rhem_servers/rhem.yml` | Non-secret variables |
| `inventory/group_vars/rhem_servers/vault.yml` | Secrets (not in git; see `vault.yml.example`) |
| `playbooks/rhem-install-rpm.yml` | Connected RPM install |
| `playbooks/rhem-image-builds.yml` | Worker on host; OCI repos, ImageBuild/Export via `flightctl.core`; ImagePromotion via Image Builder REST on localhost |
| `playbooks/rhem-imageexport-delete.yml` | Delete an `ImageExport` via Image Builder API (lab cleanup) |
| `playbooks/rhem-image-builds-advanced.yml` | Advanced bootc image on host; `CatalogItem` via API on localhost |
| `playbooks/rhem-catalog-grafana-demo.yml` | Grafana quadlet `CatalogItem` → `default` catalog ([README.catalog-quadlet.md](../README.catalog-quadlet.md)) |
| `playbooks/rhem-catalog-excalidraw-demo.yml` | Excalidraw quadlet `CatalogItem` → `default` catalog ([README.catalog-quadlet.md](../README.catalog-quadlet.md)) |
| `playbooks/rhem-fleet-grafana-demo.yml` | Grafana quadlet `Fleet` (inline app; catalog item demo-only — [EDM-7035](https://redhat.atlassian.net/browse/EDM-7035)) |
| `playbooks/rhem-fleet-advanced.yml` | Advanced OS `Fleet` (`advancedbuild1` + Git MOTD; no applications — [README.fleets-advanced.md](../README.fleets-advanced.md)) |
| `tasks/rhem_flightctl_render_and_apply.yml` | Shared: Jinja → `flightctl_resource` / `flightctl_image_builder` (no `flightctl apply`); `Repository` via REST |
| `tasks/rhem_flightctl_apply_repository_rest.yml` | OCI/Git `Repository`: POST/PUT `/api/v1/repositories` (workaround `flightctl_resource` `SecretStr` on `ociAuth`) |
| `tasks/rhem_flightctl_apply_imagepromotion_ib.yml` | `ImagePromotion`: GET/POST `/_/imagebuilder/api/v1/imagepromotions` (create-only; not in `flightctl_image_builder*`) |
| `tasks/rhem_flightctl_apply_fleet_rest.yml` | Fleet-only: REST apply (workaround `flightctl.core` Fleet pydantic validation) |
| `tasks/rhem_flightctl_bearer_oidc_password.yml` | Control-plane OIDC password bearer |
| `tasks/rhem_flightctl_verify_fleet_rest.yml` | Grafana fleet verify over REST |
| `tasks/rhem_flightctl_verify_fleet_advanced_rest.yml` | Advanced fleet verify over REST (OS only, empty applications) |
| `tasks/rhem_flightctl_wait_imagebuild.yml` | Poll `flightctl_image_builder_info` until build completes |
| `tasks/rhem_flightctl_wait_imagepromotion.yml` | Poll Image Builder REST for `ImagePromotion` Ready conditions |
| `tasks/rhem_flightctl_wait_imageexport.yml` | Poll `flightctl_image_builder_info` for `ImageExport` (QCOW2) |
| `tasks/rhem_flightctl_bearer_from_refresh.yml` | OIDC refresh → bearer for Image Builder API modules |
| `tasks/rhem_flightctl_resolve_inventory_target.yml` | Localhost API plays: `rhem_fqdn` from inventory (`rhem_target` when multiple RHEM servers) |
| `templates/imagebuilds/*.j2` | API manifests for Repository, ImageBuild, ImageExport, ImagePromotion (rendered on controller) |
| `templates/advancedbuilds/*.j2` | Containerfile, `config.toml`, registry drop-in, advanced `CatalogItem` |
| `templates/fleets/*.j2` | Fleet definitions (e.g. Grafana quadlet + `catalogItemRef`) |
| `files/imagebuilder-worker-subscription.conf` | Quadlet drop-in for RHSM mounts on the worker |
| `inventory/group_vars/rhem_servers/rhem_imagebuilds.yml` | Simplified ImageBuild variables (non-secret) |
| `inventory/group_vars/rhem_servers/rhem_advanced_imagebuilds.yml` | Advanced build variables (non-secret; uses registry vars from `rhem_imagebuilds.yml`) |
| `inventory/group_vars/rhem_servers/rhem_flightctl_connection.yml` | Shared `flightctl.core` API host, TLS, username (password in vault) |
| `inventory/group_vars/rhem_servers/rhem_catalog_grafana.yml` | Grafana catalog apply toggles and item name |
| `inventory/group_vars/rhem_servers/rhem_catalog_excalidraw.yml` | Excalidraw catalog apply toggles and item name |
| `inventory/group_vars/rhem_servers/rhem_fleet_grafana.yml` | Grafana + Excalidraw fleet names, inline/catalog refs, optional Git MOTD `gitRef` |
| `inventory/group_vars/rhem_servers/rhem_fleet_advanced.yml` | Advanced OS fleet name/selector, `advancedbuild1` catalog ref, optional Git MOTD `gitRef` |
| `templates/repositories/rh-edge-manager-demo-git.yaml.j2` | Public Git `Repository` for fleet host configs |

## Inventory model

Group **`rhem_servers`** lists full RHEM lab instances: one RHEL machine per host entry, with the connected RPM stack (including `flightctl-gateway.service` and the rest of the gateway) on **that same host** as SSH target `ansible_host`. This repo does not model a remote API gateway separate from the RHEM server.

On each inventory host, set **`rhem_fqdn`** (and optionally `rhem_base_domain`) to that machine’s HTTPS name. Localhost API playbooks build `https://{{ rhem_fqdn }}` from [`rhem_flightctl_connection.yml`](inventory/group_vars/rhem_servers/rhem_flightctl_connection.yml) after [`rhem_flightctl_resolve_inventory_target.yml`](tasks/rhem_flightctl_resolve_inventory_target.yml) copies `rhem_fqdn` from the chosen inventory host.

Extra var **`rhem_target`** selects **which RHEM server** when inventory lists more than one host (for example `rhem` and `rhem2`). It is an inventory hostname under `rhem_servers`, not a different role from the SSH host.

## Variables

Set **`rhem_fqdn`** on each host under `inventory/hosts.yml`. Edit `inventory/group_vars/rhem_servers/rhem.yml` for RHSM repo id, firewall ports, and demo TLS behaviour.

**Localhost API playbooks** (catalog, fleet apply, image-build API plays) run on the controller and resolve the target server via `rhem_flightctl_resolve_inventory_target.yml`: if exactly one host is in `rhem_servers`, that host’s `rhem_fqdn` is used automatically; with multiple RHEM servers, pass **`-e rhem_target=<inventory_hostname>`** (for example `-e rhem_target=rhem2.hex.blasco.id.au`).

Secrets in `vault.yml` (copy from `vault.yml.example`):

- `rhem_pam_password` — PAM issuer UI user password (control-plane `flightctl_resource*` via OIDC password grant)
- `rhem_flightctl_refresh_token` — OIDC **refresh token** for `flightctl_image_builder*` (ImageBuild / ImageExport on `/_/imagebuilder`)
- `rhem_registry_username` / `rhem_registry_password` — Red Hat registry login (host `podman login` and OCI `Repository` ociAuth)
- `rhem_advanced_qcow2_user_password` — `bootc-image-builder` `config.toml` user password (advanced QCOW2)
- Optional: `rhem_built_registry_username` / `rhem_built_registry_password` — private push registry auth

Image-build toggles, `ImageExport`, and registry hostnames: `inventory/group_vars/rhem_servers/rhem_imagebuilds.yml`. Advanced build names, QCOW2, packages, and binding: `rhem_advanced_imagebuilds.yml`.

## Collections and controller Python

Galaxy collections (includes `flightctl.core` for RHEM API playbooks):

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
```

`flightctl.core` modules call the RHEM HTTPS API from the **Ansible controller** (not over SSH to the gateway). The controller must run **Python 3.12 or newer** and the pip packages in `requirements-controller.txt`:

```bash
python3 --version   # expect 3.12+
python3 -m pip install -r requirements-controller.txt
```

The RHEM gateway must be **API version 1.3+** (1.4 RPM in this lab). The controller needs DNS/network reachability to `https://{{ rhem_fqdn }}` for catalog and other API playbooks.

RHEL verification on the controller:

```bash
python3 --version
python3 -m pip show flightctl-client PyYAML jsonpatch jsonschema
ansible-galaxy collection list flightctl.core
```

## Secrets

```bash
cp inventory/group_vars/rhem_servers/vault.yml.example \
   inventory/group_vars/rhem_servers/vault.yml
# edit vault.yml, then:
ansible-vault encrypt inventory/group_vars/rhem_servers/vault.yml
```

For a lab-only host you may leave `vault.yml` unencrypted (still gitignored); do not commit it.

### Image Builder API refresh token (`rhem_flightctl_refresh_token`)

`flightctl_image_builder` and `flightctl_image_builder_info` call **`https://{{ rhem_fqdn }}/_/imagebuilder`** (see `rhem_flightctl_image_builder_host` in `rhem_flightctl_connection.yml`). Password auth is resolved against the **main** gateway URL, so playbooks exchange a vault-stored **OIDC refresh token** for a short-lived bearer token at the start of the localhost API play.

Obtain the refresh token once from a machine where you already ran `flightctl login` (control node or admin workstation — not committed to git):

```bash
grep '^  refresh-token:' ~/.config/flightctl/client.yaml | awk '{print $2}'
```

Paste the value into `vault.yml` as `rhem_flightctl_refresh_token`. When the refresh token is rotated or revoked, update vault and re-run the playbook. Do not store access or id tokens in vault; they expire quickly.

## Run

From this directory (`ansible/`):

```bash
ansible-playbook playbooks/rhem-install-rpm.yml --ask-vault-pass
```

If vault is not encrypted, omit `--ask-vault-pass`.

### Play order and tags

Tasks run in this order (aligned with the manual README):

1. **`prepare`** — RHEL check, Podman, FQDN hostname, firewalld, `/etc/flightctl` directory
2. **`install`** — RHSM repo, registry login, `flightctl-services` RPM, **then** ensure `service-config.yaml` uses package defaults (from `.rpmnew` when present, else the live file on first install), set `baseDomain`, flush handlers, start `flightctl.target`, wait for gateway
3. **`pam`** — PAM admin group/user in `flightctl-pam-issuer`
4. **`cli`** — `flightctl-cli`, optional CA trust, `flightctl login`
5. **`verify`** — Ports, gateway, DNS from controller, summary

Service configuration tasks are tagged **`install` only** and run **after** the RPM is installed (they need `/etc/flightctl/service-config.yaml` and/or `service-config.yaml.rpmnew` on the host).

| Tag | Main steps |
|-----|------------|
| `prepare` | Hostname, firewalld, `/etc/flightctl` directory |
| `install` | Repo, registry, RPM, service config (`.rpmnew` or fresh `service-config.yaml`), `flightctl.target` |
| `pam` | Container admin group/user |
| `cli` | CLI package and login |
| `verify` | Post-install checks |

For a full connected install, run without `--tags` or use:

```bash
ansible-playbook playbooks/rhem-install-rpm.yml --ask-vault-pass
```

Partial run (must include `install` if the host has no RHEM packages yet):

```bash
ansible-playbook playbooks/rhem-install-rpm.yml --tags prepare,install --ask-vault-pass
```

## Image builds

After `rhem-install-rpm.yml` succeeds on the same inventory:

```bash
ansible-playbook playbooks/rhem-image-builds.yml --ask-vault-pass
```

### Play order and tags (`rhem-image-builds.yml`)

1. **`worker`** — Quadlet subscription drop-in, `imagebuilderWorker` keys in `service-config.yaml`, worker running ([product doc](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/configure-con_configuring_imagebuilder_worker_subscription_rhel))
2. **`repositories`** (localhost) — OIDC password bearer + REST apply for `Repository` manifests from `templates/imagebuilds/` ([OCI repository](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/configure-configuring_an_oci_repository)); see [OCI Repository and `flightctl.core`](#oci-repository-and-flightctlcore) below
3. **`imagebuild`** (localhost) — `flightctl_image_builder_info` then create-only `flightctl_image_builder` for `ImageBuild` (skips create when the build already exists; the collection module does not treat `state=present` as upsert); optional wait via `flightctl_image_builder_info`
4. **`imageexport`** (localhost) — `flightctl_image_builder` `ImageExport` QCOW2 when `rhem_imageexport_enabled: true`; runs **before** promotion when catalog includes disk formats
5. **`promotion`** (localhost) — Image Builder REST (`/_/imagebuilder/api/v1/imagepromotions`) for `ImagePromotion` when `rhem_imagebuild_promotion_enabled: true` ([publish from CLI](https://docs.redhat.com/en/documentation/red_hat_edge_manager/1.4/configure-proc_image_build_catalog_cli)); default lab adds `exportFormats: [qcow2]` when export is enabled (not `container` on gateway 1.4.1). **Order:** ImageBuild (matching `rhem_imagepromotion_image_build_ref`) → ImageExport (`rhem_imageexport_name`, typically `{{ rhem_imagebuild_name }}-qcow2`) → promotion.
6. **`verify`** — Worker and registry on host; REST list for `Repository`; `flightctl_image_builder_info` for ImageBuild/Export; Image Builder REST GET for `ImagePromotion`; `flightctl_resource_info` for catalog items on localhost

| Tag | Main steps |
|-----|------------|
| `worker` | RHSM mounts, `rpmRepoAdd` / `rpmRepoEnable`, worker service |
| `repositories` | `registry-redhat-io` and built-registry `Repository` resources |
| `imagebuild` | Apply `ImageBuild` (waits by default when promotion is enabled via `rhem_imagebuild_wait_complete`) |
| `imageexport` | Apply `ImageExport` (`testbuild1-qcow2`); optional `flightctl download` when `rhem_imageexport_download_enabled` |
| `promotion` | Software Catalog `ImagePromotion` (waits via `rhem_imagepromotion_wait_complete` when enabled) |
| `verify` | Post-config checks |

Configure worker and repos only (no build):

```bash
ansible-playbook playbooks/rhem-image-builds.yml --tags worker,repositories --ask-vault-pass
```

A full run with default lab vars can take **30+ minutes** while the worker completes the build, QCOW2 export, and promotion (`rhem_imagebuild_wait_complete`, `rhem_imageexport_wait_complete`, `rhem_imagepromotion_wait_complete`). Set those to `false` for a quick manifest-only apply, then re-run with `--tags imagebuild,imageexport,promotion,verify` after the build finishes.

QCOW2 export only (build already complete):

```bash
ansible-playbook playbooks/rhem-image-builds.yml --tags imageexport,verify --ask-vault-pass
```

Disable catalog QCOW2 artifact but keep file export: set `rhem_imagebuild_promotion_export_qcow2: false` in `rhem_imagebuilds.yml`. Disable export entirely: `rhem_imageexport_enabled: false`.

**Re-promote a new build version** (`flightctl new-version imagebuild/...`): set `rhem_imagebuild_name`, `rhem_imageexport_name` (suffix `-qcow2`), and `rhem_imagepromotion_image_build_ref` to the new build name; use `rhem_imagepromotion_target_type: ExistingCatalogItem` when the catalog item already exists; bump `rhem_catalog_item_version`. Create-only apply skips POST if `rhem_imagepromotion_name` already exists — use a new promotion name or delete the old promotion in the lab.

### ImagePromotion and `flightctl.core`

`flightctl.core.flightctl_resource` does not support `kind: ImagePromotion` (`Invalid Kind ImagePromotion` in collection constants). `flightctl_image_builder` / `flightctl_image_builder_info` cover **ImageBuild** and **ImageExport** only. This repo applies and polls promotions with REST against `rhem_flightctl_image_builder_host` and the same vault **OIDC refresh token** as other Image Builder calls.

RHEL verification after image-build playbook:

```bash
# On RHEM host
sudo systemctl is-active flightctl-imagebuilder-worker.service

# On Ansible controller (re-run verify tag or CLI on gateway)
ansible-playbook playbooks/rhem-image-builds.yml --tags verify --ask-vault-pass
flightctl get repository
flightctl get imageexport/testbuild1-qcow2
flightctl get imagepromotion/testbuild1-promotion
flightctl logs imagebuild/testbuild1 -f
```

New control-plane playbooks should follow the same pattern: Jinja under `templates/`, `include_tasks: ../tasks/rhem_flightctl_render_and_apply.yml`, `module_defaults` from `rhem_flightctl_connection.yml`, and **no** `command: flightctl apply`.

### OCI Repository and `flightctl.core`

With `flightctl-client` 1.4.x (see `requirements-controller.txt`), OCI `Repository` models store `spec.ociAuth.password` as pydantic `SecretStr`. After a successful create or update, `flightctl.core.flightctl_resource` and `flightctl_resource_info` call the client’s `to_dict()` and pass nested `SecretStr` values to Ansible’s `exit_json`, which fails with:

`Module failed: Value of unknown type: <class 'pydantic.types.SecretStr'>`

This is **not** a vault or gateway misconfiguration. The API call may succeed before Ansible reports failure.

**Workaround in this repo:** `rhem_flightctl_render_and_apply.yml` routes `kind: Repository` through `rhem_flightctl_apply_repository_rest.yml` (POST/PUT `/api/v1/repositories`, same OIDC bearer as fleet REST). The image-builds `verify` tag lists repositories with REST instead of `flightctl_resource_info`.

**Upstream:** The `flightctl.core` collection should JSON-sanitize SDK results before `exit_json` (for example `model_dump(mode='json')` or unwrap `SecretStr`). Consider filing against the Flight Control Ansible collection with repro: `Repository` + `ociAuth` + `flightctl-client>=1.4`.

**Troubleshooting:** If an older checkout still calls `flightctl_resource` for OCI repos and you see the `SecretStr` error on task **Ensure Flight Control resource is present**, update to a tree that includes the REST repository apply, or apply manifests with `flightctl apply` on the gateway and skip `--tags repositories`.

## Software Catalog: Grafana quadlet

After `rhem-install-rpm.yml` succeeds, install controller pip deps and collections (see [Collections and controller Python](#collections-and-controller-python)), then:

```bash
ansible-playbook playbooks/rhem-catalog-grafana-demo.yml --ask-vault-pass
```

The playbook reads [`catalog/applications/grafana-demo/catalogitem.yaml`](../catalog/applications/grafana-demo/catalogitem.yaml) on the controller and applies it with `flightctl.core.flightctl_resource` (`kind: CatalogItem`, `catalog_name: default`). It does not copy a manifest to the RHEM host or require `flightctl` CLI on the gateway for catalog publish. Fleet deployment is not part of this playbook.

Connection settings: `rhem_fqdn` from inventory (see above), `rhem_flightctl_connection.yml`, and `rhem_pam_password` in vault (same PAM user as `flightctl login` on the host).

### Tags (`rhem-catalog-grafana-demo.yml`)

| Tag | Main steps |
|-----|------------|
| `catalog` | Assert manifest on controller, `flightctl_resource` apply, `flightctl_resource_info` |
| `verify` | API catalog item lookup and summary |

Re-apply catalog item only (localhost API play):

```bash
ansible-playbook playbooks/rhem-catalog-grafana-demo.yml --tags catalog --ask-vault-pass
```

Set `rhem_catalog_grafana_enabled: false` in `rhem_catalog_grafana.yml` to skip the play.

RHEL verification after a successful run (controller — API object):

```bash
ansible-playbook playbooks/rhem-catalog-grafana-demo.yml --tags verify --ask-vault-pass
```

On the RHEM host (optional CLI checks):

```bash
flightctl get catalogitem grafana-demo --catalog default
```

## Software Catalog: Excalidraw quadlet

Same prerequisites and connection settings as Grafana. Manifest: [`catalog/applications/excalidraw-demo/catalogitem.yaml`](../catalog/applications/excalidraw-demo/catalogitem.yaml).

```bash
ansible-playbook playbooks/rhem-catalog-excalidraw-demo.yml --ask-vault-pass
```

Tags match `rhem-catalog-grafana-demo.yml` (`catalog`, `verify`). Set `rhem_catalog_excalidraw_enabled: false` in `rhem_catalog_excalidraw.yml` to skip.

```bash
ansible-playbook playbooks/rhem-catalog-excalidraw-demo.yml --tags verify --ask-vault-pass
flightctl get catalogitem excalidraw-demo --catalog default
```

## Advanced image builds

After `rhem-install-rpm.yml`, and preferably `rhem-image-builds.yml --tags repositories` so RHEM has the `micro-lan-built` OCI `Repository`:

```bash
ansible-playbook playbooks/rhem-image-builds-advanced.yml --ask-vault-pass
```

### Play order and tags (`rhem-image-builds-advanced.yml`)

1. **`prereq`** — RHSM repo, `registry.redhat.io` login, lab registry drop-in for Podman (HTTPS skip-TLS)
2. **`earlybinding`** — `flightctl login` if needed; `flightctl certificate request` → `config.yaml` (early binding)
3. **`context`** — Build directory and rendered `Containerfile`
4. **`build`** — `podman build` (async; may take 30+ minutes)
5. **`push`** — `podman push` to `micro.lan:5000/advancedbuild1:latest`
6. **`qcow2`** — `bootc-image-builder` → `${rhem_advanced_build_dir}/output/qcow2/disk.qcow2` (default lab `config.toml` user from vault)
7. **`promotion`** — Apply `CatalogItem` to the Software Catalog (not `ImagePromotion`; there is no `ImageBuild` on this path)
8. **`verify`** — Registry probe, QCOW2 path, API/CLI catalog item lookup

| Tag | Main steps |
|-----|------------|
| `prereq` | Entitlement, registry logins, `registries.conf.d` drop-in |
| `earlybinding` | Enrollment cert embedded in `config.yaml` |
| `context` | `/etc/flightctl/advancedbuilds/advancedbuild1` layout |
| `build` | `podman build` |
| `push` | Push to lab registry |
| `qcow2` | `config.toml`, pull `rhel10/bootc-image-builder`, privileged `podman run` |
| `promotion` (localhost) | `flightctl_resource` `CatalogItem` (`rhem_advanced_catalog_enabled`) |
| `verify` | Podman image, registry tags, QCOW2 stat, catalog item listing |

Render context and renew enrollment cert only (no rebuild):

```bash
ansible-playbook playbooks/rhem-image-builds-advanced.yml --tags earlybinding,context --ask-vault-pass
```

Set `rhem_advanced_regenerate_enrollment_cert: true` in `rhem_advanced_imagebuilds.yml` to replace `config.yaml`, then re-run `build` and `push`.

Catalog only after a manual or prior `podman push`:

```bash
ansible-playbook playbooks/rhem-image-builds-advanced.yml --tags promotion,verify --ask-vault-pass
```

QCOW2 only (image already built and in local Podman storage):

```bash
ansible-playbook playbooks/rhem-image-builds-advanced.yml --tags qcow2,verify --ask-vault-pass
```

Set `rhem_advanced_qcow2_enabled: false` to skip disk export. Set `rhem_advanced_qcow2_config_enabled: false` to run `bootc-image-builder` without `config.toml` (no console user baked in).

RHEL verification after advanced build (target host):

```bash
dnf list installed podman
sudo podman images micro.lan:5000/advancedbuild1:latest
sudo podman images registry.redhat.io/rhel10/bootc-image-builder
curl -kfsS "https://micro.lan:5000/v2/advancedbuild1/tags/list"
test -f /etc/flightctl/advancedbuilds/advancedbuild1/output/qcow2/disk.qcow2
flightctl get catalogitem advancedbuild1 --catalog default
flightctl get catalogitems --catalog default
```

## Fleet: `testbuild1` OS + Grafana and Excalidraw quadlets

Manual: [README.fleets-basic.md](../README.fleets-basic.md). After catalog items **`testbuild1`** (image builds playbook), **`grafana-demo`**, and **`excalidraw-demo`** exist:

Optional gateway CLI checks (when the RHEM host is available): [README.fleets-basic.md — Optional `flightctl` catalog checks](../README.fleets-basic.md#optional-flightctl-catalog-checks-when-the-gateway-is-available).

```bash
ansible-playbook playbooks/rhem-fleet-grafana-demo.yml --tags repository,fleet --ask-vault-pass
ansible-playbook playbooks/rhem-fleet-grafana-demo.yml --tags verify --ask-vault-pass
```

| Tag | Main steps |
|-----|------------|
| `repository` / `git-repository` | Render `templates/repositories/rh-edge-manager-demo-git.yaml.j2`, `flightctl_resource` Git `Repository` |
| `fleet` | Render fleet template (Grafana inline + Excalidraw `catalogItemRef` + optional `config` gitRef), OIDC password grant, POST/PUT `/api/v1/fleets` (`rhem_flightctl_apply_fleet_rest.yml`; not `flightctl_resource`) |
| `verify` | REST GET fleet (+ git config asserts), `flightctl_resource_info` for Repository when git MOTD enabled (`rhem_flightctl_verify_fleet_rest.yml`, `rhem_flightctl_verify_git_repository.yml`) |

Set `rhem_fleet_grafana_enabled: false` to skip. The fleet can exist with **zero** members until a device is enrolled and labeled `fleet: <rhem_fleet_grafana_selector_label_value>` (enrollment not in this playbook).

## Fleet: `advancedbuild1` OS + Git MOTD (no applications)

Manual: [README.fleets-advanced.md](../README.fleets-advanced.md). After catalog item **`advancedbuild1`** @ `1.0.0` exists ([README.image-builds-advanced.md](../README.image-builds-advanced.md)):

```bash
ansible-playbook playbooks/rhem-fleet-advanced.yml --tags repository,fleet --ask-vault-pass
ansible-playbook playbooks/rhem-fleet-advanced.yml --tags verify --ask-vault-pass
```

| Tag | Main steps |
|-----|------------|
| `repository` / `git-repository` | Render `templates/repositories/rh-edge-manager-demo-git.yaml.j2`, `flightctl_resource` Git `Repository` |
| `fleet` | Render [`templates/fleets/fleet-advanced.yaml.j2`](templates/fleets/fleet-advanced.yaml.j2) (OS + optional `config` gitRef), OIDC password grant, POST/PUT `/api/v1/fleets` (`rhem_flightctl_apply_fleet_rest.yml`) |
| `verify` | REST GET fleet (`rhem_flightctl_verify_fleet_advanced_rest.yml`), `flightctl_resource_info` for Repository when git MOTD enabled |

Set `rhem_fleet_advanced_enabled: false` to skip. Label devices with `fleet: <rhem_fleet_advanced_selector_label_value>` (`fleet-advanced` in the lab vars file) for Phase B rollout.

RHEL verification (gateway or controller with CLI login):

```bash
dnf list installed flightctl-cli
flightctl get catalogitem advancedbuild1 --catalog default
flightctl get fleet fleet-advanced -o yaml
```

On a labeled device:

```bash
cat /etc/motd
getenforce
```

## RHEL verification (on the target after a successful run)

```bash
sudo systemctl is-active flightctl-gateway.service
sudo ss -tlnp | grep -E ':443|:7443'
flightctl version
dig +short "$(hostname -f)"
```

## Notes

- On a **first** `flightctl-services` install, RPM places full defaults at `/etc/flightctl/service-config.yaml` (no `.rpmnew`). On upgrade, defaults may appear as `service-config.yaml.rpmnew`; the playbook copies from `.rpmnew` when it exists. Only `global.baseDomain` is patched. Do not replace the file with a minimal YAML snippet.
- `rhem_render_quadlets_on_config` defaults to `false`. `flightctl-standalone render quadlets` expects a source tree and fails on an RPM-only host.
- PAM password hashing runs on the **RHEM host** via `openssl passwd -6` (same as the manual install README); no extra Python packages on the Ansible controller.
- Changing `service-config.yaml` notifies a handler that restarts `flightctl.target`.
- PAM users are created inside the `flightctl-pam-issuer` container, not in `/etc/passwd` on the host.
- Enrollment approval (`flightctl approve …`) is post-install and not part of this playbook.
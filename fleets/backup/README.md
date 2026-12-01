# Fleet manifest backups

Snapshots of [`lab-testbuild1-grafana`](../lab-testbuild1-grafana.yaml) before material spec changes (restore with `flightctl apply -f <file>` on the RHEM gateway).

| File | Notes |
|------|--------|
| `lab-testbuild1-grafana.catalogItemRef-2026-11-30.yaml` | Grafana app via `catalogItemRef` → `grafana-demo` @ 1.0.1; device prefetch failures ([EDM-7035](https://redhat.atlassian.net/browse/EDM-7035)) on agent 1.4.1 |
| `lab-testbuild1-grafana.inline-grafana-only-2026-11-30.yaml` | Grafana **inline** quadlet only (no `excalidraw-demo`); restore before adding Excalidraw to the fleet |
| `lab-testbuild1-grafana.inline-excalidraw-2026-11-30.yaml` | Grafana inline + Excalidraw **inline** (accidental deploy); superseded by catalog `catalogItemRef` for Excalidraw |
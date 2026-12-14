# Compatibility and testing notes

## Version support policy

This BETA uses explicit TrueNAS version gates. Do not remove a gate merely to make the installer run on a local server.

A version may be added only after:

1. Reading the live API schema or official API docs for VM, VM device, dataset and network methods.
2. Verifying the required methods exist.
3. Confirming the VM creation payload fields for UEFI, OVMF, autostart, memory and CPU resources.
4. Confirming disk and NIC device schemas.
5. Running unit/mocked tests for duplicate-resource refusal and preview-mode no-write behavior.

## Checked versions

- `TrueNAS-26.0.0-BETA.2`
  - The user-provided `TrueNAS-26.0.0-BETA.2` `core.get_methods` capture was parsed locally (805 method definitions). The installer now validates filesystem-dataset, zvol, VM, DISK/NIC, and VM-start payload templates against accepted argument schemas, and rechecks exact write payloads immediately before invocation. This is schema evidence only; no write was executed as part of this validator change.
  - On 2026-10-15, a user-reported full live install and completed HAOS onboarding succeeded with the official Home Assistant OS 18.3 image using installer code commit `7494d9711f1656fbf88bbe3f7a2801cac50046e7`.
  - The disposable test VM and installer-created storage were removed after validation; unrelated VMs and devices were preserved.
  - This is a single-environment validation, not a claim for other TrueNAS releases.

- `TrueNAS-27.0.0`
  - Payloads were first checked against the published 27.0.0 API docs (api.truenas.com/v27.0.0).
  - On 2026-12-14, a live read-only `--preview` ran on a `TrueNAS-27.0.0` host with installer commit `8954d5015912dca5392783aef74599b0fbd2ac42`. The version gate accepted `TrueNAS-27.0.0`. All required methods were present, and every write payload (dataset, zvol, VM, DISK/NIC, VM start) validated against the live `core.get_methods` schemas. It planned `haos_ova-18.4.qcow2.xz` with a verified SHA-256, a 32 GiB zvol, UEFI/`OVMF_CODE.fd` and an existing bridge. It exited 0 with nothing created.
  - On 2026-12-14, a full live install with `--no-start --test-limits` ran on the same `TrueNAS-27.0.0` host through the pinned launcher at commit `8954d5015912dca5392783aef74599b0fbd2ac42`. It created the zvol and VM, then converted `haos_ova-18.4.qcow2.xz` onto the zvol. A read-back via `vm.query` and `pool.dataset.query` matched the plan: 2 vCPU, 2048 MiB, HOST-MODEL, UEFI/`OVMF_CODE.fd`, autostart off, VIRTIO DISK at `/dev/zvol/<pool>/haos-vms/haostest` with THREADS io, VIRTIO NIC on the chosen bridge, and a 32 GiB zvol. The VM was then started manually. It took a DHCP lease (hostname `homeassistant`), the HAOS observer on port 4357 reported "Supervisor: Connected", and the user reported that the Home Assistant UI loaded on port 8123. The disposable test VM and its zvol were then removed; unrelated VMs were preserved.
  - The same host already runs a HAOS VM with the installer's CPU mode, bootloader and OVMF settings.
  - This preview found that HAOS 18.5 publishes no OVA image; the installer now uses the newest stable release that does.

## Not yet proven

- Full live HAOS install on `TrueNAS-25.10.x`.
- Other 26.0.0-BETA.x builds, stable releases, and other TrueNAS versions.

## Official image source

The installer selects the latest non-draft, non-prerelease Home Assistant OS release from:

- <https://github.com/home-assistant/operating-system/releases>

It selects the `haos_ova-<version>.qcow2.xz` asset and compares the downloaded image against the SHA-256 digest and expected size reported by GitHub's release asset API before converting the image. Because GitHub supplies both the artifact and digest, this detects corruption or mismatch but is not an independent signature.

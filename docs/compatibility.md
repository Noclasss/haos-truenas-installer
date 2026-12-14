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

- `TrueNAS-27.0.0` (provisional)
  - Gate added after checking the published 27.0.0 API docs (api.truenas.com/v27.0.0): every required method is listed, and the installer's vm.create, DISK/NIC vm.device.create, vm.start {overcommit} and FILESYSTEM/VOLUME pool.dataset.create payloads match the documented schemas. An existing HAOS VM on a 27.0.0 host runs with the same cpu_mode/bootloader/OVMF settings.
  - Not yet run against a live 27.0.0 `core.get_methods` capture. The installer still validates every write against live runtime schemas, and it aborts on mismatch before changing anything.

## Not yet proven

- Full live HAOS install on `TrueNAS-25.10.x`.
- Live read-only preview and full install on `TrueNAS-27.0.x`.
- Other 26.0.0-BETA.x builds, stable releases, and other TrueNAS versions.

## Official image source

The installer selects the latest non-draft, non-prerelease Home Assistant OS release from:

- <https://github.com/home-assistant/operating-system/releases>

It selects the `haos_ova-<version>.qcow2.xz` asset and compares the downloaded image against the SHA-256 digest and expected size reported by GitHub's release asset API before converting the image. Because GitHub supplies both the artifact and digest, this detects corruption or mismatch but is not an independent signature.

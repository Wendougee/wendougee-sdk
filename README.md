# Wendougee Open Protocols

**Languages:** **English** · [简体中文](./README.zh-CN.md)

Official open protocol documentation for Wendougee products. This repository is the reference for developers who implement host software or device firmware that interoperates with Wendougee products.

## Protocol index

| Protocol | Supported models | Transport | Version | Status | Specification |
|---|---|---|---|---|---|
| Wendougee Scale BLE Protocol | DATA-S, LITA, SIGMA | Bluetooth Low Energy (GATT) | 2.2.0 | Published | [English (reference)](./wendougee-scale.md) · [简体中文](./wendougee-scale.zh-CN.md) |

This table is the authoritative index of protocols published in this repository. Each protocol has its own versioned specification. Future protocols will be added here as separate documents.

## Integration and community

Device vendors intending to integrate with Wendougee protocols must join the [official Wendougee Discord community](https://discord.gg/2U6wna55H5) and contact an administrator to register the approved product identifier prefix before use.

For the Wendougee Scale BLE Protocol, the advertised Complete Local Name is `<product identifier prefix>_<unique identifier>`, for example `wendougee_000001` and `wendougee_000002`. Each device must use a unique name to avoid conflicts.

## Wendougee Scale BLE Protocol

The Wendougee Scale BLE Protocol defines the Bluetooth Low Energy GATT interface and application-layer protocol used by a host application to communicate with the Wendougee scale on the supported machine models.

**Full specification:** [English (normative reference)](./wendougee-scale.md) · [简体中文](./wendougee-scale.zh-CN.md)

| Field | Value |
|---|---|
| Document identifier | WENDOUGEE-SCALE-BLE |
| Specification version | 2.2.0 |
| Status | Published |
| Publication date | 2026-12-16 |
| Supported models | DATA-S, LITA, SIGMA |
| Minimum app version | 3.3.0+ |
| License | MIT |

### Supported models, firmware, and app requirements

The official Wendougee app must be version 3.3.0 or later.

| Model | Host firmware version | Bluetooth firmware version | Notes |
|---|---|---|---|
| DATA-S | 18713 | 208 | |
| LITA | 22439 | 325 | Firmware currently in beta. |
| SIGMA | 22439 | 325 | Open scale protocol currently in beta. |

**SIGMA beta access.** Contact an administrator and provide the device number to have the SIGMA open scale protocol enabled on the backend.

### App downloads

#### Latest app-store release

Download the latest Wendougee app release from the official page: <https://app.wendougee.com/>.

<a href="https://app.wendougee.com/"><img src="./assets/app-download-qr.png" alt="QR code for the latest Wendougee app release" width="220"></a>

#### Daily BETA app build

A daily BETA build of the app is also available: <https://dqr.cn/oeSKLn/qyAKX7B>.

<a href="https://dqr.cn/oeSKLn/qyAKX7B"><img src="./assets/app-download-beta-qr.png" alt="QR code for the Wendougee daily BETA app build" width="220"></a>

Scan either QR code with a mobile device to open the corresponding download page. The daily BETA build may be updated more frequently and may be less stable than the latest app-store release. The minimum supported app version is 3.3.0+.

### GATT interface at a glance

| Attribute | UUID | Properties |
|---|---|---|
| Service | `E10355E4-C3F8-41FA-A5CF-C4B7CEE9A553` | Primary Service |
| Notify characteristic | `D34FA498-51AE-4541-89D7-1B4CBE708534` | Notify |
| Write characteristic | `7CF726E0-ADE3-4AEB-9F6F-6C35999CEA72` | Write |
| Reserved characteristic | `2CAC5372-FFE4-4958-89F0-17B29A148366` | Read (reserved) |

### Frame format at a glance

| Header | Command ID | Length | Data | FCS |
|---|---|---|---|---|
| 1 octet, always `0x54` | 1 octet | 1 octet: Data length | Variable: command-specific | 1 octet: XOR of Command ID, Length, and Data |

### Commands at a glance

| Command ID | Command | Direction |
|---|---|---|
| `0x01` | Weight report | Scale → Host |
| `0x03` | Battery level report | Scale → Host |
| `0x04` | Version response | Scale → Host |
| `0x05` | Version request | Host → Scale |
| `0x06` | Operating mode set / report | Host → Scale; Scale → Host |
| `0x07` | Weight unit set / report | Host → Scale; Scale → Host |
| `0x08` | Machine ID set / report | Host → Scale; Scale → Host |

The tables above are a quick reference only. The linked specification is the normative source for field definitions, constraints, example frames, test vectors, revision history, and compatibility notes.

## Documentation conventions

- Each protocol is documented in its own file, named `wendougee-<protocol>.md` in the repository root.
- Every protocol document includes a metadata block with its document identifier, version, status, publication date, and license.
- The protocol index table above is the canonical list of published protocols. When a protocol is added, add a row to the table and a corresponding summary section below it.
- Protocol status is one of: **Draft** (under review), **Published** (current official version), or **Deprecated** (superseded or withdrawn).
- Versions use `MAJOR.MINOR.PATCH`: increment `MAJOR` for incompatible protocol changes, `MINOR` for backward-compatible additions, and `PATCH` for editorial corrections.
- Each specification maintains its own revision history. The README shows only the current version.
- English is the reference language for protocol documents. A translation, when provided, must link to the English original, state the English version it translates, and identify the English document as authoritative.
- Translation file names use a BCP 47 language tag before the `.md` extension: for example, `wendougee-scale.zh-CN.md` and `README.zh-CN.md`.
- Shared images and other binary assets are stored in the `assets/` directory.

## Contributing

Questions, corrections, and proposed changes are welcome through repository issues and pull requests. A pull request that changes protocol behavior should update the specification text, its revision history, and the version shown in the protocol index.

## License

The contents of this repository are licensed under the MIT License. See [LICENSE](./LICENSE).
